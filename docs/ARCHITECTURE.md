# Architecture

> How the MVP is built. Derived from [MVP.md](MVP.md) and [VISION.md](VISION.md). The planning assistant's internal loop is described in [AGENT_ARCHITECTURE.md](AGENT_ARCHITECTURE.md).

## Overview

The MVP is a **local desktop app**. Each developer runs it on their own computer; there is no server, no hosting and no Docker. The app talks to two external services: ICA's online shop (over plain HTTP, no browser automation) and an LLM provider of the developer's choice.

The domain logic lives in Rust crates that know nothing about the desktop shell, so the same code can later run behind a server when the product needs households, scheduled runs or notifications.

## Tech stack

| Area | Choice | Why |
|---|---|---|
| App shell | [Tauri v2](https://v2.tauri.app/) | Small cross-platform desktop apps with a Rust backend and a web UI. Much lighter than Electron. |
| Core logic | Rust, as a Cargo workspace of library crates | Strong types for a domain with units and quantities, and the team wants to practise Rust. ICA is reachable over plain HTTP, so Rust's weaker browser automation ecosystem does not matter. |
| UI | TypeScript + React + Vite | Largest ecosystem and the one the team knows best. |
| Rust ↔ TS contract | [tauri-specta](https://github.com/specta-rs/tauri-specta) | Generates TypeScript types and bindings for Tauri commands, so types are never duplicated by hand. |
| Async runtime | tokio | Default for Tauri and reqwest. |
| ICA client | reqwest (with cookie store) + serde | ICA's shop exposes a JSON API; no browser needed. |
| Database | SQLite via sqlx, with migrations | Embedded, zero setup, one user per install. sqlx also supports Postgres, so a later move to a server is mostly a driver change. |
| LLM | An `LlmProvider` trait with two implementations: OpenAI-compatible and Anthropic | Each developer picks provider, model and key in settings. No LiteLLM proxy to run. |
| Secrets | OS keychain via the `keyring` crate | Encrypted by the OS and unlocked by the user's login. No crypto of our own. |
| Tests | `cargo test`, `wiremock` with recorded ICA responses, Vitest for the UI | Fast and repeatable; never touches a real ICA account. |
| CI | GitHub Actions on Windows, macOS and Linux | Tauri uses a different webview per OS (WebView2 / WebKit), so build and test on all three. |

### Considered and rejected for the MVP

- **Electron**: heavier, and its backend would be Node rather than Rust.
- **Postgres + Docker Compose**: needed for a server, not for a single-user desktop app. Revisit with households.
- **LiteLLM**: one more container to run; two small provider implementations in Rust do the same job.
- **Playwright / browser automation**: ICA's shop works over its JSON API, which is faster and less fragile than driving a browser.

## System context

```mermaid
flowchart LR
  user([User])
  app[Meal Planner<br/>desktop app]
  shop[ICA Handla<br/>handlaprivatkund.ica.se]
  idp[ICA login<br/>ims.icagruppen.se]
  llm[LLM provider<br/>OpenAI / Anthropic]
  bankid[BankID app]

  user -->|settings, inventory, recipes,<br/>starts runs, approves| app
  app -->|search products, fill cart| shop
  app -->|sign in| idp
  idp -.->|approve login| bankid
  user -.-> bankid
  app -->|suggest recipes, choose products| llm
  user -->|checks out and pays| shop
```

The app never checks out or pays. The user does that on ICA's own website.

## Components

Everything runs in one process on the user's computer.

```mermaid
flowchart TB
  subgraph app[Tauri app]
    ui[React UI<br/>webview]
    cmd[Tauri commands<br/>apps/desktop]
    subgraph crates[Rust crates]
      core[core<br/>settings, inventory, recipes, runs]
      agent[agent<br/>planning loop + tools]
      ica[ica<br/>HTTP client: auth, search, cart]
      llm[llm<br/>LlmProvider trait]
      storage[storage<br/>sqlx repositories + migrations]
    end
  end

  db[(SQLite file)]
  keychain[(OS keychain)]
  shop[ICA shop API]
  idp[ICA login]
  provider[LLM provider]

  ui -->|invoke / events| cmd
  cmd --> core
  core --> agent
  core --> storage
  agent --> llm
  agent --> ica
  agent --> storage
  storage --> db
  ica --> keychain
  llm --> keychain
  ica --> shop
  ica --> idp
  llm --> provider
```

- **UI**: forms and views only. Talks to Rust through typed Tauri commands; receives run progress as Tauri events. A run details view shows each run's steps (plan, reasoning, tool calls and results) from `RUN_STEP`.
- **Tauri commands** (`apps/desktop`): a thin layer that maps commands to `core`. No business logic.
- **core**: use cases and domain rules: settings, inventory, recipe bank, starting and resuming runs, approving, marking orders and meals.
- **agent**: the planning loop from [AGENT_ARCHITECTURE.md](AGENT_ARCHITECTURE.md) and the tools it may call.
- **ica**: everything ICA-specific. Nothing else knows ICA's URLs or JSON shapes.
- **llm**: provider-agnostic chat and tool calling.
- **storage**: the only crate that touches SQL.

### Repository layout

```
apps/desktop/      Tauri shell (binary crate): commands → core
apps/ui/           React + TypeScript frontend
crates/core/       domain and use cases
crates/agent/      planning loop and tools
crates/ica/        ICA HTTP client
crates/llm/        LlmProvider trait and implementations
crates/storage/    sqlx repositories and migrations
docs/              VISION, MVP, ARCHITECTURE, AGENT_ARCHITECTURE
```

## Planning assistant

The assistant follows the plan-and-execute loop in [AGENT_ARCHITECTURE.md](AGENT_ARCHITECTURE.md): a planner splits "plan my week" into steps, each step runs as a ReAct loop (thought → tool call → observation), sensitive actions pass a human-in-the-loop (HITL) gate, and a reflection step checks the result before the cart is shown.

**Tools:** the agent can read settings, allergies, inventory and the recipe bank, save recipes it generates, search ICA for products and alternatives, read and change the ICA cart, and ask the user a question. Only asking the user pauses the run for human input.

**Guardrails, enforced in code rather than in the prompt:**

- There is **no checkout or payment tool**. The agent cannot place an order.
- **Allergies are checked in code.** Every recipe is validated against the user's allergies before it is accepted; the LLM's own judgement is not trusted for this.
- Every cart change is written as a `CART_LINE` before it is sent to ICA, so a retried step does not add items twice.
- Limits per run on steps, LLM tokens and quantity per product.
- Every thought, tool call and observation is stored as a `RUN_STEP`, so the user can see why a recipe was suggested.

**Human in the loop:** inside the run, only `ask_user` pauses. The run is saved with status `needs_input` and resumes when the user answers. The **final approval** of the cart happens after the loop ends, and checkout happens outside the app.

## ICA integration

Found by inspecting ICA's web shop in December 2026. These are undocumented endpoints and may change without notice.

- **Platform.** The shop runs at `handlaprivatkund.ica.se` on Ocado's e-commerce platform (OAuth client `OcadoB2C`). All shop calls are per store: `/stores/{storeId}/api/...`.
- **Product search** (works without signing in):
  `GET /stores/{storeId}/api/webproductpagews/v6/product-pages/search?q=…&maxPageSize=…&tag=web`.
  Returns products with `productId`, `retailerProductId`, `name`, `available`, `price`, `unitPrice` and `packSizeDescription`.
- **Alternatives**: `GET /stores/{storeId}/api/webproductpagews/v5/products/alternatives?retailerProductId=…`
- **Cart**:
  - read: `GET /stores/{storeId}/api/cart/v1/carts/active`
  - change: `POST /stores/{storeId}/api/cart/v1/carts/active/apply-quantity` with body `[{"productId": "…", "quantity": 1}]`
  - Quantities are **relative** (`+1` adds one, `-1` removes one); writes need an `X-CSRF-TOKEN` header.
- **Sign-in.** ICA uses a Curity identity server at `ims.icagruppen.se` with OAuth 2 / OpenID Connect.
  - Methods: BankID (QR code or same device), personal number + password.
  - The password form posts to `/authn/authenticate/IcaCustomers`.

**Credentials:** the app never stores the user's ICA password or BankID details. The user signs in, and the app keeps only the session cookies, in the OS keychain.

**Still to verify** (see [Open questions](#open-questions)): the redirect chain after sign-in, how the session reaches the shop API, how long it lasts, and whether ICA's terms allow this use.

## Data model

The model below is guidance, not a contract: change it as needed during development.

```mermaid
erDiagram
  PROFILE ||--|| SETTINGS : has
  PROFILE ||--o{ DIET_RESTRICTION : has
  PROFILE ||--o{ INVENTORY_ITEM : owns
  PROFILE ||--o{ RECIPE : owns
  PROFILE ||--o{ FAVORITE : marks
  PROFILE ||--o{ PLANNING_RUN : starts
  PROFILE ||--o{ COOKED_MEAL : cooks
  INGREDIENT ||--o{ INVENTORY_ITEM : "is stocked as"
  INGREDIENT ||--o{ RECIPE_INGREDIENT : "is used in"
  INGREDIENT ||--o{ INGREDIENT_PRODUCT : "maps to"
  INGREDIENT ||--o{ CART_LINE : "is bought as"
  RECIPE ||--o{ RECIPE_INGREDIENT : contains
  RECIPE ||--o{ FAVORITE : "is marked by"
  RECIPE ||--o{ PLANNED_MEAL : "is planned as"
  RECIPE ||--o{ COOKED_MEAL : "is cooked as"
  PLANNED_MEAL ||--o| COOKED_MEAL : "is cooked as"
  PLANNING_RUN ||--o{ PLANNED_MEAL : includes
  PLANNING_RUN ||--o{ CART_LINE : produces
  PLANNING_RUN ||--o{ RUN_STEP : records

  PROFILE {
    uuid id PK
    string name
  }
  SETTINGS {
    uuid profile_id PK
    int portions_per_week
    string ica_store_id
    string llm_provider
    string llm_model
  }
  DIET_RESTRICTION {
    uuid id PK
    string kind "allergy | preference"
    string value
  }
  INGREDIENT {
    uuid id PK
    string name
    string base_unit "g | ml | pcs"
  }
  INVENTORY_ITEM {
    uuid id PK
    decimal quantity "in base_unit"
    timestamp updated_at
  }
  RECIPE {
    uuid id PK
    string title
    int servings
    string source "user | generated"
    text instructions
  }
  RECIPE_INGREDIENT {
    uuid recipe_id FK
    uuid ingredient_id FK
    decimal quantity
    string unit "as written: dl, msk, st"
  }
  FAVORITE {
    uuid profile_id FK
    uuid recipe_id FK
  }
  INGREDIENT_PRODUCT {
    uuid ingredient_id FK
    string ica_product_id
    decimal pack_quantity "in base_unit"
    timestamp last_seen
  }
  PLANNING_RUN {
    uuid id PK
    string mode "liked | inventory | new"
    string status
    int portions
    timestamp started_at
    timestamp approved_at
    timestamp ordered_at
  }
  PLANNED_MEAL {
    uuid id PK
    int portions
  }
  COOKED_MEAL {
    uuid id PK
    uuid recipe_id FK
    uuid planned_meal_id FK "optional"
    int portions
    timestamp cooked_at
  }
  CART_LINE {
    uuid id PK
    string ica_product_id
    string product_name
    int quantity
    decimal price
    string status "planned | added | out_of_stock | removed"
  }
  RUN_STEP {
    uuid id PK
    int seq
    string kind "plan | thought | action | observation | human | reflection"
    json payload
  }
```

- **Profile.** The MVP's "one user per account" is a local profile. There is no app login; the OS user account protects the data.
- **Units.** Inventory is stored in an ingredient's base unit (g, ml or pcs). Recipe quantities keep the unit as written and are converted when needed. Pack sizes come from ICA's `packSizeDescription`.
- **INGREDIENT_PRODUCT** remembers which ICA product was chosen for an ingredient, so later runs match faster and more consistently.
- **IDs and time.** IDs are UUIDs and timestamps are UTC, so the data can move to Postgres later.
- **Secrets are not in the database.** ICA session cookies and LLM API keys live in the OS keychain.

### Inventory updates

- **Order confirmed:** when the user confirms the ICA order, each `CART_LINE` is added to the inventory, converted to base units with the product's pack size.
- **Meal cooked:** the user marks any recipe as cooked with a number of portions, for example "2 portions of recipe X", whether or not it came from a plan. This creates a `COOKED_MEAL`, and each ingredient is deducted by recipe quantity × portions ÷ servings. Quantities never go below zero.
- **Manual edits:** the user can edit the inventory directly at any time.

### Planning run status

```mermaid
stateDiagram-v2
  [*] --> running
  running --> needs_input: ask_user
  needs_input --> running: user answers
  running --> awaiting_approval: reflection passed
  running --> failed
  awaiting_approval --> running: user asks for changes
  awaiting_approval --> approved: user approves
  approved --> ordered: user confirms checkout on ICA
  running --> cancelled
  needs_input --> cancelled
  awaiting_approval --> cancelled
  ordered --> [*]
```

## Security

- No ICA password, BankID data, API key or session cookie in the database, logs, code or Git.
- Secrets are stored only in the OS keychain.
- The agent has no tool that can check out or pay.
- Calls to the LLM contain only what planning needs: preferences, allergies, inventory and recipes. No ICA session data.

## Open questions

| # | Question | Blocks |
|---|---|---|
| 1 | Can sign-in (BankID and password) be driven over HTTP, or do we need ICA's page in a Tauri window? | ICA sign-in |
| 2 | How long does an ICA session last, and can it be refreshed without the user? | How often users must sign in |
| 3 | How is the CSRF token for cart writes obtained? | Adding to the cart |
| 4 | How are recipe ingredients mapped to ICA products reliably (LLM choice plus `INGREDIENT_PRODUCT` memory)? | Cart quality |
| 5 | How do we keep the agent from doing what it should not, even if exploited, for example by sandboxing its runtime away from the host? | Agent hardening (research topic) |
