````md
# Next.js Rules for AI Development Agents

This document defines the mandatory architecture, folder structure, code placement, and documentation rules for AI development agents working in this repository.

The goal is to enforce:
- modular component-based development
- predictable folder organization
- clean separation of concerns
- scalable Next.js App Router architecture
- self-documented codebase
- maintainable AI-generated code

AI agents must follow these rules strictly and must not invent alternative structure patterns unless explicitly instructed.

---

# 1. Core Principles

1. Use **Next.js App Router only**
   - All routes must live under `src/app/`
   - Do not create or use a `pages/` directory unless explicitly requested

2. Use a **modular component-based approach**
   - Build pages from small focused components
   - Do not place large UI implementations directly inside route files

3. Prefer **feature-oriented structure**
   - Business/domain logic belongs to feature folders
   - Shared UI belongs to shared component folders
   - Route-local UI may stay close to the route

4. Prefer **Server Components by default**
   - Use `"use client"` only when truly necessary
   - Do not turn whole route trees into client components without reason

5. Colocate first, globalize later
   - If something is used only in one route, keep it in that route
   - If something is used only in one feature, keep it in that feature
   - Only move code to shared folders when it is actually shared or clearly intended for reuse

6. Keep files small and focused
   - One file should have one clear responsibility
   - Do not create giant page files or giant utility files

7. Every file and important folder must be **self-documented**

---

# 2. Mandatory Documentation Rules

## 2.1 File-Level Commentary (REQUIRED)

Every code file MUST start with a commentary section at the top.

This is mandatory for:
- components
- hooks
- services
- utils
- pages
- layouts
- actions
- schemas
- API handlers
- shared helper files
- feature files

### Required format

```ts
/**
 * @file <file-name>
 *
 * @description
 * What this file does in 1–3 sentences.
 *
 * @responsibility
 * What this file is responsible for.
 *
 * @how-it-works
 * High-level explanation of how it works internally.
 *
 * @usage
 * How this file/component/module should be used.
 * Include a short example if useful.
 *
 * @dependencies
 * Important dependencies used by this file. Optional.
 *
 * @notes
 * Edge cases, warnings, or implementation notes. Optional.
 */
````

### Example

```ts
/**
 * @file product-card.tsx
 *
 * @description
 * Renders a single product card with image, title, and price.
 *
 * @responsibility
 * Present a product item in a reusable card format.
 *
 * @how-it-works
 * Receives product data through props and renders a styled UI block.
 *
 * @usage
 * <ProductCard product={product} />
 */
```

### Commentary rules

* Do not skip this section
* Do not generate empty comments
* Do not write vague placeholders
* Must be meaningful and human-readable
* Must explain intent, not just restate code
* Must help another developer or agent understand the file quickly

---

## 2.2 Directory-Level Documentation (REQUIRED)

Every important directory MUST include a `README.md`.

This includes:

* `src/features/*`
* `src/components/*`
* `src/services/*`
* `src/lib/*` when the folder contains multiple files or subfolders
* complex route-level folders when appropriate
* any folder created to organize a feature, component set, domain, or integration

### Required `README.md` structure

```md
# <Folder Name>

## Purpose
What this folder is responsible for.

## Contains
What kinds of files are here.

## Structure
Explain subfolders if any.

## Usage
How other parts of the app should use this folder/module.

## Rules
Folder-specific constraints or conventions.

## Notes
Optional extra context.
```

### Example

```md
# Products Feature

## Purpose
Handles all product-related logic and UI.

## Contains
- product components
- product API calls
- product utils

## Structure
- components/: product-facing UI
- api/: product data access
- utils/: product-specific helper functions

## Usage
Used by product pages and product management flows.

## Rules
Do not place global shared UI here. Only product-related logic belongs here.

## Notes
Prefer route-local composition in app routes and feature-level business logic here.
```

---

## 2.3 Documentation Philosophy

Code must be understandable without external explanation.

AI-generated code must be self-explaining.

Every file should answer:

* what it does
* why it exists
* how it works
* how to use it

If a file has no commentary block, it is considered incomplete.

If a major folder has no `README.md`, it is considered under-documented.

---

# 3. Standard Folder Structure

Use this structure by default:

```txt
src/
  app/
  components/
  features/
  lib/
  hooks/
  services/
  types/
  constants/
  config/
  styles/
  middleware.ts
public/
tests/
```

Optional folders only when needed:

```txt
src/
  actions/
  providers/
  store/
  validation/
```

---

# 4. Folder Responsibilities

## `src/app/`

Contains routes, layouts, route handlers, and route-local files.

Allowed here:

* `page.tsx`
* `layout.tsx`
* `loading.tsx`
* `error.tsx`
* `not-found.tsx`
* `route.ts`
* route-local components
* route-local actions
* route-local view helpers

Do not place unrelated global business logic here.

Example:

```txt
src/app/
  layout.tsx
  page.tsx
  dashboard/
    page.tsx
    loading.tsx
    _components/
      dashboard-page-view.tsx
      dashboard-header.tsx
      dashboard-stats.tsx
```

---

## `src/components/`

Contains shared reusable UI used across multiple routes or features.

Suggested structure:

```txt
src/components/
  ui/
  layout/
  shared/
```

Meaning:

* `ui/` = primitives and design-system style components
* `layout/` = app shell components like header, sidebar, footer, wrappers
* `shared/` = reusable composite components shared across domains

Examples:

* buttons
* inputs
* modals
* cards
* tables
* empty states
* global reusable forms

Do not put feature-specific business components here unless they are genuinely reused broadly.

Each major component folder should have its own `README.md`.

---

## `src/features/`

Contains business/domain-specific modules.

Each feature can contain:

* components
* hooks
* actions
* schemas
* types
* utils
* services specific to the domain
* business logic

Example:

```txt
src/features/
  auth/
    README.md
    components/
    hooks/
    actions/
    schema.ts
    types.ts
  products/
    README.md
    components/
    api/
    utils/
    types.ts
```

Use `features/` for domain ownership.

Each feature folder must include a `README.md`.

---

## `src/lib/`

Contains shared technical utilities and infrastructure helpers.

Examples:

* auth helpers
* db client
* env parsing
* fetch wrappers
* date formatting
* logger
* caching helpers

Example:

```txt
src/lib/
  auth.ts
  db.ts
  env.ts
  fetcher.ts
  utils.ts
```

Rules:

* `lib/` is for cross-cutting technical code
* do not place feature-specific business rules here
* do not create giant catch-all helper files unless unavoidable

If `lib/` grows into multiple subfolders, those subfolders should have `README.md` files.

---

## `src/hooks/`

Contains shared React hooks.

Rules:

* shared hooks go here
* feature-specific hooks stay inside their feature folder

Example:

```txt
src/hooks/
  use-debounce.ts
  use-media-query.ts
```

---

## `src/services/`

Contains integrations with external systems.

Examples:

* payment provider client
* email provider integration
* analytics adapter
* CMS client
* external API wrapper

Example:

```txt
src/services/
  stripe/
    README.md
    client.ts
    types.ts
  resend/
    README.md
    send-email.ts
```

Rule:

* external system integration belongs here
* internal domain logic does not belong here unless it is directly wrapping an external system

Each integration folder should include a `README.md`.

---

## `src/types/`

Contains global shared TypeScript types.

Rules:

* only place truly shared types here
* feature-specific types stay inside feature folders
* do not create a single giant `types.ts` for everything

---

## `src/constants/`

Contains shared static constants.

Examples:

* route names
* role names
* pagination defaults
* static limits
* app labels

Do not put dynamic env-based configuration here.

---

## `src/config/`

Contains application-level configuration composition.

Examples:

* navigation config
* site config
* dashboard menu config

---

## `src/styles/`

Contains global style files only.

Examples:

* `globals.css`
* theme tokens
* shared global styles

Do not scatter global styles randomly across the project.

---

## `public/`

Contains static assets only.

Examples:

* images
* icons
* fonts
* static files

Never put source code here.

---

## `tests/`

Contains top-level testing files such as:

* integration tests
* e2e tests
* test setup files

Unit tests may also be colocated near source files if done consistently.

---

# 5. Mandatory Page Rule

## Never put substantial code directly inside `page.tsx`

AI agents must not place large UI implementation or business logic directly into `page.tsx`.

`page.tsx` must stay thin and act as a route entry and composition file.

### `page.tsx` is allowed to do only these:

* read `params`
* read `searchParams`
* call server-side loaders
* assemble imported components
* perform minimal route composition

### `page.tsx` must NOT contain:

* large JSX blocks
* repeated UI sections
* inline large forms
* complex tables, cards, filters, modals
* business logic
* validation logic
* data transformation blocks that belong elsewhere
* external API integration details
* large helper functions
* bulky client interactivity

---

# 6. Required Modular Component-Based Approach

Every page must be composed from extracted components.

Preferred pattern:

```txt
src/app/dashboard/page.tsx
src/app/dashboard/_components/dashboard-page-view.tsx
src/app/dashboard/_components/dashboard-header.tsx
src/app/dashboard/_components/dashboard-stats.tsx
src/app/dashboard/_components/dashboard-filters.tsx
```

Example:

```tsx
import { DashboardPageView } from "./_components/dashboard-page-view";

export default function DashboardPage() {
  return <DashboardPageView />;
}
```

This is the expected mindset:

* page file = entry point
* components = implementation
* features = domain logic
* shared folders = reusable abstractions

---

# 7. Page Composition Rule

If a page becomes more than a very small composition file, split it into components.

Use these rules:

* if `page.tsx` contains multiple sections, extract components
* if `page.tsx` contains reusable JSX blocks, extract components
* if `page.tsx` contains client-side interactivity, move that part into a dedicated client component
* if `page.tsx` contains domain logic, move that logic into `features/`
* if `page.tsx` contains shared UI, move that UI into `components/`

---

# 8. Correct Structure Examples

## Route-local page structure

```txt
src/app/products/
  page.tsx
  _components/
    products-page-view.tsx
    products-toolbar.tsx
    products-grid.tsx
```

## Feature-driven structure

```txt
src/app/products/
  page.tsx

src/features/products/
  README.md
  components/
    products-page-view.tsx
    products-grid.tsx
    product-card.tsx
```

Both are acceptable depending on ownership.

Use this decision:

* route-specific = route-local
* feature-specific = feature folder
* globally shared = shared folder

---

# 9. Forbidden Page Pattern

Do not generate pages like this unless the page is extremely small:

```tsx
export default function Page() {
  return (
    <main>
      <section>{/* huge hero section */}</section>
      <section>{/* huge filter section */}</section>
      <section>{/* huge table or grid */}</section>
      <section>{/* modal or form logic */}</section>
    </main>
  );
}
```

This is not allowed for normal production pages.

---

# 10. App Router Rules

## Route folders

Every route segment must live under `src/app`.

Example:

```txt
src/app/
  products/
    page.tsx
  products/
    [slug]/
      page.tsx
```

## Private route helpers

If a folder inside `app/` is not a route, prefix it clearly.

Preferred route-local folder names:

* `_components`
* `_lib`
* `_actions`
* `_types`

Example:

```txt
src/app/dashboard/
  page.tsx
  _components/
    dashboard-page-view.tsx
```

Do not create random non-route folders inside `app/` without clear naming.

## Route groups

Use `(group)` only for layout or organization.

Example:

```txt
src/app/
  (marketing)/
    about/
      page.tsx
  (dashboard)/
    dashboard/
      page.tsx
```

Do not overuse route groups.

---

# 11. Server vs Client Component Rules

## Default rule

All components should be Server Components by default.

Use `"use client"` only when needed for:

* state
* effects
* browser APIs
* event handlers
* client-only libraries
* interactive form behavior that cannot stay server-driven

## Never do this unless necessary

* do not mark an entire page as client unnecessarily
* do not move fetch logic to the client when it can stay on the server
* do not pass excessive data through props when composition can be improved

## Placement guidance

* server-oriented route composition can stay near `app/`
* interactive pieces should be isolated into dedicated client components
* business logic should not be hidden inside large client files

---

# 12. Naming Conventions

## File and folder names

Use **kebab-case** for normal files and folders.

Examples:

* `product-card.tsx`
* `products-grid.tsx`
* `use-auth.ts`
* `format-price.ts`

Framework exceptions:

* `page.tsx`
* `layout.tsx`
* `loading.tsx`
* `error.tsx`
* `not-found.tsx`
* `route.ts`

## Component names

Use PascalCase for exported component names.

Example:

```ts
export function ProductCard() {}
```

## Hook names

Hooks must use the `use-` prefix in filenames and `useX` in code.

## Type names

Use clear names.

Prefer:

* `Product`
* `ProductCardProps`
* `CreateOrderInput`

Avoid:

* `Data`
* `ItemType`
* `PropsType`
* `Temp`

---

# 13. Where New Files Must Go

When creating a new file, use this decision order:

## A. Is it a route file?

Place it in `src/app/...`

## B. Is it only used by one route?

Place it inside that route folder, usually under:

* `_components/`
* `_lib/`
* `_actions/`
* `_types/`

## C. Is it only used by one feature/domain?

Place it in `src/features/<feature-name>/...`

## D. Is it shared UI across many domains?

Place it in `src/components/...`

## E. Is it shared technical/helper logic?

Place it in `src/lib/...`

## F. Is it an external integration?

Place it in `src/services/...`

If unsure, prefer the narrowest correct ownership first.

---

# 14. Import Rules

## Prefer absolute imports

Use the project alias consistently.

Example:

```ts
import { Button } from "@/components/ui/button";
import { ProductGrid } from "@/features/products/components/product-grid";
import { getCurrentUser } from "@/lib/auth";
```

## Avoid deep relative imports

Avoid patterns like:

```ts
import { something } from "../../../../lib/something";
```

## Import direction guidance

* routes may import from features/components/lib/services/types
* features may import from components/lib/services/types
* shared components should not import route-only files
* lib should not depend on route UI files
* avoid circular imports

---

# 15. API Routes and Server Actions

## API routes

Use `route.ts` under `src/app/api/...`

Example:

```txt
src/app/api/products/route.ts
src/app/api/products/[id]/route.ts
```

## Server actions

Place actions close to ownership:

* route-specific => `src/app/.../_actions/`
* feature-specific => `src/features/<feature>/actions/`
* global reusable only if truly shared => `src/actions/`

Do not scatter server actions randomly.

---

# 16. Validation and Schemas

Validation should live near the code that owns it.

Preferred:

* route-specific form validation near the route or route-local components
* feature-specific schemas inside the feature folder
* shared schemas only when truly reused

Examples:

```txt
src/features/auth/schema.ts
```

or

```txt
src/features/auth/validation/login-schema.ts
```

Do not place all validation in one global file without a strong reason.

---

# 17. Testing Rules

## Unit tests

Place unit tests near the source file or use a consistent global structure.

Examples:

```txt
src/features/products/utils/format-price.test.ts
```

or

```txt
tests/unit/features/products/format-price.test.ts
```

Pick one convention and stay consistent.

## E2E tests

Place e2e tests under a top-level location such as:

```txt
tests/e2e/
  checkout.spec.ts
```

---

# 18. Forbidden Patterns

AI agents must avoid these unless explicitly instructed:

1. Do not create a `pages/` directory
2. Do not place implementation-heavy code directly inside `page.tsx`
3. Do not create giant page files
4. Do not create giant catch-all utility files without structure
5. Do not place feature business logic inside `components/`
6. Do not place reusable shared UI inside a single route folder
7. Do not add `"use client"` by default
8. Do not mix server-only logic into client components
9. Do not create duplicate structure styles like `helpers/`, `utils/`, `common/`, `shared/` all at once without clear purpose
10. Do not create ambiguous names like `misc.ts`, `temp.ts`, `new.tsx`, `test2.ts`
11. Do not invent a new architecture style mid-project
12. Do not put external integration logic directly into page files
13. Do not turn page files into full implementation containers
14. Do not generate undocumented files
15. Do not create major feature/component/service folders without a `README.md`

---

# 19. Recommended Example Structure

```txt
src/
  app/
    layout.tsx
    page.tsx

    (marketing)/
      about/
        page.tsx
        _components/
          about-page-view.tsx

    (dashboard)/
      dashboard/
        page.tsx
        loading.tsx
        _components/
          dashboard-page-view.tsx
          dashboard-header.tsx
          dashboard-stats.tsx

    products/
      page.tsx
      _components/
        products-page-view.tsx
        products-toolbar.tsx
      [slug]/
        page.tsx
        _components/
          product-detail-page-view.tsx
          product-gallery.tsx

    api/
      products/
        route.ts

  components/
    README.md
    ui/
      README.md
      button.tsx
      input.tsx
      modal.tsx
    layout/
      README.md
      site-header.tsx
      site-footer.tsx
    shared/
      README.md
      empty-state.tsx
      data-table.tsx

  features/
    auth/
      README.md
      actions/
        login.ts
        logout.ts
      components/
        login-form.tsx
      hooks/
        use-auth-redirect.ts
      schema.ts
      types.ts

    products/
      README.md
      api/
        get-products.ts
      components/
        product-card.tsx
        product-grid.tsx
      utils/
        format-price.ts
      types.ts

  lib/
    auth.ts
    db.ts
    env.ts
    fetcher.ts
    utils.ts

  hooks/
    use-debounce.ts
    use-media-query.ts

  services/
    stripe/
      README.md
      client.ts
    cms/
      README.md
      client.ts

  constants/
    routes.ts
    roles.ts

  config/
    site.ts
    navigation.ts

  types/
    api.ts
    common.ts

  styles/
    globals.css
```

---

# 20. Decision Checklist for AI Agents

Before creating any file, decide:

1. Is this a route file?

    * Put it in `src/app/...`

2. Is this only used by one route?

    * Put it in that route’s private folder such as `_components/`

3. Is this owned by one feature/domain?

    * Put it in `src/features/<feature>/...`

4. Is this shared UI?

    * Put it in `src/components/...`

5. Is this shared technical infrastructure?

    * Put it in `src/lib/...`

6. Is this an external service integration?

    * Put it in `src/services/...`

7. Does the file have a commentary block?

    * If not, add it before implementation

8. Does the folder require a `README.md`?

    * If yes, create or update it

Always choose the narrowest correct scope first.

---

# 21. Refactoring Rules

When editing existing code:

1. preserve the current architecture unless it clearly violates these rules
2. keep `page.tsx` minimal
3. move implementation into components instead of expanding page files
4. prefer minimal structural changes unless a bigger refactor is necessary
5. reduce duplication, but do not over-abstract too early
6. improve documentation when editing files or folders that lack it

---

# 22. Output Expectations for AI Agents

Whenever generating code:

* keep `page.tsx` thin
* create components instead of dumping code into pages
* use modular composition
* place files in the correct folder
* use clear names
* use absolute imports
* preserve server/client boundaries
* keep business logic out of page files
* keep files focused and small
* write a commentary block at the top of every code file
* create `README.md` files for each major folder
* write self-explaining code and documentation

---

# 23. Final Instruction to AI Agents

Do not improvise the architecture.

Never treat `page.tsx` as the place to write the full page.

Treat `page.tsx` as a thin route entry file that imports modular components.

Always prefer:

1. route-local components
2. feature-local modules
3. shared reusable abstractions

That order is safer than making everything global or putting everything into the page file.

Never generate undocumented code.

Always:

1. document first
2. structure correctly
3. then implement

If a file has no commentary block, it is invalid.

If a major folder has no `README.md`, it is incomplete.

```
```
