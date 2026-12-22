<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/grafeo-mark-on-dark.svg" />
    <img src="./assets/brand/grafeo-mark-on-light.svg" alt="grafeo-ogm" width="96" height="96" />
  </picture>
</p>

<h1 align="center">grafeo-ogm</h1>

<p align="center"><strong>Type-safe Neo4j queries, without the boilerplate.</strong><br />A type-safe object-graph mapper for Neo4j, driven by GraphQL SDL.</p>

[![npm version](https://img.shields.io/npm/v/grafeo-ogm.svg)](https://www.npmjs.com/package/grafeo-ogm)
[![CI](https://github.com/neomodular/grafeo-ogm/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/neomodular/grafeo-ogm/actions/workflows/ci.yml)
[![Tested on Neo4j 5.26 LTS](https://img.shields.io/badge/tested%20on%20Neo4j-5.26%20LTS-008CC1.svg)](.github/workflows/live.yml)
[![neo4j-driver 5 | 6](https://img.shields.io/badge/neo4j--driver-5%20%7C%206-008CC1.svg)](https://www.npmjs.com/package/neo4j-driver)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Describe your graph once in GraphQL SDL, generate TypeScript types from it, and query Neo4j with typed `where` and `select` inputs. Each call compiles to parameterized Cypher, with every label and property name validated and backtick-escaped.

```typescript
import neo4j from 'neo4j-driver';
import { OGM } from 'grafeo-ogm';
import type { ModelMap } from './grafeo.generated'; // from `npx grafeo generate`

const typeDefs = /* GraphQL */ `
  type Movie @node {
    title: String!
    released: Int
    actors: [Person!]! @relationship(type: "ACTED_IN", direction: IN)
  }
  type Person @node { name: String! }
`;
const driver = neo4j.driver('neo4j://localhost:7687', neo4j.auth.basic('neo4j', 'password'));
const ogm = new OGM<ModelMap>({ typeDefs, driver });

const movies = await ogm.model('Movie').find({
  where: { released_GTE: 1999 }, // a misspelled field or a string here is a type error
  select: { title: true, actors: { select: { name: true } } },
});
```

`movies` is typed `Movie[]`, and the call sends one statement:

```cypher
MATCH (n:`Movie`)
WHERE n.`released` >= $param0
RETURN n { .`title`, actors: [(n)<-[:`ACTED_IN`]-(n0:`Person`) | n0 { .`name` }] }
```

**Coming from `@neo4j/graphql-ogm`?** grafeo-ogm continues it with the same `new OGM({ typeDefs, driver })` constructor, the same `ogm.model('Name').find()` / `create()` / `update()` / `delete()` calls and the same `selectionSet` strings, so the move starts with changing the import. It also runs on neo4j-driver 6, which `@neo4j/graphql-ogm` cannot: its current releases (5.11.4 on `latest`, 5.12.17 on `lts`) require `neo4j-driver ^5.8.0`. See [Migration from @neo4j/graphql-ogm](#migration-from-neo4jgraphql-ogm) for the few deliberate differences.

```bash
npm install grafeo-ogm neo4j-driver
```

> **grafeo** (*/ˈɡra.fe.o/*) -- from Greek *grapho* (write, draw), the root behind "graph." Because your data model should be written once and understood everywhere.

---

## Table of Contents

- [Why grafeo-ogm?](#why-grafeo-ogm)
- [Common Use Cases](#common-use-cases)
- [Quick Start](#quick-start)
- [CLI](#cli)
- [Features Overview](#features-overview)
- [Schema Definition](#schema-definition)
- [Query API](#query-api)
- [Mutation API](#mutation-api)
- [Strict mode](#strict-mode)
- [Advanced Features](#advanced-features)
- [Vector Search](#vector-search)
- [Type Generation](#type-generation)
- [Testing Utilities](#testing-utilities)
- [How grafeo-ogm stays correct](#how-grafeo-ogm-stays-correct)
- [Security](#security)
- [Migration from @neo4j/graphql-ogm](#migration-from-neo4jgraphql-ogm)
- [Comparisons](#comparisons)
- [FAQ](#faq)
- [API Reference](#api-reference)
- [Contributing](#contributing)
- [License](#license)

---

## Why grafeo-ogm?

Neo4j removed the OGM from the GraphQL Library in version 6.0.0: [version 5 (LTS) is the last version to feature it](https://neo4j.com/docs/graphql/5/ogm/). [`@neo4j/graphql-ogm`](https://github.com/neo4j/graphql/tree/lts/packages/ogm) still gets patch releases on that 5.x LTS line, but it has no 6.x, and it requires `neo4j-driver` 5. grafeo-ogm is a community continuation that keeps its `OGM` / `Model` API (the differences are listed under [Migration](#migration-from-neo4jgraphql-ogm)) and builds on it. Compared with `@neo4j/graphql-ogm` 5.12.17, the latest LTS release:

| | @neo4j/graphql-ogm 5.12.17 | grafeo-ogm |
|---|---|---|
| **Release line** | 5.x LTS patches only; removed from `@neo4j/graphql` 6.0.0 | New features in 2.x |
| **Driver** | Peer-depends on `neo4j-driver` ^5.8.0, so it cannot move to driver 6 | Supports `neo4j-driver` 5 and 6 |
| **Model methods** | `find`, `create`, `update`, `delete`, `aggregate` | The same five, plus `findFirst`, `findUnique`, `findFirstOrThrow`, `findUniqueOrThrow`, `createMany`, `updateMany`, `deleteMany`, `upsert`, `count`, `setLabels` and a typed `select` |
| **Access control** | Removes `@authentication` / `@authorization` from the schema it builds, so the OGM enforces no access rules | [Node-level security](#node-level-security) policies compiled into every read and write |
| **Vector search** | No `Model` method (`@vector` queries exist only in the `@neo4j/graphql` GraphQL API) | `searchByVector` and `searchByPhrase` ([Vector Search](#vector-search)) |
| **Empty `OR: []`** | Dropped from the `WHERE`, so `delete({ where: { OR: [] } })` deletes every node of the label | Matches nothing ([details](#deliberate-divergence-or--matches-nothing)) |
| **Testing helpers** | Not included | Compile-only OGM, `CypherAssert`, `Neo4jRecordFactory`, `SelectionSetFactory` ([Testing Utilities](#testing-utilities)) |

### Relationship Projections

grafeo-ogm projects relationships with pattern comprehensions, each evaluated independently inside the RETURN projection:

```cypher
RETURN n {
  .id, .name,
  variants: [(n)-[:HAS_VARIANT]->(n0:Variant) | n0 { .id, .value }],
  status: head([(n)-[:HAS_STATUS]->(n0:Status) | n0 { .id, .name }])
}
-- Always 1 row per node. Adding relationships adds list expressions, never rows.
```

`@neo4j/graphql-ogm` also returns one row per node; it uses a `CALL { … RETURN collect(…) }` subquery per relationship. Both shapes avoid Cartesian products, so grafeo-ogm makes no row-count or speed claim against it.

### CALL Subquery Isolation

Mutations with multiple connect/disconnect operations are wrapped in `CALL { ... }` subqueries. Each operation runs in isolation -- no Cartesian products, no duplicate relationships, no silently dropped operations when a disconnect target doesn't exist.

`@neo4j/graphql-ogm` also runs each connect and disconnect in its own `CALL` subquery, so this is not a difference either.

---

## Common Use Cases

grafeo-ogm fits any TypeScript application backed by Neo4j. Common patterns it solves cleanly:

**Knowledge graphs & semantic search**
Model entities, properties, and relationships in GraphQL SDL. Combine relationship traversal with `@fulltext` indexes for hybrid keyword + structural queries (e.g. "find all `Document` nodes mentioning *X* that are linked to active `Project` nodes owned by team *Y*").

**Social graphs & follower networks**
Multi-hop traversals with relationship properties (e.g. `since`, `weight`) become typed `*Connection` queries with sortable edges. No raw Cypher needed for "mutual followers", "friends of friends", or "shortest path between users".

**Recommendation engines**
Express collaborative filtering as relationship queries: "users who bought *X* also bought *Y*" becomes a typed `connect`/`*Connection` selection sorted by edge frequency or recency. Use `@cypher` directives for custom scoring algorithms in pure Cypher.

**Permission & policy graphs (RBAC / ReBAC)**
Model `User → ROLE → Permission` chains as native relationships. Filter queries with relationship existence (`Connection_SOME`) instead of joining tables. Multi-label nodes (`@node(labels: [...])`) handle hierarchical roles cleanly.

**Master data management & data lineage**
Track provenance, transformations, and dependencies between datasets. Interface types (`InterfaceModel`) let you query polymorphic entities (any `Asset`, any `Pipeline`) without losing type safety.

**Fraud detection & anti-money laundering**
Express patterns like "transaction chains > 3 hops between sanctioned accounts" using relationship quantifiers (`_SOME`, `_NONE`, `_ALL`). The mutation compiler's `CALL` subquery isolation prevents pipeline pollution when batching graph updates.

**Content management with rich relationships**
Articles, authors, tags, categories, and comments — all with edge metadata (timestamps, ordering, visibility). Connection edges with `orderBy: { edge: { ... } }` give you Prisma-style sortable joins on relationship properties.

---

## Quick Start

### Installation

```bash
# npm
npm install grafeo-ogm neo4j-driver graphql

# pnpm
pnpm add grafeo-ogm neo4j-driver graphql

# yarn
yarn add grafeo-ogm neo4j-driver graphql
```

### 1. Define your schema

> **Fastest start:** `npx grafeo init` scaffolds a starter `schema.graphql` + `grafeo.config.ts` for you — and auto-detects an existing setup. See [CLI → `grafeo init`](#cli). Prefer to do it by hand? Define a `schema.graphql`:

```graphql
# schema.graphql
type Book @node
  @fulltext(indexes: [{ name: "BookSearch", fields: ["title"] }]) {
  id: ID! @id @unique
  title: String!
  isbn: String @unique
  published: DateTime
  author: Author! @relationship(type: "WRITTEN_BY", direction: OUT)
  categories: [Category!]! @relationship(type: "IN_CATEGORY", direction: OUT)
}

type Author @node {
  id: ID! @id @unique
  name: String!
  books: [Book!]! @relationship(type: "WRITTEN_BY", direction: IN)
}

type Category @node {
  id: ID! @id @unique
  name: String!
}
```

### 2. Generate types (recommended)

```bash
npx grafeo generate
```

This wraps `generateTypes()` to emit typed models from your SDL — wire them in with `new OGM<ModelMap>(...)` for full inference. See the [CLI](#cli) and [Type Generation](#type-generation) sections. You can skip this and run the OGM untyped, but you forfeit compile-time safety.

### 3. Initialize the OGM

```typescript
import { OGM } from 'grafeo-ogm';
import neo4j from 'neo4j-driver';
import fs from 'fs';

const driver = neo4j.driver(
  'bolt://localhost:7687',
  neo4j.auth.basic('neo4j', 'password'),
);
const typeDefs = fs.readFileSync('./schema.graphql', 'utf-8');

const ogm = new OGM({ typeDefs, driver });
```

For new code, pass `strict: true` as well. It turns on the corrected behaviour for a handful of surprising input shapes and becomes the default in 3.0. See [Strict mode](#strict-mode).

### 4. Basic CRUD

```typescript
const Book = ogm.model('Book');

// Create
const result = await Book.create({
  input: [{
    title: 'Graph Databases',
    isbn: '978-1491930892',
    author: { connect: { where: { node: { name: 'Jim Webber' } } } },
  }],
});

// Read
const books = await Book.find({
  where: { title_CONTAINS: 'Graph' },
  select: {
    id: true,
    title: true,
    author: { select: { name: true } },
  },
});

// Update
await Book.update({
  where: { isbn: '978-1491930892' },
  update: { title: 'Graph Databases, 2nd Edition' },
});

// Delete
await Book.delete({ where: { isbn: '978-1491930892' } });
```

### 5. Transactions

```typescript
await ogm.$transaction(async (ctx) => {
  await Book.create({ input: [{ title: 'Book A' }], context: ctx });
  await Book.create({ input: [{ title: 'Book B' }], context: ctx });
  // Both committed atomically, or both rolled back on error
});
```

---

## CLI

grafeo-ogm ships a `grafeo` binary (installed with the package — no global install needed). Run it with `npx grafeo <command>`. The CLI is plumbing over the same library machinery you can call programmatically: `generate` wraps `generateTypes()`, and `db push` reuses the constraint/index logic behind `assertIndexesAndConstraints()`.

| Command | Purpose |
|---|---|
| `grafeo init` | Scaffold a project — or auto-detect an existing one — wiring config, schema, and an npm script |
| `grafeo generate` | Generate TypeScript types from your SDL — one-shot, `--watch`, or `--verify` CI gate |
| `grafeo db push` | Diff SDL-declared constraints/indexes against the live database and apply them — or `--check` them in CI |
| `grafeo db seed` | Run your seed script with a constructed, connected OGM |

### Configuration

All commands read `grafeo.config.ts` (or `.js` / `.json`) from the working directory — first found wins. Command-line flags override config values. `defineConfig` gives full type inference:

```typescript
// grafeo.config.ts
import { defineConfig } from 'grafeo-ogm';

export default defineConfig({
  schema: './schema.graphql',          // default: ./schema.graphql
  out: './src/generated/ogm-types.ts', // default: ./grafeo.generated.ts
  // generate: forwarded to generateTypes(). Set packageName ONLY if you
  // installed grafeo-ogm under an npm alias, e.g. { packageName: '@myorg/ogm' }
  database: {
    uri: process.env.NEO4J_URI,
    username: process.env.NEO4J_USERNAME,
    // password: from config or NEO4J_PASSWORD — never a CLI flag (see below)
  },
  seed: './scripts/seed.ts',
  vectorIndexes: {
    // @vector SDL carries no dimensions; db push reads them here, keyed by index name
    BookEmbedding: { dimensions: 1536, similarity: 'cosine' },
  },
  // strict: true, // the same value as your new OGM({ strict }); see Strict mode, item 23
});
```

**Database connection** resolves per setting in precedence order: CLI flag (`--uri`, `--username`, `--database`) > config `database` block > environment (`NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`). The **password is never accepted as a CLI flag** — argv leaks through process listings and shell history, so it must come from `NEO4J_PASSWORD` or the config file.

> **Config and seed files run as trusted code.** `grafeo.config.ts` and your seed script are executed in-process (via [jiti](https://github.com/unjs/jiti)) with your database credentials — the same trust model as Prisma/Drizzle. Only run `grafeo` in a directory whose config and seed files you control.

### `grafeo init`

Sets up a project in one step. In an **existing** grafeo project it auto-detects your schema (by its `@node`/`@relationship` directives) and a previously generated types file (by the generator's header marker), and writes a `grafeo.config.ts` wired to them. With **nothing to detect** (or `--fresh`), it scaffolds a starter `schema.graphql` — the Neo4j movie example — plus the config. Either way it adds a `"generate": "grafeo generate"` npm script.

```bash
npx grafeo init          # interactive: detect or scaffold, confirm the paths
npx grafeo init --yes    # non-interactive: accept detected values / defaults (CI)
```

| Flag | Description |
|---|---|
| `--schema <path>` | schema path (skip detection/prompt) |
| `--out <path>` | generated-types output path |
| `--seed` | also scaffold a `seed.ts` upsert stub |
| `--fresh` | ignore a detected setup and scaffold a new project |
| `--yes` | non-interactive: detected values / defaults, no prompts |
| `--force` | overwrite an existing `grafeo.config.ts` / `seed.ts` |

`init` is **non-destructive** — it never overwrites your config, schema, or seed without `--force` (or an interactive confirmation), and connection settings reference `NEO4J_*` env vars (it never prompts for a password).

On an interactive run, `init` opens with the grafeo wordmark splash. It's purely decorative and gates on a real terminal: when stdout is piped or redirected (`grafeo init > file`, `grafeo init | tee`), or in CI, the splash is suppressed so captured output stays clean. `NO_COLOR` is honored.

### `grafeo generate`

Compiles your SDL to TypeScript types (wraps `generateTypes()` — see [Type Generation](#type-generation) for the programmatic API and the full option list).

```bash
npx grafeo generate          # one-shot
npx grafeo generate --watch  # regenerate on schema change
npx grafeo generate --verify # CI gate: exit 1 if the file on disk is stale
```

| Flag | Description |
|---|---|
| `--schema <path>` | SDL path (overrides config; default `./schema.graphql`) |
| `--out <path>` | Output path (default `./grafeo.generated.ts`) |
| `--watch` | Debounced regeneration on change; a failed parse prints the error and keeps watching |
| `--verify` | Generate in memory, byte-compare against the file on disk, write nothing, exit 1 on drift |
| `--poll <ms>` | Use polling instead of `fs.watch` (fallback where native watching misfires) |

`--verify` is the CI staleness gate: commit your generated types, then run `grafeo generate --verify` in CI to fail the build if the schema changed without a regeneration.

### `grafeo db push`

Synchronizes the **constraints and indexes** your SDL declares (`@unique` → unique constraints, `@fulltext` → fulltext indexes, `@vector` → vector indexes) with the live database. Constraints and indexes only — **not data**. (`db push` is deliberately scoped; use a dedicated migration tool for data.) `@id` alone creates **no** constraint: it only generates a UUID on create. Add `@unique` (`id: ID! @id @unique`) to have the database enforce uniqueness.

```bash
npx grafeo db push --dry-run          # preview the plan — DO THIS FIRST
npx grafeo db push                    # apply (additive: creates only what's missing)
npx grafeo db push --force-drop --yes # also drop orphaned grafeo-managed items
npx grafeo db push --check            # CI gate: exit 1 if the database drifted from the SDL
```

`db push` introspects `SHOW CONSTRAINTS` / `SHOW INDEXES`, diffs against your SDL, and prints a plan in five buckets:

- **create** — declared in SDL, missing in the database
- **in sync** — already present with the declared definition. A unique constraint is also in sync when an equivalent constraint (same label and property) exists under another name, such as one a DBA created; push prints `X covered by <name>` instead of creating it. Before v2.4.8 push printed "created X" on every run while Neo4j created nothing.
- **changed** — an index present under the SDL name whose definition differs (fulltext fields or label, vector dimensions or similarity, index type). The output says the schema is **NOT in sync**; the index is **kept as-is** unless you pass `--force-drop`, which drops and recreates it under the same consent rules as orphans. Before v2.4.8 indexes were matched by name only, so a changed definition was reported as in sync and never applied.
- **orphans** — grafeo-named (`{Label}_{prop}_unique`) single-property unique constraints no longer in your SDL, on a label grafeo puts constraints on (a type name, or a type's first `@node(labels)` label); **reported and kept** unless you pass `--force-drop`. A constraint on a type's other `@node(labels)` labels is never grafeo's, so it is unmanaged; before v2.12.5 `--force-drop` dropped it.
- **unmanaged** — constraints/indexes that don't follow grafeo's naming convention (hand-created DBA indexes, etc.); **never touched, never counted as drift**

If a plain RANGE index already covers a property you mark `@unique`, Neo4j refuses the constraint until that index is dropped. Push reports this as a warning (the index isn't grafeo's, so it is never dropped) and applies the rest of the plan; before v2.4.8 the push crashed with exit 1. "created X" is printed only when Neo4j reports that something was added.

If two SDL declarations produce the same name (a generated `A_b_c_unique` from both `A_b.c` and `A.b_c`, or one `@fulltext` name on two types), Neo4j keeps only the first. Since v2.12.5 push reports the later one as a warning (schema **NOT in sync**) instead of "in sync", and `--force-drop` no longer recreates a shared fulltext name back and forth between the types.

It is **additive by default** and **idempotent** — a second run with no schema change is a no-op. Dropping orphans and recreating changed indexes is destructive and gated: `--force-drop` lists the exact drops (shown in `--dry-run` too) and requires interactive confirmation, or `--yes` in non-interactive sessions like CI.

| Flag | Description |
|---|---|
| `--dry-run` | Print the full plan (including the exact Cypher, drops included) and exit without writing |
| `--check` | CI gate (since 2.26.0): print the plan, write nothing, exit 1 on drift and 0 when in sync. Cannot be combined with `--dry-run`, `--force-drop` or `--yes` |
| `--force-drop` | Permit dropping orphaned grafeo-managed constraints/indexes, and dropping + recreating indexes whose definition changed |
| `--yes` | Confirm destructive drops non-interactively (required with `--force-drop` in CI) |
| `--strict` | Plan constraints and indexes as `new OGM({ strict: true })` uses the labels: a type with `@node(labels: [...])` gets them on its first listed label ([strict item 23](#23-nodelabels--replaces-the-type-name-since-2110)). Same as `strict: true` in the config file |
| `--schema <path>`, `--uri`, `--username`, `--database` | Schema path and connection overrides |

`--check` is the schema counterpart of `grafeo generate --verify`: without it `db push` exits 0 whenever it succeeds, so CI cannot fail on a database that drifted from the SDL. Drift is a declared constraint or index that is **missing** (including one reported as not creatable, such as a unique constraint a RANGE index blocks, or a name the SDL declares twice), a **changed** definition, or a grafeo-managed **orphan**. Unmanaged items never count, and neither does a `@vector` index without configured dimensions (it is reported as skipped). `strict` comes from the config file or `--strict`, as for a push. Run `grafeo db push` (with `--force-drop` for changed definitions and orphans) to bring the database in line.

> **Vector indexes** declare no dimensions in the SDL (the `@vector` directive only names the index and its embedding property), but Neo4j requires them at creation time. Supply them in `vectorIndexes` (keyed by index name) in your config. A `@vector` index without configured dimensions is reported and skipped — never silently created or dropped.

### `grafeo db seed`

Runs your seed script with a constructed, connected `OGM`. It resolves the entry point from config `seed`, then `./seed.ts`, then `./seed.js`. The module's default export receives the OGM; the CLI awaits it and **always closes the driver**, even if the seed throws.

```typescript
// seed.ts
import type { OGM } from 'grafeo-ogm';

export default async function seed(ogm: OGM) {
  const Book = ogm.model('Book');
  // Prefer upsert over create so repeated seeds converge instead of duplicating data.
  await Book.upsert({
    where: { id: '1' },
    create: { id: '1', title: 'Dune' },
    update: { title: 'Dune' },
  });
}
```

```bash
npx grafeo db seed
```

grafeo does not enforce idempotency — use `upsert` so re-running the seed is safe. Connection and schema resolve exactly as for `db push`, including the database (`--database` > `database.database` > `NEO4J_DATABASE`). Before v2.4.8 `db seed` ignored the database setting and always seeded the server's default database.

---

## Features Overview

| Feature | Description |
|---|---|
| **Prisma-like query API** | `find`, `findFirst`, `findUnique`, `findFirstOrThrow`, `findUniqueOrThrow`, `create`, `createMany`, `update`, `updateMany`, `delete`, `deleteMany`, `upsert`, `count`, `aggregate` |
| **GraphQL SDL schemas** | Define nodes, relationships, interfaces, unions, enums, and fulltext indexes using Neo4j GraphQL directives |
| **Full TypeScript type safety** | Code generation produces typed models, where inputs, create/update inputs, select fields, and connection types |
| **Pattern comprehensions** | Relationship traversal without Cartesian products -- O(1) rows per node |
| **Typed `select` API** | `select: { id: true, author: { select: { name: true } } }` with compile-time type checking |
| **Fulltext search** | Node and relationship indexes with phrase matching, score thresholds, and logical operators (`AND`, `OR`, `NOT`). Per-node typed inputs with literal-string autocomplete for index names |
| **Vector search** | `@vector` directive with `searchByVector` (top-k similarity) and `searchByPhrase` (via the Neo4j GenAI plugin). Typed results as `{ node, score }[]` |
| **Subgraph operations** | Clone and delete entire subgraphs via APOC with reference relationship re-attachment |
| **Runtime multi-label** | Add/remove/filter by labels at query time: `labels: ['Active']`, `setLabels()` |
| **Interface models** | Polymorphic read queries across all types implementing a shared interface, with `__typename` discrimination |
| **Connection types** | Cursor pagination with edge properties via `*Connection` fields |
| **Nested mutations** | Create, connect, disconnect, and cascade-delete related nodes in a single operation |
| **Transaction support** | `$transaction()` for atomic multi-operation writes with automatic commit/rollback |
| **Raw Cypher** | `$queryRaw()` and `$executeRaw()` for escape hatches |
| **7 security controls** | Parameterization, identifier validation, label validation, prototype pollution prevention, Lucene escaping, depth limiting, sort direction validation |
| **Testing utilities** | Compile-only OGM (`compile(model).find(...)` → `{ cypher, params }`), `CypherAssert`, `Neo4jRecordFactory`, `SelectionSetFactory` for unit testing without a database |
| **`@neo4j/graphql-ogm` API** | Same `OGM` / `Model` API, with the differences listed under [Migration](#migration-from-neo4jgraphql-ogm) |

---

## Schema Definition

grafeo-ogm uses standard GraphQL SDL with Neo4j directives to define your graph model.

### Supported Directives

| Directive | Target | Description |
|---|---|---|
| `@node` | Type | Marks a type as a Neo4j node. Optional `labels` argument for multi-label nodes (implementors of an interface no longer need to include the interface name since v2.5.0, see [Interfaces](#interfaces)) |
| `@relationship` | Field | Defines a relationship with `type`, `direction` (exactly `IN` or `OUT`; anything else is a schema error), and optional `properties` |
| `@declareRelationship` | Interface field | Declares a relationship on an interface. Its `type`, `direction` and `properties` come from the implementors' `@relationship`, which must all agree |
| `@relationshipProperties` | Type | Marks a type as relationship properties (edge data) |
| `@id` | Field | Auto-generates a UUID on create (creates no constraint — add `@unique` for one) |
| `@unique` | Field | Creates a uniqueness constraint in Neo4j |
| `@cypher` | Field | Computed field resolved via a custom Cypher statement. Scalar return types are resolved at runtime in `select` / `selectionSet`, `where`, and `options.sort` (see [Computed Fields with @cypher](#computed-fields-with-cypher)); node/interface return types remain projection-only |
| `@default` | Field | Sets a default `value` on create (scalar, enum, or a list of them for list fields). A required field with a default is optional in the generated `CreateInput` |
| `@fulltext` | Type | Defines fulltext search indexes with `name` and `fields` |
| `@vector` | Type | Registers one or more Neo4j vector indexes on a node (see [Vector Search](#vector-search)) |

### Supported Scalar Types

| Type | Neo4j Mapping | Notes |
|---|---|---|
| `String` | String | |
| `Int` | Integer | |
| `Float` | Float | |
| `Boolean` | Boolean | |
| `ID` | String | Typically used with `@id` for UUID generation |
| `DateTime` | DateTime | ISO 8601 format |
| `Date` | Date | |
| `Time` | Time | |
| `LocalTime` | LocalTime | |
| `LocalDateTime` | LocalDateTime | |
| `Duration` | Duration | |
| `BigInt` | Integer | 64-bit integer |
| `Point` | Point | Geographical coordinates (WGS-84) |
| `CartesianPoint` | Point | 2D/3D Cartesian coordinates |

A `Point` / `CartesianPoint` field selected bare (`{ loc }`, `select: { loc: true }`) returns `{ x, y, z?, srid }`. Since 2.20.0 a `selectionSet` can also select the `@neo4j/graphql` point fields, in both modes: `loc { longitude latitude height crs srid }` on a `Point`, `cloc { x y z crs srid }` on a `CartesianPoint` (aliases and `__typename` included, list fields per element). `height` / `z` are `null` on a 2D point, and a missing point is `null`. Before v2.20.0 such a sub-selection was left out of the result (strict mode: `OGMError`); a sub-field the point type does not declare still is. Since v2.21.0 the same works on relationship properties (`edges { properties { at { longitude latitude } } }`), and the typed `select` takes the object form on node and relationship properties alike: `loc: { select: { longitude: true, latitude: true } }` (the generated `PointSelectFields` / `CartesianPointSelectFields`; `SelectResult` types the selected keys). Model methods still declare the node type as their result, so a typed result for a point sub-selection comes from `SelectResult<Place, typeof select>`.

**Integers and the driver's `useBigInt` option:** results are mapped from what the driver returns. With the default (lossless) driver or `disableLosslessIntegers: true`, an `Int` comes back as a JS `number` (a Neo4j `Integer` outside the safe range becomes a `bigint`), as the generated types say. A driver created with `neo4j.driver(url, auth, { useBigInt: true })` returns every integer as a `bigint` (`Int` fields, `count()`, `totalCount`, aggregate `count` / `min` / `max` / `sum`, a point's `srid`, integer `@cypher` columns), and grafeo-ogm passes them through unchanged, so the values do not match the generated `number` types. Use the default driver configuration or `disableLosslessIntegers: true` with grafeo-ogm.

### Relationships

```graphql
type Book @node {
  # Singular relationship (one author per book)
  author: Author! @relationship(type: "WRITTEN_BY", direction: OUT)

  # Array relationship (many categories)
  categories: [Category!]! @relationship(type: "IN_CATEGORY", direction: OUT)

  # Relationship with edge properties
  reviews: [Review!]! @relationship(
    type: "HAS_REVIEW",
    direction: OUT,
    properties: "HasReview"
  )
}

type HasReview @relationshipProperties {
  createdAt: DateTime
  rating: Int
}
```

### Interfaces

```graphql
interface Entity {
  id: ID!
  name: String!
  resources: [Resource!]! @declareRelationship
}

# Directives go after `implements` — `type User @node implements Entity` is
# not valid GraphQL.
type User implements Entity @node(labels: ["User", "Entity"]) {
  id: ID! @id
  name: String!
  email: String!
  resources: [Resource!]! @relationship(type: "OWNS", direction: OUT)
}

type Organization implements Entity @node(labels: ["Organization", "Entity"]) {
  id: ID! @id
  name: String!
  website: String
  resources: [Resource!]! @relationship(type: "OWNS", direction: OUT)
}

type Resource @node {
  id: ID! @id
}
```

Interface types can be queried polymorphically via `ogm.interfaceModel('Entity')`. Results include `__typename` to discriminate concrete types.

- The interface model matches nodes by their **implementors' labels** (`MATCH (n:(User|Organization))`), so a node created with `ogm.model('User').create(...)` appears in interface queries with no extra labels. Since v2.5.0 an implementor does **not** need to carry the interface name; before v2.5.0 it had to list it in `@node(labels: [...])`, which still works.
- A `@declareRelationship` field takes its relationship `type`, `direction` and `properties` from the implementors. They must all declare the same ones; if they disagree, or an implementor has no `@relationship` on that field, `parseSchema` throws.

### Enums

```graphql
enum BookStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

type Book @node {
  status: BookStatus
}
```

The generated types declare each SDL enum as a TypeScript string enum, so filters and inputs take its members: `where: { status: BookStatus.Published }`. `options.sort` works the same way, through the generated `SortDirection` enum (`SortDirection.Asc`, `SortDirection.Desc`); a nested `orderBy` in `select` takes the strings `'ASC'` / `'DESC'`. The runtime takes the plain strings everywhere, which is what an untyped caller sends.

### Fulltext Indexes

```graphql
type Book @node
  @fulltext(indexes: [
    { name: "BookSearch", fields: ["title", "description"] }
  ]) {
  title: String!
  description: String
}
```

Relationship fulltext indexes are defined on `@relationshipProperties` types:

```graphql
type WrittenBy @relationshipProperties
  @fulltext(indexes: [{ name: "AuthorRoleSearch", fields: ["role"] }]) {
  role: String
}
```

A relationship index search (`fulltext: { author: { AuthorRoleSearch: { phrase } } }`) matches a root node through a relationship of the field's own type whose other end is a node the field reaches (of its target type; for an interface or union target, as `<field>Connection` reaches it) and the caller may read. An index can span several relationship types and endpoint labels; since v2.28.1 the other relationships in it no longer match.

`indexName` (the `@neo4j/graphql` 4+ spelling) is accepted as an alias of `name` since 2.17.0: `{ indexName: "BookSearch", queryName: "booksByTitle", fields: ["title"] }` defines the same index (`queryName` is accepted and ignored; search with the index name). Giving both with different values is [strict item 27](#27-fulltext-name-and-indexname-disagree-since-2170).

---

## Query API

### Find Methods

```typescript
import { SortDirection } from './grafeo.generated';

const Book = ogm.model('Book');

// find — returns all matching nodes
const books = await Book.find({
  where: { title_CONTAINS: 'Graph' },
  select: { id: true, title: true },
  options: { sort: [{ title: SortDirection.Asc }], limit: 10, offset: 0 },
});

// findFirst — returns first match or null
const first = await Book.findFirst({
  where: { title_CONTAINS: 'Graph' },
  select: { id: true, title: true },
});

// findUnique — find by unique identifier or null
const byIsbn = await Book.findUnique({
  where: { isbn: '978-1491930892' },
  select: { id: true, title: true },
});

// findFirstOrThrow — throws RecordNotFoundError if no match
const exact = await Book.findFirstOrThrow({
  where: { title: 'Exact Title' },
});

// findUniqueOrThrow — throws RecordNotFoundError if not found
const byId = await Book.findUniqueOrThrow({
  where: { id: 'book-1' },
});
```

### WHERE Operators

**Comparison operators:**

| Operator | Cypher | Example |
|---|---|---|
| *(equality)* | `=` | `{ name: 'Wireless Mouse' }` |
| `_NOT` | `<>` | `{ name_NOT: 'x' }` |
| `_IN` | `IN` | `{ id_IN: ['a', 'b'] }` |
| `_NOT_IN` | `NOT IN` | `{ id_NOT_IN: ['a'] }` |
| `_GT` | `>` | `{ price_GT: 10 }` |
| `_GTE` | `>=` | `{ price_GTE: 10 }` |
| `_LT` | `<` | `{ price_LT: 50 }` |
| `_LTE` | `<=` | `{ price_LTE: 50 }` |

**Duration fields:** Neo4j does not order two durations (`duration > duration` is `null`), so a range filter on a `Duration` field adds both sides to the current instant, as `@neo4j/graphql` does: `{ ttl_GT: 'P1D' }` compiles to `datetime() + n.ttl > datetime() + duration($param0)`. Before v2.15.0 `_GT` / `_LT` compiled to a plain `n.ttl > …` and never matched a row. `_GTE` / `_LTE` still match only an equal duration unless `strict: true` ([item 25](#25-_gte--_lte-on-a-duration-field-since-2150)). Durations of different units are ordered at the current instant (UTC by default): `P1M` is longer than `P27D` and shorter than `P32D` whenever the query runs, but `P1M` vs `P30D` depends on the length of the month starting today, and `P1D` orders equal to `PT24H` (while `{ ttl: 'P1D' }` does not match a stored `PT24H`: equality, `_NOT` and `_IN` compare the durations themselves).

**String operators:**

| Operator | Cypher | Example |
|---|---|---|
| `_CONTAINS` | `CONTAINS` | `{ name_CONTAINS: 'alb' }` |
| `_NOT_CONTAINS` | `NOT CONTAINS` | `{ name_NOT_CONTAINS: 'x' }` |
| `_STARTS_WITH` | `STARTS WITH` | `{ name_STARTS_WITH: 'A' }` |
| `_NOT_STARTS_WITH` | `NOT STARTS WITH` | `{ name_NOT_STARTS_WITH: 'X' }` |
| `_ENDS_WITH` | `ENDS WITH` | `{ name_ENDS_WITH: 'ol' }` |
| `_NOT_ENDS_WITH` | `NOT ENDS WITH` | `{ name_NOT_ENDS_WITH: 'x' }` |
| `_MATCHES` | `=~` (regex) | `{ name_MATCHES: '^A.*' }` |

**`_MATCHES` and the ReDoS guard.** Neo4j evaluates `=~` with Java's backtracking regex engine. `=~` is a full match: the pattern must match the whole value. Some patterns take time that grows exponentially or polynomially with the value's length, and Neo4j cannot stop a regex once it runs (see [Security](#8-_matches-redos-guard)). So every `_MATCHES` value is checked when the query compiles. A pattern is accepted only if the guard can prove it runs in linear time. Anything it cannot prove throws `OGMError`; there is no bypass.

- **Accepted:** flat patterns built from literals, escaped characters, character classes, `.`, `\d` `\w` `\s`, quantifiers on single characters, anchors, non-quantified groups and the inline flags `i` `m` `s` `d`. Two variable-length quantifiers must not compete for the same characters: they need provably different characters (`\d+[a-z]+`), or a required character between them that neither can match (`[a-z]+@[a-z]+\.[a-z]+`). One `.*` is fine (`'^foo.*bar$'`, `'(?i)^foo.*'`).
- **The contains form (since 2.28.0):** `'(?s).*term.*'` and `'(?is).*term.*'` are accepted. The pattern has to **start** with a flag group containing `s` (dot-all), and no flag group may turn a flag off (`-`). The trailing `.*` (or `.+`) must be the last thing in the pattern, followed only by `$` or `)`. Dot-all is what makes it safe: the final `.*` then always matches the rest of the value, so the engine never backtracks. Without it, `.` stops at a line break, and `(?i).*x.*` takes about 9 seconds on a 100 000-character value. That pattern is refused, and the error suggests the dot-all form. Note that `(?s)` also matches values that contain line breaks, which `(?i).*term.*` never did.
- **Refused:** alternation (`a|b`), quantified groups (`(ab)+`), lookaround, backreferences, `\Q…\E`, `\p{…}`, the flags `x` `u` `U`, and two wildcards around more than one literal (`.*a.*b.*`, `.*x.*y`). These patterns can take polynomial time, and some take exponential time.
- **Characters outside the BMP (emoji):** Java reads a pattern by code point, so an emoji is one character, as a literal or in a class (`'^😀+$'`, `'[😀-🙏]+x'`), and the rules above apply to it as to any other character: `'😀*😀*y'` is refused like `'a*a*y'`. Before v2.28.1 the guard read UTF-16 code units and accepted that pattern, which runs in exponential time. A lone (unpaired) surrogate is refused, and so are the escape forms `😀` and `\x{1F600}`.
- **Interpolating user input:** escape every regex metacharacter in the term with a backslash, one character at a time (`term.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')`). Otherwise a term like `a+` or `(` changes the pattern's shape, and the guard refuses it.
- **Plain substring search:** use `{ name_CONTAINS: term, mode: 'insensitive' }`. It needs no escaping and is always safe. `mode: 'insensitive'` lower-cases with Unicode rules; a regex `(?i)` folds ASCII only.
- **`features.filters.String.MATCHES: false`** turns `_MATCHES` off: any use of it then throws. The flag does not relax the guard.

**`mode: 'insensitive'` and a field named `mode`.** On a type that declares its own field named `mode` (a property, an `@cypher` field or a relationship), the `mode` key of its where input filters on that field, and the case-insensitivity switch is not available on that type (the generated `<Type>Where` declares only the field). Before v2.28.1 the key was always read as the switch and dropped, so `deleteMany({ where: { mode: 'dark' } })` deleted every node of the type and a policy `{ mode: 'light' }` matched everything.

**List fields** (`tags: [String!]`) are compared as a whole list, so only these operators exist for them:

| Operator | Matches when | Example |
|---|---|---|
| *(equality)* | the stored list equals the given list | `{ tags: ['a', 'b'] }` |
| `_NOT` | the stored list differs from the given list | `{ tags_NOT: ['a'] }` |
| `_IN` | the stored list equals one of the given lists | `{ tags_IN: [['a'], ['b', 'c']] }` |
| `_NOT_IN` | the stored list equals none of the given lists | `{ tags_NOT_IN: [['a']] }` |

**Relationship quantifiers:**

| Operator | Meaning | Example |
|---|---|---|
| *(bare key)* or `_SOME` | At least one related node matches | `{ categories_SOME: { name: 'Tech' } }` |
| `_NONE` | No related node matches | `{ categories_NONE: { name: 'Fiction' } }` |
| `_ALL` | Every related node matches | `{ categories_ALL: { name: 'Tech' } }` |
| `_SINGLE` | Exactly one related node matches | `{ categories_SINGLE: { name: 'Tech' } }` |

With [Node-Level Security](#node-level-security), quantifiers range over the related nodes the caller may **see**: a related node hidden by its type's `read` policy neither satisfies nor falsifies `_SOME`, `_NONE`, `_ALL`, `_SINGLE`, `rel: null` or `rel_NOT: null` (the null filters since v2.28.1; before, a hidden node counted as a related node there).

**Logical operators:**

```typescript
import { BookStatus } from './grafeo.generated';

await Book.find({
  where: {
    OR: [
      { title_CONTAINS: 'Graph' },
      { title_CONTAINS: 'Neo4j' },
    ],
    NOT: { status: BookStatus.Archived },
  },
});
```

**Null handling:**

```typescript
// Scalar null check
await Book.find({ where: { isbn: null } });        // WHERE n.isbn IS NULL
await Book.find({ where: { isbn_NOT: null } });    // WHERE n.isbn IS NOT NULL

// Relationship existence
await Book.find({ where: { author: null } });       // NOT EXISTS pattern
await Book.find({ where: { author_NOT: null } });   // EXISTS pattern
```

| Input | Compiles to |
|---|---|
| `field: null` | `field IS NULL` |
| `field_NOT: null` | `field IS NOT NULL` |
| `relationship: null` | `NOT EXISTS { MATCH … }` |
| `relationship_NOT: null` | `EXISTS { MATCH … }` |
| any other operator with `null` (`_IN`, `_GT`, `_CONTAINS`, `_SOME`, …) | throws `OGMError` |
| an unknown field with `null` | throws `OGMError`, even without `strictWhere` |

The same rules apply everywhere a `where` is accepted: policy `when` partials, nested `select` filters, and nested-write `where`. Before v2.3.0, `{ field_NOT: null }` compiled to the always-true `` n.`field_NOT` IS NULL ``, so a filter such as a policy restrictive `{ approvedAt_NOT: null }` silently matched every row.

**Connection filters (with edge properties):**

```typescript
await Book.find({
  where: {
    categoriesConnection_SOME: {
      node: { name: 'Technology' },
      edge: { isPrimary: true },
    },
  },
});
```

**Union targets:** a union's where (`ItemWhere = { Doc?: DocWhere; Post?: PostWhere }`) is keyed by member. Each member key filters the related nodes of that member, and several keys are OR-combined, so only the mentioned members match. With [Node-Level Security](#node-level-security), each member's `read` policy applies outside any negation.

```typescript
// union Item = Post | Doc
await User.find({ where: { items_SOME: { Doc: { rank: 2 } } } });
await User.find({ where: { itemsConnection_NONE: { node: { Doc: { rank: 2 } } } } });
await User.find({
  select: { items: { where: { Doc: { rank: 2 }, Post: { title: 'a' } }, select: { id: true } } },
});
// also accepted at runtime: the @neo4j/graphql member-keyed connection shape
// (the generated types offer only the `node: { Doc: … }` shape above)
// @ts-expect-error — not in the generated UserItemsConnectionWhere
await User.find({ where: { itemsConnection_SOME: { Doc: { node: { rank: 2 } } } } });
```

This holds everywhere a union where is accepted: the root `items_*` and `itemsConnection_*` filters, a nested `items` `where`, `itemsConnection` `where: { node | node_NOT: { Doc: … } }` (`edges` and `totalCount`) and `itemsAggregate(where: …)`, through the typed `select` and `selectionSet` alike. Before v2.12.0 only a root `items_*` filter compiled the member key per member: everywhere else it compiled as a node property (`n0.Doc = $param`), so lists were empty, `_SOME` / `_SINGLE` matched nothing and `_NONE` / `_NOT` / `_ALL` matched everything, and the member-keyed connection shape in a root filter was ignored (it matched every related node).

### Selection Modes

grafeo-ogm supports two mutually exclusive selection modes. Providing both `select` and `selectionSet` throws an error.

**Typed `select` API (recommended):**

```typescript
const books = await Book.find({
  select: {
    id: true,
    title: true,
    author: { select: { name: true } },                          // nested selection
    categories: { where: { name_STARTS_WITH: 'Tech' }, select: { name: true } }, // with filter
  },
});

// Simple relationship: true returns all scalar fields
const withAuthors = await Book.find({
  select: { id: true, author: true },
});
```

**String `selectionSet` (legacy, fully supported):**

```typescript
const books = await Book.find({
  selectionSet: `{
    id
    title
    author { name }
    categories { id name }
  }`,
});

// Or set a default on the model instance
Book.selectionSet = `{ id title }`;
```

Since v2.5.0, `selectionSet` field **arguments and aliases** take effect, as in the original `@neo4j/graphql-ogm`:

```typescript
const books = await Book.find({
  selectionSet: `{
    id
    t: title                                        # alias → key "t"
    recent: categories(where: { name_STARTS_WITH: "Tech" }, options: { limit: 3 }) { name }
    categoriesConnection(where: { node: { name: "Science" } }) { totalCount edges { node { name } } }
  }`,
});
```

Relationship fields accept `where` and `options` (`sort` needs APOC; `limit` / `offset`), connection fields accept `where` and, since v2.7.0, `sort` (needs APOC, see [Nested Sorting](#nested-sorting)), `<relationship>Aggregate` fields accept `where` and `directed` (see [Relationship aggregate selections](#relationship-aggregate-selections)), and any other argument throws `OGMError` rather than being ignored. Under [Node-Level Security](#node-level-security) the target type's `read` policy applies, exactly as for a typed `select` with `where`. Connection `totalCount` is filtered by the same `where` and policy as `edges`.

**Default (no selection):** Returns all scalar fields of the matched node.

### Nested Sorting

Array relationships and connection edges accept an `orderBy` clause that compiles to `apoc.coll.sortMulti` (requires the APOC plugin on the Neo4j instance). Since v2.26.0, on a server without APOC such a query throws an `OGMError` that says so (the Neo4j error is its `cause`) instead of Neo4j's raw `Unknown function 'apoc.coll.sortMulti'`.

**Array relationships** — sort by target-node scalar fields. Priority follows array order:

```typescript
await Author.find({
  select: {
    books: {
      orderBy: [{ year: 'DESC' }, { title: 'ASC' }],
      select: { id: true, title: true },
    },
  },
});
```

Singular relationships do not accept `orderBy` — sorting a single value is meaningless.

**Connection edges** — sort by **node** scalars or **`@relationshipProperties`** scalars, or mix both. Each `orderBy` entry has exactly one key: `node` or `edge`.

```typescript
await Author.find({
  select: {
    booksConnection: {
      where: { node: { published: true } },
      orderBy: [
        { edge: { since: 'DESC' } },   // sort edges first by relationship property
        { node: { title: 'ASC' } },    // then by target-node field
      ],
      select: {
        edges: {
          node: { select: { id: true, title: true } },
          properties: { select: { since: true } },
        },
      },
    },
  },
});
```

Validation rules:
- `edge` is only accepted when the relationship is declared with `@relationshipProperties`
- Fields must be scalars on the target node (for `node`) or on the relationship properties type (for `edge`)
- Direction must be `'ASC'` or `'DESC'`

**Connection `sort` in a `selectionSet`** (v2.7.0) — a connection field takes the `@neo4j/graphql`-style `sort` argument, with the same `{ node: { … } }` / `{ edge: { … } }` entries as the typed `orderBy`. It compiles to exactly the same Cypher (`apoc.coll.sortMulti`, so it needs APOC too), follows the same validation rules (an invalid entry throws `OGMError`), and combines with `where` and `totalCount`:

```typescript
await Author.find({
  selectionSet: `{
    id
    booksConnection(
      where: { node: { published: true } }
      sort: [{ edge: { since: DESC } }, { node: { title: ASC } }]
    ) {
      totalCount
      edges { properties { since } node { id title } }
    }
  }`,
});
```

`totalCount` counts the filtered edges; the sort orders `edges` only. Other connection arguments (`first`, `after`, …) are not supported and throw.

**Connection `pageInfo` and edge `cursor`** (v2.8.0) — selected in a `selectionSet` (aliases and `__typename` included) or in the typed `select` (`pageInfo: true` or `pageInfo: { select: { endCursor: true, … } }`, and `edges: { cursor: true }`). They follow `@neo4j/graphql` 5.x for a connection read without `first` / `after`: an edge's `cursor` is upstream's `offsetToCursor(offset)` (base64 of `arrayconnection:<offset>`, its position in the filtered, sorted list), `hasNextPage` and `hasPreviousPage` are `false` (every filtered edge is returned), and `startCursor` / `endCursor` are the first and last edge's cursors, `null` when there is none. They count the same list as `edges` and `totalCount`: the connection `where` and the target type's `read` policy apply.

```typescript
await Author.find({
  selectionSet: `{
    booksConnection(where: { node: { published: true } }) {
      totalCount
      pageInfo { hasNextPage endCursor }
      edges { cursor node { title } }
    }
  }`,
});
// { booksConnection: { totalCount: 2, pageInfo: { hasNextPage: false, endCursor: 'YXJyYXljb25uZWN0aW9uOjE=' },
//   edges: [{ cursor: 'YXJyYXljb25uZWN0aW9uOjA=', node: … }, { cursor: 'YXJyYXljb25uZWN0aW9uOjE=', node: … }] } }
```

Before 2.8.0 both were silently left out of the result. `pageInfo` selected without `edges` or `totalCount` keeps the `edges` key it returned before (one empty map per edge). `xConnection: true` and `edges: true` in the typed `select` still select node and edge-property scalars only, unchanged. A `pageInfo` field that `PageInfo` does not declare, `pageInfo` without a sub-selection and `cursor { … }` are left out of the result, with a warning (an `OGMError` under [strict mode](#strict-mode)).

### Automatic `__typename` for Abstract Targets

When a relationship resolves to a **union** or **interface**, `__typename` is emitted automatically into the projection — you don't need to add `__typename: true` to the select (or `__typename` to the `selectionSet`). This prevents silent discrimination failures on the client side where type guards return `false` because the discriminator was never projected.

```typescript
// Union target: __typename is synthesized from labels, no need to request it
const chapters = await Book.find({
  select: {
    chapters: {                 // chapters targets ChapterType = StandardChapter | RangeChapter
      select: { id: true },
    },
  },
});
// Each chapter still has chapter.__typename === 'StandardChapter' | 'RangeChapter'
```

Explicitly requesting `__typename: true` (or including it in a `selectionSet`) is still supported and idempotent — it will not be emitted twice.

### Sorting and Pagination

```typescript
import { BookStatus, SortDirection } from './grafeo.generated';

const books = await Book.find({
  where: { status: BookStatus.Published },
  options: {
    sort: [{ title: SortDirection.Asc }, { published: SortDirection.Desc }],
    limit: 20,
    offset: 40,
  },
});
// ORDER BY n.title ASC, n.published DESC
```

**Each sort entry carries exactly one ordering key.** `ORDER BY` precedence
comes from an entry's position in the array, never from key order inside an
object:

```typescript
// ✅ correct — precedence is unambiguous
await Book.find({ options: { sort: [{ title: SortDirection.Asc }, { published: SortDirection.Desc }] } });

// ❌ rejected — compile error, and throws at runtime
// @ts-expect-error — two keys in one sort entry
await Book.find({ options: { sort: [{ title: SortDirection.Asc, published: SortDirection.Desc }] } });
```

Why not just honour both keys? Because object key order is not a reliable
carrier for precedence. When sort input arrives through a GraphQL layer,
`graphql-js` rebuilds input objects by iterating the schema's field
definitions, so the order a client wrote is already gone before the OGM sees
it. Array position survives that trip; key order does not.

Building a sort list conditionally works the same way — push entries rather
than assembling one object:

```typescript
function sortBooks(byTitle: boolean, byDate: boolean) {
  const sort: BookSort[] = [];
  if (byTitle) sort.push({ title: SortDirection.Asc });
  if (byDate) sort.push({ published: SortDirection.Desc });
  return Book.find({ options: { sort } });
}
```

---

## Mutation API

### Create

```typescript
const Book = ogm.model('Book');

// Create one or more nodes
const result = await Book.create({
  input: [{
    title: 'Graph Databases',
    isbn: '978-1491930892',
    author: { connect: { where: { node: { name: 'Jim Webber' } } } },
    categories: {
      create: [{ node: { name: 'Technology' }, edge: { isPrimary: true } }],
    },
  }],
});
// result: { info: { nodesCreated, relationshipsCreated }, books: [...] }
```

### Create Many

```typescript
// Bulk create (scalar properties only, no nested ops)
const { count } = await Book.createMany({
  data: [
    { title: 'Book A', isbn: '111' },
    { title: 'Book B', isbn: '222' },
  ],
  skipDuplicates: true, // uses MERGE on unique fields
});
```

- Items may have different keys: each item gets every field it supplies. A field an item omits gets what `create()` would give it — a generated `@id`, its `@default`, or nothing — and an explicit `null` stays `null`.
- With `skipDuplicates`, the `MERGE` key is the `@id` / `@unique` fields that **every** item supplies, and `count` is the number of nodes actually **created** (skipped duplicates aren't counted).
- Relationship fields are rejected in any item; use `create()` for nested writes.

### Update

```typescript
const result = await Book.update({
  where: { id: 'book-1' },
  update: { title: 'Updated Title' },
  connect: {
    categories: [{ where: { node: { name: 'Science' } } }],
  },
  disconnect: {
    categories: [{ where: { node: { name: 'Fiction' } } }],
  },
});
```

- **Connect** links every target matching its `where`. A `where` that matches nothing is a no-op: the update still applies and the node is still returned (as in `@neo4j/graphql`).
- **Disconnect** with `[{}]` / `null` removes every relationship of that type — under [Node-Level Security](#node-level-security), only to targets the context can **read**.
- Every connect and disconnect returns the updated node exactly once, however many relationships it touched.
- A key that is neither a property nor a relationship of the type throws `OGMError` (`Unknown field …`) instead of being written as a stray property — at every depth.

### Update Many

```typescript
// Bulk update (returns count only, no connect/disconnect)
const { count } = await Book.updateMany({
  where: { published_LT: '2020-01-01' },
  data: { isbn: null },
});
```

### Delete

```typescript
// Simple delete
await Book.delete({ where: { id: 'book-1' } });

// Cascade delete related nodes
await Book.delete({
  where: { id: 'book-1' },
  delete: {
    categories: [{ where: { node: { name: 'Temp Category' } } }],
  },
});
```

Cascade semantics:

- Each item deletes only the related nodes matching its `where`. An empty item (`{}`) deletes every related node of that relationship.
- An item may be a single object or an array of items.
- With [Node-Level Security](#node-level-security), each cascaded node must also pass its own type's `delete` policy. Nodes the policy rejects are kept.
- A `delete` nested inside a cascade item (multi-level cascade) throws `OGMError`, as do unknown keys in a cascade item.

> **Behavior change in v2.3.0:** before v2.3.0 the per-item `where` was ignored and the cascade deleted **every** related node, including nodes shared with other records. If you relied on that, pass `{}` explicitly.

### Delete Many

```typescript
const { count } = await Book.deleteMany({
  where: { title_CONTAINS: 'Draft' },
});
```

### Upsert

```typescript
// Create if not found, update if exists (scalar properties only)
const book = await Book.upsert({
  where: { isbn: '978-1491930892' },
  create: { title: 'Graph Databases', isbn: '978-1491930892' },
  update: { title: 'Graph Databases, Updated' },
  select: { id: true, title: true },
});
```

- `where` must contain at least one `@id` / `@unique` field, and **only** such fields — it becomes the `MERGE` key. Any other key (a plain field, an operator like `name_CONTAINS`, `AND` / `OR`) or a `null` value throws. For a non-unique match, use `findFirst()` followed by `create()` / `update()`.
- On the create branch, `@id` fields are generated (unless supplied) and `@default` values applied, exactly as `create()` does.
- `upsert` writes scalars only: relationship fields in `create` / `update` throw.

### Label Management

```typescript
// Set, add, or remove labels on existing nodes
await Book.setLabels({
  where: { id: 'book-1' },
  addLabels: ['Published', 'Featured'],
  removeLabels: ['Draft'],
});

// Query with additional runtime labels
const activeBooks = await Book.find({
  where: { title_CONTAINS: 'Graph' },
  labels: ['Active'],  // MATCH (n:`Book`:`Active`)
});
```

### Nested Mutations

Create, connect, disconnect, and cascade-delete related nodes in a single operation:

```typescript
await Book.create({
  input: [{
    title: 'Graph Databases',
    categories: {
      create: [{
        node: { name: 'Technology' },
        edge: { isPrimary: true },  // relationship properties
      }],
    },
    author: {
      connect: {
        where: { node: { name: 'Jim Webber' } },
        edge: { role: 'Primary Author' },
      },
    },
  }],
});
```

Nested writes inside `update` take one item per operation group:

```typescript
await Book.update({
  where: { id: 'book-1' },
  update: {
    categories: [
      {
        disconnect: [{}],                                         // drop all current categories…
        create: [{ node: { name: 'New' }, edge: { isPrimary: true } }], // …and link a new one
      },
    ],
  },
});
```

- **Order within an item**: `delete`, `disconnect`, `connect`, `create`, `update`. So `disconnect: [{}]` + `create` replaces the relationship set. This is **not** the `@neo4j/graphql` 5.x order, which runs `update` before `connect` / `create` (`delete`, `disconnect`, `update`, `connect`, `create`). In 2.x an item's `update` therefore also matches the nodes its own `connect` / `create` just linked. To update only the existing relationships, put the `update` in an earlier item of the same field (items run in array order), or turn on [strict mode](#19-op-order-in-update-since-290), which takes the `@neo4j/graphql` order. At the root, 2.x runs the `update` body before the root `disconnect` (and the root `connect` last); `@neo4j/graphql` and strict mode run the root `disconnect` first.
- **Nested connect / disconnect** recurse: `connect: { posts: [{ where, connect: { tags: [...] } }] }` links the post *and* its tags (max 5 levels).
- **`connectOrCreate` and root `create` / `connectOrCreate` / `delete`** (the `@neo4j/graphql` 5.x shapes) are applied under [strict mode](#43-connectorcreate-and-root-create--connectorcreate--delete-in-update-since-2220) only; 2.x ignores them and warns.
- **Interface and union relationships** work for every nested op. Key the input by member type (`pets: { Dog: { create: [...] } }`), or use the flat shape and name the implementer on create (`create: [{ node: { Dog: { name: 'Rex' } } }]`).
- With [Node-Level Security](#node-level-security), every target applies its own policy: `read` to connect / disconnect, `create` (+ `WITH CHECK`) to nested creates, `update` to nested updates, `delete` to nested deletes.
- **Each row sees the writes of the rows before it.** The nested ops run once per matched row (each root, and each target of an enclosing nested `update`), in no guaranteed order, and each run sees what the earlier runs of the same statement wrote, as in `@neo4j/graphql`. So when two roots share a related node, a node that one root's nested `create` links to it is also matched by the other root's nested `update`.
- **Known limitation: a `connect` / `create` on a field an enclosing nested `update` iterates** (`charts → categories → charts → categories`). Every later row's nested `update` matches the links the earlier rows added and runs its ops on them again, so the work can grow geometrically with the matched rows (5 charts: about 7,300 nodes created). Snapshot semantics, where each row matches the graph as it was before the statement, are not available in 2.x in either mode. Since 2.8.0 the OGM logs one `warn` per such shape (default mode). Split the write into separate calls, or narrow the nested `where`.

---

## Strict mode

```typescript
const ogm = new OGM({ typeDefs, driver, logger, strict: true });
```

Some input shapes compile to something other than what they say. A typo'd connect key widens the connect to every node. A fulltext `score` inside `OR` is ignored. Fixing these in place would change results that existing code may rely on, so 2.x keeps the old behaviour by default and adds an opt-in switch:

- **`strict` off (the 2.x default).** An input that already worked compiles byte for byte as in the previous release and returns the same result, apart from the fixes listed in the [CHANGELOG](./CHANGELOG.md): a query the server rejected, a result that was always empty or always dropped, or input that used to throw (some are summed up under "Not behind the switch" at the end of this section). The first time an OGM instance sees one of the shapes below, it logs one `warn` through `logger`, naming the problem and ending in "Enable `strict: true` (default in 3.0) to …". Each warning is logged once per OGM instance and shape, so hot paths don't spam the log. Two items warn differently: `Neo4jRecordFactory.dateTime` (item 21), a static helper, emits a `DeprecationWarning` through `process.emitWarning` once per process, and the standalone `cloneSubgraph` (item 26) warns once per `logger`. Item 49, a performance change whose default output is already correct, does not warn.
- **`strict: true`.** The corrected behaviour: the shape throws `OGMError` or compiles to what the input means. Strict mode never warns.
- **3.0** makes `strict: true` the default. Turn it on now in new code, and use the warnings to find the call sites to fix in existing code.

Generated types are the same in both modes, except that root operation types are left out under strict (item 30): pass `strict` to `generateTypes()`, or set it in `grafeo.config.*` for `grafeo generate`, to the same value as your OGM.

#### 1. Unknown keys in connect / disconnect items

A key the item is not compiled from is ignored, so a typo leaves the item with no filter.

```typescript
// @ts-expect-error — `wehre` is a typo (the generated types reject it; untyped callers get this)
await users.update({ where: { id }, connect: { pets: [{ wehre: { node: { id: petId } } }] } });
// default: links EVERY Pet (and warns) · strict: OGMError: Unknown key(s) "wehre" in a connect item on "pets"
```

Allowed keys: `where`, `edge`, `overwrite`, `connect` (connect) and `where`, `disconnect` (disconnect). Connect-all `[{}]` and the blanket disconnect `null` / `{}` are not affected.

#### 2. Unknown edge-property keys

```typescript
// @ts-expect-error — `rolee` is a typo
await users.update({ where: { id }, connect: { posts: [{ where: { node: { id: postId } }, edge: { rolee: 'author' } }] } });
// default: stores a stray `rolee` property on the relationship (and warns) · strict: OGMError: Unknown field "rolee" in the edge input …
```

Applies to `edge` on connect, nested create and nested update.

#### 3. `upsert` with more than one unique key in `where`

```typescript
await users.upsert({ where: { id: 'u2', email: 'a@x.com' }, create: {}, update: { name: 'A' } });
// default: MERGE on {id, email} misses the existing node with that email → duplicate (and warns)
// strict: OGMError: upsert "where" must name exactly one @id / @unique field
```

#### 4. Blanket disconnect on a shared relationship type

```graphql
type User @node {
  pets: [Pet!]! @relationship(type: "HAS", direction: OUT)
  toys: [Toy!]! @relationship(type: "HAS", direction: OUT)
}
```

```typescript
await users.update({ where: { id }, disconnect: { pets: null } });
// default: OPTIONAL MATCH (n)-[r:HAS]->()     — unlinks the toys too (warned once when the OGM is built)
// strict:  OPTIONAL MATCH (n)-[r:HAS]->(:Pet) — only the pets
```

Abstract targets are restricted to their members' labels.

#### 5. `labels` on `upsert` / `createMany({ skipDuplicates })`

```typescript
await users.upsert({ where: { email }, create: {}, update: {}, labels: ['Vip'] });
// default: SET n:Vip after the MERGE — an existing user it matched becomes Vip too (and warns)
// strict:  ON CREATE SET …, n:Vip    — only a newly created user gets the label
```

#### 6. Fulltext `score` inside `OR` / `AND` / `NOT`

```typescript
await books.find({ fulltext: { OR: [{ BookSearch: { phrase: 'dune', score: 2 } }, { BlurbSearch: { phrase: 'dune' } }] } });
// default: the branch score is ignored (and warns) · strict: only BookSearch hits scoring ≥ 2 are kept from that branch
```

#### 7. `@include` / `@skip` in a `selectionSet`

```typescript
await books.find({ selectionSet: '{ id title @include(if: false) }' });
// default: title is returned anyway (and warns) · strict: title is omitted
```

Only a literal `if: true | false` is supported. `$variables` are still rejected.

#### 8. `mode: 'insensitive'` with `_IN` / `_NOT_IN`

```typescript
await books.find({ where: { mode: 'insensitive', title_IN: ['DUNE'] } });
// default: case-sensitive, misses "Dune" (and warns) · strict: toLower(n.title) IN [...lowered list], matches "Dune"
```

String fields only. Other fields compare as-is in both modes.

#### 9. The same response key with different arguments

```typescript
await books.find({ selectionSet: '{ reviews(where: { stars: 5 }) { id } reviews(where: { stars: 1 }) { body } }' });
// default: the first selection wins, the second is dropped (and warns)
// strict: OGMError: Fields "reviews" conflict because they have differing arguments. Use different aliases …
```

Only selections that can apply to the same object conflict. Fragments on types that can never be the same node, such as `... on Dog { pals(where: A) { id } } ... on Cat { pals(where: B) { id } }`, are valid GraphQL. They never warn. In strict mode each type gets its own arguments; by default the first selection is used for both, as in 2.5.x.

#### 10. Differently aliased `edges`, `node` or `properties` in one connection

```typescript
await books.find({ selectionSet: '{ reviewsConnection { a: edges { node { id } } b: edges { node { body } } } }' });
// default: only `a`, holding both selections merged (and warns) · strict: `a` and `b`, each with its own selection

await books.find({ selectionSet: '{ reviewsConnection { edges { a: node { id } b: node { body } } } }' });
// default: each edge has only `a: { id, body }` (and warns) · strict: `a: { id }` and `b: { body }`
```

`properties` keys inside one `edges` work the same way.

#### 11. Reads of an interface / union field whose relationship type another field shares

```graphql
type User @node {
  resources: [Resource!]! @relationship(type: "HAS", direction: OUT) # interface Resource = Doc | Image
  vaults: [Vault!]! @relationship(type: "HAS", direction: OUT)
}
```

```typescript
await users.find({ select: { resources: { select: { id: true } } } });
// default: [(n)-[:HAS]->(n0) | …]                          — the vaults too, with __typename null (warned once when the OGM is built)
// strict:  [(n)-[:HAS]->(n0) WHERE (n0:Doc OR n0:Image) | …] — only the members
```

Every read path is restricted (since 2.6.2): nested lists, connection `edges` and `totalCount`, `resources_SOME` / `_NONE` / `_ALL` / `_SINGLE`, connection filters, `resources: null`, `count` and `aggregate`. Writes were restricted in 2.5.1.

#### 12. Field names the type doesn't declare (since 2.6.3)

```typescript
await plans.find({ selectionSet: '{ id nmae }' });
// default: RETURN n { .`id`, .`nmae` } — `nmae` comes back null (and warns)
// strict: OGMError: Unknown field "nmae" in selectionSet on type "Plan".

await plans.find({ selectionSet: '{ id ownerzAggregate { count } }' }); // no relationship "ownerz"
// default: the field is left out of the result (and warns)
// strict: OGMError: Unknown field "ownerzAggregate" in selectionSet on type "Plan".
```

A known field is a property (`@cypher` fields included), a relationship, `<relationship>Connection`, `<relationship>Aggregate { … }` (since 2.7.0, see [Relationship aggregate selections](#relationship-aggregate-selections)) or `__typename`. Every selection is checked: root fields, nested relationship selections, connection `node` selections, edge `properties` (against the `@relationshipProperties` type), `create` / `update` / `upsert` response selections (`info { … }` is allowed) and `InterfaceModel`. A field inside an inline fragment is checked against the fragment's type; a field selected on an interface without a fragment must be declared on the interface. The typed `select` API gets the same check for its keys, edge `properties` included. A connection's own keys (`edges`, `node`, `properties`, `totalCount`) are not part of this check, and an aggregate's own keys (`count`, `node`, `edge`, the aggregates) are validated by the aggregate itself, in both modes. In 2.6.3 every `<relationship>Aggregate` was reported unknown, because the OGM did not compile it; since 2.7.0 it returns the aggregate and does not warn. Only a bare `ownersAggregate` without a selection of aggregates is still unknown.

Since 2.8.0 the fields of a connection's `pageInfo` are checked against `PageInfo` (`hasNextPage`, `hasPreviousPage`, `startCursor`, `endCursor`, `__typename`). An unknown one is left out of the result and warns, or throws under strict.

#### 13. A nested delete that reaches a node the update still holds (since 2.8.0)

A nested `delete` whose target type is the type of the root, or of an enclosing nested-update target, can delete that node through a cycle: a chart's tags' charts include the chart itself.

```typescript
await charts.updateMany({ where: { id_IN: ['c1', 'c4'] }, data: { tags: [{ update: { node: { charts: [{ delete: [{}] }] } } }] } });
// default: { count: 2 } — the deleted roots are still counted (and warns)
// strict:  { count: 0 } — a deleted root is neither counted nor returned, and its remaining nested writes are skipped
```

By default the statement compiles exactly as in 2.7.0. When a later clause reads or writes the deleted node (the `update` response, a nested `create` or `connect` from it), the server rejects the statement with `Neo.ClientError.Statement.EntityNotFound`. Since 2.8.0, when the OGM owns the transaction (auto-commit, or a caller `session`), it then re-runs the statement once with the deleted node's remaining writes skipped, so `update` returns the surviving roots. In a caller `transaction` the server has already rolled the transaction back, so the error is still thrown (and warned about once). Strict mode compiles the guard up front, in every transaction.

#### 14. Connect `overwrite: false` (since 2.8.0)

```typescript
await users.update({ where: { id }, connect: { teams: [{ where: { node: { id: teamId } }, edge: { role: 'admin' }, overwrite: false }] } });
// default: MERGE … SET r.role = … — an existing relationship's role is overwritten (and warns)
// strict:  MERGE … ON CREATE SET r.role = … — an existing relationship is left unchanged; a missing one is created with the edge values
```

Applies to every connect: top-level, nested in `create` / `update`, per union or interface member, and inside another connect. Without `edge` values the flag changes nothing, so it does not warn. In `@neo4j/graphql`, `overwrite: false` instead made the mutation fail (through APOC) when the relationship already existed.

#### 15. `@default` on relationship properties (since 2.8.0)

```graphql
type Membership @relationshipProperties {
  role: String! @default(value: "member")
}
```

```typescript
await users.update({ where: { id }, connect: { teams: [{ where: { node: { id: teamId } } }] } });
// default: the new relationship has no `role` (and warns, once per properties type and field)
// strict:  the new relationship gets role: "member"
```

Strict applies the default whenever a relationship is created without the property: nested `create` (in `create` and `update`) and the create branch of every connect. As with node `@default`, an explicit `null` is kept, a connect to a relationship that already exists leaves it as it is, and an edge `update` never applies defaults. The generated `<Props>CreateInput` keeps the field required, because by default an omitted value is still not written.

#### 16. Pagination fields selected in the wrong shape (since 2.8.0)

```typescript
await plans.find({ selectionSet: '{ ownersConnection { pageInfo edges { cursor { x } } } }' });
// default: `pageInfo` and `cursor` are left out of the result (and warns)
// strict: OGMError: Field "pageInfo" in selectionSet on type "PlanOwnersConnection" is an object (PageInfo) and needs a sub-selection, e.g. "pageInfo { hasNextPage endCursor }".
```

The same applies to a `PageInfo` field given a sub-selection, and in the typed `select` to `pageInfo` that is neither `true` nor `{ select: { … } }` and to `cursor` that is not `true`.

#### 17. Known fields selected in the wrong shape (since 2.8.0)

```typescript
await users.find({ selectionSet: '{ id name { first } posts postsConnection }' });
// default: `name` is left out, `posts` and `postsConnection` come back null (and warns)
// strict: OGMError: Field "name" in selectionSet on type "User" is a scalar field (String) and takes no sub-selection: select it as "name".
// strict: OGMError: Field "posts" in selectionSet on type "User" is a relationship to Post and needs a sub-selection, e.g. "posts { … }".

// @ts-expect-error — both shapes are wrong (`name` takes `true`; `selct` is a typo)
await users.find({ select: { name: { select: {} }, posts: { selct: { id: true } } } });
// default: both are left out of the result (and warns)
// strict: OGMError: Field "name" in select on type "User" is a scalar field (String): select it with `name: true`.
```

Checked wherever unknown fields are (#12): nested selections, connection `node` and edge `properties`, inline fragments. In the typed `select`, a scalar or edge property must be `true`, and a relationship `true` (all scalar fields) or an object with only `select`, `where` and `orderBy`. An unknown key next to a usable `select` / `where` / `orderBy` is ignored in 2.x, as before; on its own the field is left out. A relationship given `{}` (every key of the generated object type is optional) is left out of the result in 2.x, with a one-time warning; under `strict: true` it selects all scalar fields of the target, as `true` does.

Since v2.23.0 the same check covers a typed connection select, which was dropped silently in both modes before:

```typescript
await users.find({
  // @ts-expect-error — `edges` takes `node` directly, not `select`
  select: { postsConnection: { select: { edges: { select: { node: { select: { title: true } } } } } } },
});
// default: { postsConnection: { edges: [{}, …] } } — node and properties are left out (and warns)
// strict:  OGMError: Unknown field "select" in select on type "UserPostsRelationship". `node`, `properties` and `cursor` go directly under `edges`, without a `select`: …
```

A connection takes `true` or `{ select, where?, orderBy? }` (`select` required, as in the generated types); its `select` takes `edges`, `totalCount` (`true`) and `pageInfo` ([item 16](#16-pagination-fields-selected-in-the-wrong-shape-since-280)); `edges` takes `true` or `{ node, properties, cursor }`; `node` and `properties` take `true` or `{ select: { … } }`. Anything else is reported with the warning codes `select-unknown-field` / `select-field-shape`; 2.x output is unchanged.

#### 18. Typed `select` `where` / `orderBy` under a union (since 2.8.0)

```typescript
// union Media = Post | Video, both with `tags`
await feeds.find({
  select: { items: { select: { tags: { select: { name: true }, where: { name_STARTS_WITH: 'a' }, orderBy: [{ name: 'ASC' }] } } } },
});
// default: every tag of every item, unsorted — `where` and `orderBy` are ignored (and warns)
// strict:  each member's tags filtered (AND the Tag read policy) and sorted
```

A relationship selected on a union type compiles to one branch per member, and before 2.8.0 the branches never read the typed `where` or `orderBy`. In strict mode each member applies them to its own relationship. The `selectionSet` form (`items { ... on Post { tags(where: …) { … } } }`) is not affected: it throws `OGMError` (since 2.5.0) rather than ignoring the arguments.

#### 19. Op order in `update` (since 2.9.0)

Within a nested update item:

```typescript
// the user wrote post A ("old"); post B ("old") is not linked yet
await users.update({
  where: { id },
  update: { posts: [{ where: { node: { title: 'old' } }, update: { node: { title: 'new' } }, connect: [{ where: { node: { id: 'B' } } }] }] },
});
// default: A and B are both renamed — connect runs first, so the update also matches B (and warns)
// strict:  only A is renamed — update runs first, on the existing relationships, as in @neo4j/graphql
```

By default the ops of one item run as `delete`, `disconnect`, `connect`, `create`, `update`. Strict mode runs `delete`, `disconnect`, `update`, `connect`, `create`, the `@neo4j/graphql` 5.x order. The warning is logged only for an item that has `update` together with `connect` or `create`. Items still run in array order in both modes.

The root arguments of `update()` follow the same rule:

```typescript
// the user wrote posts A and B ("old")
await users.update({
  where: { id },
  update: { posts: [{ update: { node: { title: 'new' } } }] },
  disconnect: { posts: [{ where: { node: { id: 'A' } } }] },
});
// default: A is unlinked but renamed too — the update body runs before the root disconnect (and warns)
// strict:  A is unlinked and keeps "old" — the root disconnect runs first, as in @neo4j/graphql
```

By default `update()` runs the `update` body (root `SET`, then the nested ops of each relationship field), then the root `disconnect`, then the root `connect`. Strict mode runs the root `disconnect` first, then the `update` body, then the root `connect`: the `@neo4j/graphql` 5.x order (`delete`, `disconnect`, `update`, `connect`, `create`). So under strict mode a blanket root `disconnect: { posts: null }` no longer removes what a nested `create` / `connect` on `posts` just added, and a nested `delete` no longer reaches a node the root `disconnect` unlinked. The warning is logged only when the root `disconnect` names a relationship type that a nested `update`, `connect`, `create` or `delete` also writes.

#### 20. A connection selected under a union (since 2.9.0)

```typescript
// union Media = Post | Video — Post.tags: -[:TAGGED]->, Video.tags: <-[:LABELED]-
await feeds.find({
  select: { items: { select: { tagsConnection: { select: { edges: { node: { select: { name: true } } } } } } } },
});
// default: every member read through Post's relationship — Video's edges come back empty or wrong (and warns)
// strict:  each member read through its own relationship (AND the Tag read policy)
```

A union type has no relationships of its own: a `<rel>Connection` selected on it is compiled with the relationship of the first member that declares the field. A member whose relationship has another type, direction, target or edge-properties type gets that member's edges instead of its own, in `edges`, `totalCount` and `pageInfo`, through the typed `select` and `selectionSet` fragments alike. In strict mode each such member gets its own branch, and an argument that member's relationship cannot take (such as a `sort` on a field its target lacks) throws `OGMError`. Unions whose members all share one relationship are not affected and never warn.

#### 21. `Neo4jRecordFactory.dateTime` time-zone strings (since 2.9.0)

`Neo4jRecordFactory` is a static test helper with no OGM instance, so it takes its own option: `Neo4jRecordFactory.dateTime(iso, { strict: true })`. It becomes the default in 3.0.

```typescript
Neo4jRecordFactory.dateTime('2024-07-01T10:00:00+05:00[Europe/Berlin]');
// default: 10:00+05:00[Europe/Berlin] (and warns) · strict: TypeError, timezone and offset do not match
Neo4jRecordFactory.dateTime('2024-07-01T10:00:00[us/eastern]');
// default: [us/eastern] (and warns) · strict: [US/Eastern], as the driver returns it
```

Strict matches what the driver returns for `datetime(iso)` on Neo4j 5.26 in all of these cases. It throws where Neo4j rejects the string:

- an offset the zone does not have at that wall time, including any offset inside a DST gap (either offset in a DST overlap is fine);
- an offset outside ±18:00, or with minutes over 59 (`+05:75` reads as `+06:15` by default);
- a zone id that java.time lacks: `EST`, `MST`, `HST`, `ROC`, `GMT+0`, `GMT-0`, or an offset written as an id such as `[+05:00]`;
- a date with an offset or zone but no time (`2024-07-01Z`);
- (v2.16.0) a day its month does not have (`2024-02-30`, `2023-02-29`);
- (v2.16.0) text Neo4j cannot parse: a space before the time, surrounding whitespace, more than nine fractional digits, a time that mixes `10:00` and `0000`, an unsigned year of five or more digits, or a non-ISO format such as RFC 2822 (strict no longer falls back to `Date` for these).

Strict also reads with Neo4j's grammar where the default still uses `Date` (v2.16.0): `2024-001` and `202402` are UTC midnight on any machine, and a signed basic year (`+20240101`) is the year 20240101, as on the server.

Strict also spells a zone id as Neo4j does: ids match case-insensitively and keep their alias (`[asia/calcutta]` gives `Asia/Calcutta`).

By default each of these keeps its v2.8.0 value. The first time each kind is seen, it emits one `DeprecationWarning` through `process.emitWarning`, with a code from `GRAFEO_RECORD_FACTORY_ZONE_OFFSET_MISMATCH`, `_OFFSET_RANGE`, `_ZONE_ID_UNSUPPORTED`, `_ZONE_ID_CASE`, `_DATE_ONLY_ZONE`, and since v2.16.0 `_INVALID_DATE`, `_UNPARSEABLE`, `_LEGACY_PARSE` or `_READ_DIFFERS`. Strings that threw before read as Neo4j reads them in both modes: `[Z]` is offset 0 with no zone id, and an hour without minutes (`10+01:00`) is read (2.9.0); week dates (`2024-W01-1`), quarter dates (`2024-Q1-01`), ordinal dates with a time (`2024-001T10:00`) and one-digit fields (`2024-1-1T1:2:3`) are read (v2.16.0).

#### 22. Unknown keys in nested write inputs (since 2.10.0)

```typescript
// the user wrote posts A and B ("old")
await users.update({
  where: { id },
  // @ts-expect-error — `wher` is a typo
  update: { posts: [{ wher: { node: { id: 'A' } }, update: { node: { title: 'new' } } }] },
});
// default: A and B are both renamed — "wher" is ignored, so the update has no filter (and warns)
// strict:  OGMError: Unknown key(s) "wher" in a nested update item on "posts". Allowed: "where", "update", …
```

The nested write objects are compiled from a fixed set of keys, and before 2.10.0 any other key was ignored. A typo'd `wher` widens the item's `update` to every related node. `updat`, `creat`, `egde` next to `node`, and a node field next to `edge` in a nested `update` are dropped. Allowed keys, which are exactly the keys of the generated input types:

| Input | Allowed keys |
|---|---|
| nested update item (`update: { posts: [ … ] }`, also per union / interface member) | `where`, `update`, `connect`, `disconnect`, `create`, `delete` |
| relationship field in `create()` or in a nested create's `node` | `create`, `connect` |
| nested create item, when it has `node` | `node`, `edge` |
| an item's `update`, when it has `node` or `edge` | `node`, `edge` |

A nested create item without `node` and an `update` without `node` / `edge` are the flat forms: every key is a field of the target type, and an unknown one throws in both modes (since 2.5.0). Keys set to `undefined` are ignored. Connect / disconnect items are [item 1](#1-unknown-keys-in-connect--disconnect-items). The warning code is `nested-write-unknown-key`, logged once per OGM instance, input shape, field and key set.

#### 23. `@node(labels: [...])` replaces the type name (since 2.11.0)

```graphql
type Person @node(labels: ["Human"]) { id: ID! @id @unique  name: String }
```

```typescript
await people.find({ where: { name: 'Ann' } });
// default: MATCH (n:Person)                 — a :Human node written by @neo4j/graphql is not found (warned once when the OGM is built)
// strict:  MATCH (n:Human)                  — as in @neo4j/graphql
await people.create({ input: [{ name: 'Ann' }] });
// default: CREATE (n:Person:Human { … })    · strict: CREATE (n:Human { … })
// db push / assertIndexesAndConstraints:
// default: Person_id_unique FOR (n:Person)  · strict: Human_id_unique FOR (n:Human)
```

In `@neo4j/graphql` the listed labels are used **instead of** the type name: reads match all of them, creates write exactly them, and constraints and indexes go on the first one. 2.x matches the type name, creates the type name plus the listed labels, and puts constraints, fulltext and vector indexes on the type name. Strict mode follows upstream everywhere a node's label is used: root reads and writes, relationship targets (selections, connections, `<rel>Aggregate`, filters), connect / disconnect, nested create, `upsert`, `createMany`, `setLabels`, cascade delete, the members of an interface or union (`MATCH (n:((K9&Pet)|Cat))`, per-member policy predicates), and `db push` / `assertIndexesAndConstraints`. The runtime `labels` argument is added on top, as before. `__typename` is still the GraphQL type name: strict mode tells members apart by their label sets (`CASE WHEN n:K9:Pet THEN 'Dog' …`, in declaration order, so give each member a label set no other member's nodes carry).

- **Labels that include the type name** (`@node(labels: ["Book", "Resource"])` on `Book`): nodes grafeo-ogm wrote are unchanged, but strict reads also require `:Resource`, and constraints go on the first label. With `["Resource", "Book"]` they move to `:Resource`, so a `@unique` field declared on several such types is unique across all of them, as upstream.
- **`$jwt` / `$context` placeholders** in `labels` (supported by upstream) are not supported. 2.x keeps matching by the type name and rejects the label on create; strict mode throws `OGMError` when the OGM is built.
- **`db push`** has no OGM to read `strict` from: set `strict: true` in `grafeo.config.*` (or pass `--strict`) to the same value as your OGM. Without it, push keeps planning on the type name and prints a warning for each such type.

Only types whose `labels` are not just their own name are affected, and only they warn. **Switching is a data migration**: every node grafeo-ogm created carries the extra type-name label, and its constraints sit on the type name. Strict mode still finds those nodes (they carry the listed labels too), but new nodes no longer get the type-name label, and `db push --strict` creates the constraints on the first listed label and reports the old `Person_id_unique` as an orphan, which `--force-drop` removes. For each such type:

```cypher
// 1. before `db push --strict`: the first listed label must be unique where the
//    constraint will be (it may now cover nodes of other types or written by others)
MATCH (n:Human) WITH n.id AS id, count(*) AS c WHERE c > 1 RETURN id, c;
// 2. optional: drop the type-name label from nodes grafeo-ogm wrote (only if
//    nothing else in your app matches :Person)
MATCH (n:Human:Person) REMOVE n:Person;
```

Staying on the default instead and reading nodes written by `@neo4j/graphql`? Add the type name to them (only if every `:Human` node is a `Person`): `MATCH (n:Human) WHERE NOT n:Person SET n:Person`.

#### 24. List `@cypher` fields (since 2.14.0)

```graphql
type User @node {
  id: ID! @unique
  tags: [String] @cypher(statement: "MATCH (this)-[:TAGGED]->(t) RETURN t.name AS tags ORDER BY t.pos", columnName: "tags")
}
```

```typescript
await users.find({ where: { id }, select: { tags: true } });
// default: [{ tags: 'x' }]               — one element, from whichever row comes first (and warns)
// strict:  [{ tags: ['x', 'y', 'x'] }]   — every row, in order, duplicates kept, as in @neo4j/graphql
```

Since 2.4.0 every `@cypher` field is reduced to its statement's first row (`head(collect(tags))`), which suits a scalar but cuts a list field that returns one row per element down to a single element. `@neo4j/graphql` 5.x `UNWIND`s the column and `collect`s every element, and strict mode does the same: a statement that returns one row per element gives the whole list, one that returns a single row holding a list gives that list (as in default mode), several list rows are concatenated, `null` elements are dropped, and no rows give `[]` (default mode: `null`). Each node is still returned exactly once. This applies everywhere the field is read: `select` / `selectionSet` at the root, through relationships and connections, in interface / union fragments and `InterfaceModel`, in mutation responses, and in `where` (`tags: ['x', 'y']`, `tags_IN`, `posts_SOME: { tags: … }`), which then compares the list the field returns. Scalar `@cypher` fields are unchanged in both modes, and list fields are not sortable (the generated sort input leaves them out). Through a relationship the field is projected inline, so an aggregating statement still throws there in both modes (see [Limitations](#limitations)). The warning code is `cypher-list-field`, logged once per OGM instance, type and field.

#### 25. `_GTE` / `_LTE` on a Duration field (since 2.15.0)

```typescript
// stored: a.ttl = P1M, b.ttl = P27D, c.ttl = P1D
await tasks.find({ where: { ttl_GTE: 'P27D' } });
// default: [b]       — n.ttl >= duration($param0): only the equal duration (and warns)
// strict:  [a, b]    — datetime() + n.ttl >= datetime() + duration($param0)
```

Neo4j does not order durations, so `n.ttl >= $p` is `null` unless the two durations are equal, and `_GTE` / `_LTE` behaved as equality. Strict mode compares them as `_GT` / `_LT` do since 2.15.0 in both modes (see [Duration fields](#where-operators)): both sides are added to the current instant, as in `@neo4j/graphql`. This applies wherever a where is accepted: root, relationship and connection filters (including `Duration` relationship properties in `edge`), nested selection `where`, `<rel>Aggregate(where)`, `aggregate()`, policy `when` partials and connect `where`. **Deprecated:** relying on `_GTE` / `_LTE` to match only equal durations; use the bare field (`{ ttl: 'P27D' }`) for that. The warning code is `duration-range-equality`, logged once per OGM instance, type and field.

#### 26. `$cloneSubgraph` reference relationships between owned nodes (since 2.16.0)

```typescript
// Book A owns chapters c1 and c2, and c1 -[:NEXT]-> c2 is listed in referenceRelationships
await ogm.$cloneSubgraph('book-a', config);
// default: c1' -[:NEXT]-> c2' and c1' -[:NEXT]-> c2 (back into the source; warns)
// strict:  c1' -[:NEXT]-> c2' only
```

APOC clones every relationship among the owned nodes, clone to clone, whatever its type. Phase 2 then re-attached each reference relationship from the clone to the original's target, also when that target was itself an owned node, so the clone got the relationship twice: once to its own copy and once into the source subgraph. Strict mode re-attaches only references whose target is outside the cloned subgraph. References to shared nodes (a language, a status) are re-attached in both modes. The standalone `cloneSubgraph(rootId, config, tx, logger, { strict: true })` takes the same switch. The warning code is `subgraph-internal-reference`, logged once per OGM instance (or logger, for the standalone function) and reference relationship. To detect it, default mode runs one extra read-only query per reference relationship, once per OGM instance (or logger), and only when the logger has a `warn` method.

#### 27. `@fulltext` `name` and `indexName` disagree (since 2.17.0)

```graphql
type Book @node @fulltext(indexes: [{ name: "BookSearch", indexName: "BookTitles", fields: ["title"] }]) { title: String }
```

```typescript
new OGM({ typeDefs, driver, logger });
// default: index "BookSearch" (and warns once) · strict: OGMError: @fulltext on Book: index has both name "BookSearch" and indexName "BookTitles"
```

2.x reads `name`; `@neo4j/graphql` 5.x prefers `indexName`. With two different names neither is clearly meant, so strict mode rejects the schema when the OGM is built. The same value in both, or either one alone, is fine in both modes. The warning code is `fulltext-name-conflict`.

#### 28. `@relationship` without `type` or `direction` (since 2.17.0)

```graphql
type Product @node { colour: Colour @relationship(type: "OF_COLOUR") }
```

```typescript
// default: the field is left out of the model — it cannot be selected, filtered or written (and warns once)
// strict:  OGMError: @relationship on Product.colour is missing the required direction argument.
```

Both arguments are required in `@neo4j/graphql`. The warning code is `relationship-missing-argument`.

#### 29. Unknown type names (since 2.17.0)

```graphql
type Product @node { name: Strng  maker: Persn @relationship(type: "MADE_BY", direction: OUT) }
```

```typescript
// default: the fields are kept as declared — `name` as a property of type Strng, `maker` as a relationship to a missing type (and warns once per field)
// strict:  OGMError: Unknown type "Strng" on Product.name: the schema does not define it and it is not a built-in scalar.
```

A field type must be a built-in scalar (`String`, `Int`, `Float`, `Boolean`, `ID`, `BigInt`, the temporal types, `Duration`, `Point`, `CartesianPoint`) or a type, interface, union, enum, input or `scalar` the SDL defines. `@neo4j/graphql` rejects the schema otherwise. The warning code is `unknown-type`.

#### 30. `type Query` / `Mutation` / `Subscription` in the SDL (since 2.17.0)

```graphql
type Movie @node { title: String }
type Query { movies: [Movie!]! }
```

```typescript
ogm.model('Query');
// default: a node model for (:Query) nodes, plus Query types in the generated file (and warns once)
// strict:  OGMError (no such model) — root operation types are skipped, as in @neo4j/graphql 5.x
```

`@neo4j/graphql` 5.x treats these three names as GraphQL root operation types, never as nodes. Strict mode skips them in the OGM, `db push` and the type generator (`strict` in `grafeo.config.*` or `generateTypes({ strict: true })`). The warning code is `root-operation-type`.

**`db push` and `grafeo generate`** read `strict` from `grafeo.config.*` (`db push` also takes `--strict`), and items 27–30 apply there too: default mode prints a `warning:` line per shape, strict fails before connecting (27–29) or skips the type (30).

#### 31. A `null` / `undefined` item in a disconnect array (since 2.18.0)

```typescript
const keep = undefined; // e.g. an unset optional variable
// @ts-expect-error — the generated types reject an `undefined` item
await authors.update({ where: { id }, disconnect: { posts: [{ where: { node: { title: 'p1' } } }, keep] } });
// default: every post of the author is unlinked, not only p1 (and warns)
// strict:  OGMError — nothing is unlinked
```

A `null` or `undefined` item inside a disconnect array compiles to the blanket form, which unlinks every related node. Strict mode rejects it, as a `null` connect item has been rejected since 2.5.1. To unlink every related node on purpose, pass `{ posts: [{}] }` or `{ posts: null }`: both stay the blanket disconnect in both modes. This applies to top-level disconnects, per union / interface member, and to a `disconnect` inside another disconnect item. A `null` / `undefined` item in a **nested** write array (`update: { posts: [{ disconnect: [...] }] }`, a nested update item, a nested create item) threw a raw `TypeError` before v2.18.0 and throws an `OGMError` in both modes now. The warning code is `disconnect-null-item`, logged once per OGM instance and relationship field. Other non-object items are [item 41](#41-a-disconnect-item-that-is-not-an-object-since-2210).

#### 32. An unknown relationship in a connect / disconnect map (since 2.19.0)

```typescript
// @ts-expect-error — `post` is not a relationship of User (`posts` is)
await users.update({ where: { id }, connect: { post: [{ where: { node: { id: 'p1' } } }] } });
// default: links nothing, reports success (and warns)
// strict:  OGMError: Unknown relationship "post" in the connect input of User: it is not a relationship field of the type. …
```

The keys of a `connect` / `disconnect` map name relationship fields of the type. Before v2.19.0 a key that is not one (a typo, a scalar field) was skipped, so the write ran without it and reported success, while a cascade `delete` threw for the same mistake. This applies to the root `connect` / `disconnect` of `update()` and to the nested `connect` / `disconnect` of a connect or disconnect item at any depth (in `update()`, in a nested update item, in `create()`). Keys set to `undefined` are ignored. The warning codes are `connect-unknown-relationship` and `disconnect-unknown-relationship`, logged once per OGM instance, type and key.

#### 33. `@cypher` fields in write inputs (since 2.19.0)

```graphql
type User @node {
  id: ID! @id
  n: Int
  double: Int @cypher(statement: "RETURN this.n * 2 AS d", columnName: "d")
}
```

```typescript
// @ts-expect-error — the generated UserUpdateInput leaves @cypher fields out
await users.update({ where: { id }, update: { double: 98 } });
// default: SET n.double = 98 — a stored property no read returns (and warns)
// strict:  OGMError: Field "double" in the update input of User is a @cypher field: it is computed when read and cannot be written. …
```

A `@cypher` field is computed when it is read, and the generated create and update inputs leave it out. Before v2.19.0 every write path accepted it anyway and stored it as a property of the same name, which reads never return (they run the statement). This applies to `create()`, `update()`, `updateMany()`, `createMany()`, both branches of `upsert()`, and nested creates and updates at any depth. A key set to `undefined` is ignored. The warning code is `cypher-field-write`, logged once per OGM instance, type and field.

#### 34. Unknown parameters of `Model` / `InterfaceModel` methods (since 2.19.0)

```typescript
await users.update({ where: { id }, delete: { posts: [{ where: { node: { id: 'p1' } } }] } });
// default: deletes nothing — "delete" is ignored (and warns)
// strict:  OGMError: Unknown parameter "delete" of User.update(). Allowed: "where", "update", … update() has no root "delete": …
```

Each method reads a fixed set of top-level parameters (the ones in its signature), and before v2.19.0 any other key was ignored. An upstream-style root `delete` or `create` on `update()` did nothing (put them in a relationship field of `update`: `update: { posts: [{ delete: … }] }`; since 2.22.0 strict mode applies them, see [item 43](#43-connectorcreate-and-root-create--connectorcreate--delete-in-update-since-2220)), and `deleteMany({ where, delete })` did not cascade (use `delete()`). (`labels` on `delete()` / `deleteMany()` has its own item, [39](#39-labels-on-delete--deletemany-since-2210).) This applies to every `Model` method (`find`, `findFirst`, `findUnique`, `findFirstOrThrow`, `findUniqueOrThrow`, `count`, `aggregate`, `create`, `createMany`, `update`, `updateMany`, `upsert`, `delete`, `deleteMany`, `setLabels`, `searchByVector`, `searchByPhrase`, `explainPolicies`) and every `InterfaceModel` method. `findFirst` / `findUnique` and the `*OrThrow` variants accept every `find` parameter, as they pass them on to `find`. Keys set to `undefined` are ignored. The generated parameter types never offered these keys, so this affects untyped callers and objects built outside the call. The warning code is `unknown-param`, logged once per OGM instance, type and key set.

#### 35. A node-typed `@cypher` field with a sub-selection (since 2.20.0)

```graphql
type User @node {
  id: ID! @unique
  topPost: Post @cypher(statement: "MATCH (this)-[:WROTE]->(p:Post) RETURN p ORDER BY p.rank DESC LIMIT 1", columnName: "p")
}
```

```typescript
await users.find({ selectionSet: '{ id topPost { id title } }' });
// default: [{ id: 'u1' }]                                  — topPost is left out (and warns)
// strict:  [{ id: 'u1', topPost: { id: 'p2', title: … } }]
```

A `@cypher` field whose type is a node, interface or union type was compiled like a relationship, matched none, and was left out of the result whenever it had a sub-selection. Strict mode projects the sub-selection over what the statement returns: one node (`null` when the statement returns no row), or every row for a list field (`[Post]`, as [item 24](#24-list-cypher-fields-since-2140) collects them), with nested relationships, `__typename` and inline fragments on an abstract type. The target type's `read` policy applies, as it does on a relationship. Arguments on the field (`topPost(where: …)`) and a sub-selection reached through a fragment on an interface or union member throw `OGMError`. Selected bare (`{ topPost }`) the field still returns the whole node, in both modes. The warning code is `selection-cypher-node-field`, logged once per OGM instance, type and field.

#### 36. Named fragment spreads in a `selectionSet` (since 2.20.0)

```typescript
await users.find({
  selectionSet: `{ name ...UserPosts } fragment UserPosts on User { posts { title } }`,
});
// default: [{ name: 'Alice' }]                          — the spread is ignored (and warns)
// strict:  [{ name: 'Alice', posts: [{ title: … }] }]   — expanded from its definition
```

2.x reads only inline fragments (`... on Post { … }`): a named spread was skipped, so the fields it selects were missing from the result, and a document that starts with `query` (a `gql` tag holding `query { ...F } fragment F …`) came back as `{ id }` only. Strict mode reads a selectionSet that contains spreads as one document: one selection (`{ … }` or `query { … }`) plus its `fragment F on Type { … }` definitions. Each spread is expanded like the inline fragment `... on Type { … }`, with `@include` / `@skip` and nesting. A spread whose fragment is not defined in the same document, a fragment that spreads itself, a fragment defined twice and a spread directly inside a connection (its own keys, `edges` or `pageInfo`; spreads inside `node { … }` work) throw `OGMError`. The warning code is `selection-fragment-spread`, logged once per OGM instance and fragment name.

#### 37. A selection deeper than `maxDepth` (since 2.20.0)

```typescript
await users.find({ selectionSet: '{ friends { friends { friends { friends { friends { friends { name } } } } } } }' });
// default: the sixth `friends` level is left out of the result (and warns)
// strict:  OGMError: Selection "friends" is nested deeper than the maximum selection depth (5). …
```

A `Model` read projects at most 5 levels of relationships, connections and `<rel>Aggregate` below the root (an `InterfaceModel` read 12), and 2.x silently cut a deeper selection off at that level. Strict mode throws instead, so a truncated result is never mistaken for missing data. Raise the limit per model with `model.maxDepth = 8`. The warning code is `selection-max-depth`, logged once per OGM instance, limit and field.

#### 38. A union member's `@cypher` field (since 2.20.0)

```graphql
union Item = Post | Doc
type Post @node { id: ID! title: String label: String @cypher(statement: "RETURN 'post:' + this.title AS v", columnName: "v") }
type Doc  @node { id: ID! body: String  label: String @cypher(statement: "RETURN 'doc:' + this.body AS v",  columnName: "v") }
```

```typescript
await users.find({ selectionSet: '{ items { ... on Post { label } ... on Doc { label } } }' });
// default: Doc items get null — every member runs Post's statement (and warns)
// strict:  Doc items get 'doc:…'  — CASE WHEN n0:Post THEN <Post's statement> WHEN n0:Doc THEN <Doc's> END
```

A union has no fields of its own, so 2.x projected a `@cypher` field selected on a union (through member fragments or bare, in a relationship or a connection `node`) with the first member's statement for every member. Strict mode runs each member's own statement (a member that declares the field as a stored property reads it). The warning is logged only when the selected members' statements actually differ; unions whose members share one statement compile as before in both modes. The warning code is `union-member-cypher-field`, logged once per OGM instance, union and field.

#### 39. `labels` on `delete()` / `deleteMany()` (since 2.21.0)

```typescript
// @ts-expect-error — `labels` is not in the delete() signature in 2.x (see below)
await users.delete({ where: { id_IN: ids }, labels: ['Archived'] });
// default: MATCH (n:User) — every node in ids is deleted, archived or not (and warns)
// strict:  MATCH (n:User:Archived) — only the archived ones, as find() / update() match them
```

`find()`, `count()`, `update()` and `updateMany()` add runtime `labels` to their `MATCH`; `delete()` and `deleteMany()` never did, so a label-scoped delete removed nodes without those labels (since 2.19.0 with an `unknown-param` warning, an `OGMError` under strict). Strict mode applies them to the root `MATCH`; a cascade `delete` then only reaches the related nodes of the matched roots. The labels are not in the method signatures in 2.x, so this affects untyped callers and objects built outside the call. The warning code is `delete-labels-ignored`, logged once per OGM instance, type and method.

#### 40. An incomplete `@fulltext` index (since 2.21.0)

```graphql
type Book @node @fulltext(indexes: [{ name: "BookSearch" }]) { title: String }
```

```typescript
new OGM({ typeDefs, driver, logger });
// default: the index is left out of the schema (and warns once)
// strict:  OGMError: @fulltext on Book: index "BookSearch" has no fields. Each index needs a name (or indexName) and a non-empty list of field names, …
```

An index needs a `name` (or `indexName`) and at least one field name. 2.x silently dropped an index without one, an `indexes` entry that is not an object, and a `@fulltext` without an `indexes` list: `db push` / `assertIndexesAndConstraints` never created it, and a `fulltext` search naming it threw `Unknown fulltext index`. Strict mode rejects the schema when the OGM is built, and `db push` / `grafeo generate` with `strict` in `grafeo.config.*` fail the same way (default mode prints a `warning:` line). `@fulltext(indexes: [])` declares nothing and is fine in both modes. The warning code is `fulltext-incomplete-index`, logged once per OGM instance, type and index.

#### 41. A disconnect item that is not an object (since 2.21.0)

```typescript
// @ts-expect-error — an id instead of { where: { node: { id: 'p1' } } }
await authors.update({ where: { id }, disconnect: { posts: ['p1'] } });
// default: every post of the author is unlinked, not only p1 (and warns)
// strict:  OGMError: A disconnect item on "posts" is a string. … — nothing is unlinked
```

A string, number, boolean or array where a disconnect item (or a relationship's disconnect value) belongs carries no `where`, so it compiled to the blanket form, which unlinks every related node the caller can read. Strict mode rejects it, as a non-object connect item has been rejected since 2.5.1. This extends [item 31](#31-a-null--undefined-item-in-a-disconnect-array-since-2180) (`null` / `undefined` items) to the other non-objects, at every depth: top-level disconnects, per union / interface member, a `disconnect` inside another disconnect item, and nested `update: { posts: [{ disconnect: [...] }] }`. `{ posts: [{}] }` and `{ posts: null }` stay the blanket disconnect in both modes. The warning code is `disconnect-non-object-item`, logged once per OGM instance and relationship field.

Since v2.23.0 this also covers a falsy `disconnect` in a nested update item (`update: { posts: [{ disconnect: false }] }`, or `0` / `''`). 2.x skips it, so nothing is unlinked, and warns (same code, its own message); strict mode throws the same `OGMError` as for `true`, before anything runs. `disconnect: null` / `undefined` in an item is still no disconnect, without a warning.

#### 42. A JS `Date` in a where filter on a `Date`, `LocalDateTime` or `Time` field (since 2.21.0)

```typescript
// @ts-expect-error — the generated type of a Date field is an ISO string
await events.find({ where: { day: new Date('2024-01-15T10:30:00Z') } });
// default: [] — the Date is sent as an empty map and never matches (and warns)
// strict:  OGMError: A JS Date cannot be compared with Date field "Event.day" in a where filter: …
```

The driver sends a JS `Date` as an empty map. On a `Date`, `LocalDateTime`, `Time`, `LocalTime` or `Duration` field (scalar or list) equality, `_GT` / `_GTE` / `_LT` / `_LTE` and `_IN` therefore never match, and `_NOT` / `_NOT_IN` match every row whose field is set, whatever the date. A JS `Date` is an instant: it has no timezone-free `Date` / `LocalDateTime` / `Time` reading, which is why writes reject it for these types since 2.18.0. Strict mode applies the same rule to filters (root `where`, relationship and connection filters, connect `where`) and throws `OGMError`. Pass an ISO-8601 string (`'2024-01-15'`, `'2024-01-15T10:30:00'`, `'10:30:00Z'`) or a `neo4j-driver` temporal value instead. `DateTime` fields are not affected: a JS `Date` is compared as its UTC instant in both modes, so a `Date` written to a `DateTime` field matches the same `Date` in a filter. The warning code is `where-js-date-temporal`, logged once per OGM instance, type and field.

#### 43. `connectOrCreate`, and root `create` / `connectOrCreate` / `delete` in `update()` (since 2.22.0)

```typescript
await users.update({
  where: { id: 'u1' },
  update: {
    posts: [{
      connectOrCreate: [{
        where: { node: { slug: 'intro' } },                      // a @unique / @id field
        onCreate: { node: { title: 'Intro' }, edge: { role: 'author' } },
      }],
    }],
  },
  create: { toys: [{ node: { name: 'new' } }] },                 // = update: { toys: [{ create: [...] }] }
  connectOrCreate: { toys: [{ where: { node: { name: 'ball' } }, onCreate: { node: {} } }] },
  delete: { posts: [{ where: { node: { slug: 'old' } } }] },     // = update: { posts: [{ delete: [...] }] }
});
// default: only the post update body runs — connectOrCreate and the root ops are ignored (and warn)
// strict:  all of it, in @neo4j/graphql 5.x order
```

`@neo4j/graphql` 5.x accepts `connectOrCreate` in a nested update item, and a root `create`, `connectOrCreate` and `delete` on `update` (next to `connect` / `disconnect`). Before v2.22.0 grafeo-ogm ignored all four with a warning (items 22 and 34), and strict mode threw. Strict mode now applies them; default mode still ignores them, as a caller may pass keys it relies on being ignored (an `upsert`'s `create`, say).

- **`connectOrCreate`** `MERGE`s the target on `where.node` (`@unique` / `@id` fields only, never `null`) and sets `onCreate.node` (plus `@id` and `@default` values) only when it creates the node. It then `MERGE`s the relationship, with `onCreate.edge` (and edge `@default`s) set only when the relationship is new, so an existing node or edge is never rewritten. A value in `onCreate.node` that repeats a key must equal it. Interface targets must be keyed by member type; union targets are keyed by member as usual.
- **Root ops** run as the same op nested in an update item of each relationship they name (`create: { posts: [items] }` is `update: { posts: [{ create: [items] }] }`), keyed by member for a union or interface. `updateMany` takes `connectOrCreate` inside `data`.
- **Order**: at the root, `delete`, `disconnect`, `update`, `connect`, `connectOrCreate`, `create`; in an item, `connectOrCreate` runs after `connect` and before `create`. As in `@neo4j/graphql`.
- **[Node-Level Security](#node-level-security)**: an existing node is linked only when the target's `read` policy admits it (like a connect); the node a `connectOrCreate` may create is checked before anything runs against the target's `create` policies, with `{ ...onCreate.node, ...where.node }` as the `WITH CHECK` input (like a nested create), whether or not it turns out to exist. A root `create` / `delete` applies the target's `create` / `delete` policy, like the nested op.

The generated types offer `connectOrCreate` on every update field input whose target has a `@unique` / `@id` field (`<Type>UniqueWhere`, `<Type>ConnectOrCreateWhere`, `<Type>OnCreateInput`, `<Type><Field>ConnectOrCreateFieldInput`, named as upstream) and `create` / `connectOrCreate` / `delete` on `update()`. The warning codes are `unknown-param` (root ops) and `nested-write-unknown-key` (`connectOrCreate` in an item), as before.

Since v2.23.0 the same applies to `connectOrCreate` in a create field input, as `@neo4j/graphql` 5.x accepts it: in `create()` and in the relationship fields of every nested create (inside `create()` or inside an update item):

```typescript
await posts.create({
  input: [{
    title: 'Hello',
    author: { connectOrCreate: { where: { node: { email: 'a@x.io' } }, onCreate: { node: { name: 'Ann' } } } },
    tags: { create: [{ node: { name: 'new' } }], connectOrCreate: [{ where: { node: { name: 'go' } }, onCreate: { node: {} } }] },
  }],
});
// default: the post and its created tag are written; connectOrCreate is ignored (and warns)
// strict:  also MERGEs the author and the "go" tag on their key and links them
```

It runs after the field input's `create` and `connect`, with the same `MERGE`, `onCreate`, read guard and `create` policies as in an update item (above). `createMany()` and `upsert()` take no relationship fields, so they are unaffected. The generated `<Type><Field>FieldInput` offers `connectOrCreate` when the target has a `@unique` / `@id` field; the warning code is `nested-write-unknown-key`, as before.

#### 44. A nested delete that is `true`, `false`, `0` or `''` (since 2.25.0)

```typescript
// @ts-expect-error — the generated types take a list of delete items
await authors.update({ where: { id }, update: { posts: [{ where: { node: { id: 'p1' } }, delete: true }] } });
// default: EVERY post of the author is deleted, not only p1 (and warns)
// strict:  OGMError: A nested delete on "posts" is true. … — nothing is deleted
```

`delete: true` is an undocumented shorthand from before 2.3.0 for "delete every related node" (the target's `delete` policy still applies). A nested update item's `where` scopes its `update`, never its `delete`, so `true` next to a `where` deletes every related node. Strict mode rejects it in nested update items, per union / interface member, in the root `delete` of `update()` (strict mode applies those, [item 43](#43-connectorcreate-and-root-create--connectorcreate--delete-in-update-since-2220)) and in a `Model.delete()` cascade (`delete: { posts: true }`). A falsy `delete` (`false`, `0`, `''`) in a nested update item is skipped (nothing is deleted) and warns; strict mode throws the same `OGMError`. Pass `[{}]` (or `{}`) to delete every related node on purpose: it stays that in both modes, and `delete: null` / `undefined` is still no delete. Other non-object values (`5`, `[true]`, `'x'` in a cascade) have thrown since 2.3.0. The warning code is `delete-non-object`, logged once per OGM instance, relationship field and shape.

#### 45. A nested create that is not an object (since 2.25.0)

```typescript
// @ts-expect-error — the generated types take a list of create items
await authors.update({ where: { id }, update: { posts: [{ create: true }] } });
// default: creates a Post with no fields set — only its @id and @default values (and warns)
// strict:  OGMError: A nested create on "posts" is a boolean. … — nothing is written
```

A nested create item that is `true`, a number, `''`, `[]` or `{ node: true }` carries no node input, so it created a target node with only its `@id` and `@default` values (a node a required field may then be missing from), and a falsy `create` (`false`, `0`, `''`) was skipped. Strict mode rejects both, in nested update items, in the relationship fields of `create()` and of every nested create, and in the root `create` of `update()`. A string or non-empty array item (`create: 'x'`, `[['t']]`) crashed with `Invalid identifier "0" in create property` and throws a clear `OGMError` in both modes since 2.25.0. The target's `create` policies apply to these items as to `{}` (a security fix in v2.25.0: before, they skipped them). The warning code is `create-non-object`, logged once per OGM instance, relationship field and shape.

#### 46. Other nested write values that are not objects (since 2.25.0)

```typescript
// @ts-expect-error — the generated types take { node: { … } }
await authors.update({ where: { id }, update: { posts: [{ where: { node: { id: 'p1' } }, update: true }] } });
// default: p1 is not updated, the call reports success (and warns)
// strict:  OGMError: A nested update on "posts" is a boolean (true). It must be an object such as { node: { … } }.
```

These values carry nothing to write, and 2.x skipped them without a word:

- a nested update item's `update` (or its `update.node`) that is `true`, a number, `[]`, `false`, `0` or `''`;
- a falsy `connect` (`false`, `0`, `''`) in a nested update item or a create field input (other non-object connect items have thrown since 2.5.1);
- a relationship field of an `update` input, or an item of its array, that is not an object (`posts: true`, `posts: ['p1']`), and a relationship field of a `create()` input (or of a nested create) that is not an object (`posts: true`, `posts: [{ create: … }]`; `posts: []` is fine).

Default mode still skips them and warns; strict mode throws, before anything runs. A string or non-empty array `update` (`update: 'x'`, `update: [{ title: 't' }]`) crashed with `Invalid identifier "0" in nested update property` and throws a clear `OGMError` in both modes since 2.25.0. Together with items [41](#41-a-disconnect-item-that-is-not-an-object-since-2210) (`disconnect`), [44](#44-a-nested-delete-that-is-true-false-0-or--since-2250) (`delete`), [45](#45-a-nested-create-that-is-not-an-object-since-2250) (`create`) and `connectOrCreate` (its items must be objects since 2.22.0), strict mode now rejects a non-object in every nested operation. The warning code is `nested-op-non-object`, logged once per OGM instance, shape and relationship field.

**Root ops (since 2.26.0).** The same holds one level up, for a root write op that is not an object: the `update`, `connect` and `disconnect` of `update()`, the `data` of `updateMany()`, the `create` and `update` of `upsert()`, and the cascade `delete` of `delete()`:

```typescript
// @ts-expect-error — the generated types take an object keyed by relationship field
await users.update({ where: { id }, update: { name: 'n' }, connect: false });
// default: name is set, the connect is skipped (and warns)
// strict:  OGMError: The root "connect" of User.update() is a boolean (false). It must be an object keyed by relationship field, such as { posts: … }.
```

A value with no keys (`false`, `0`, `''`, `true`, `5`, `[]`) was skipped without a word, so a caller passing `connect: someCondition && { … }` lost the write silently. Default mode keeps skipping it and warns; strict mode throws, before anything runs. A string or non-empty array (`connect: 'p1'`, `update: [{ name: 'n' }]`) keeps its 2.x handling in default mode (an `Unknown relationship "0"` warning or error) and throws the same `OGMError` in strict mode. `null` / `undefined` are no op in both modes. The root `create`, `connectOrCreate` and `delete` of `update()` (strict only, [item 43](#43-connectorcreate-and-root-create--connectorcreate--delete-in-update-since-2220)) have rejected these values since 2.22.0. The warning code is `root-op-non-object`, logged once per OGM instance, method and op.

#### 47. A connection sort on a node-typed or aggregating `@cypher` field (since 2.25.0)

```typescript
await users.find({ selectionSet: '{ friendsConnection(sort: [{ node: { topPost: DESC } }]) { edges { node { name } } } }' });
// default: the edges come back unsorted — the sort is ignored (and warns)
// strict:  OGMError: Cannot sort connection "friendsConnection" by the @cypher field "User.topPost": it returns a node …
```

A connection `sort` (selectionSet) or `orderBy` (typed `select`) on a `@cypher` field read a stored property of that name, which the field never has, so the sort was ignored. Since v2.25.0 a scalar `@cypher` field sorts by its statement's value in both modes, as a nested relationship sort does. Two kinds of field still cannot be sorted by: a node-typed field (a node has no sort order) and a statement that aggregates (it cannot be computed per edge; sort at the top level instead). Default mode keeps ignoring them and warns; strict mode throws. The warning code is `connection-sort-cypher-field`, logged once per OGM instance, field and connection.

The same applies to a nested relationship sort (`friends(options: { sort: [{ topPost: DESC }] })`, typed `orderBy`) by a node-typed `@cypher` field. Before v2.25.0 it failed in `apoc.coll.sortMulti` (`ClassCastException`) as soon as one value was a node; since 2.25.0 default mode sorts that key as `null` (no order, as when every value was `null`) and warns, and strict mode throws. The warning code is `relationship-sort-cypher-node-field`, logged once per OGM instance and field.

**Root sort (since 2.26.0).** A root `options.sort` by a node-typed `@cypher` field (`users.find({ options: { sort: [{ topPost: 'DESC' }] } })`, on a `Model` or an `InterfaceModel`; a node, a list of nodes, an interface or a union) orders the rows by Neo4j's internal order of those nodes, which has no meaning. Default mode keeps that sort (the Cypher is unchanged; under a `read` policy the value is still read through the target's policy, v2.22.1) and warns; strict mode throws `OGMError: Cannot sort by the @cypher field "User.topPost": it returns a node …`. Sort by a scalar field instead, e.g. a scalar `@cypher` field that returns the node's property. The warning code is `root-sort-cypher-node-field`, logged once per OGM instance and field.

#### 49. Selected `@cypher` fields on a sorted, paged `find` (since 2.24.0)

```typescript
await users.find({
  options: { sort: [{ name: SortDirection.Asc }], limit: 20 },
  selectionSet: '{ id postCount }', // postCount is a @cypher field
});
// default: postCount is computed for every matched user, then sorted and paged
// strict:  sorted and paged first, postCount computed for the 20 returned users
```

A performance change, not a fix: both modes return the same rows with the same values. When a `find` (on a model or an `InterfaceModel`) both sorts and pages (`offset` or `limit`), strict mode projects the selected `@cypher` fields after `ORDER BY` / `SKIP` / `LIMIT`; a `@cypher` field you sort on is still computed for every row, before the sort. On 10k nodes (Neo4j 5.26) a sort on one `@cypher` field with another selected and `limit: 10` drops from 146k to 80k db hits (22 to 12 ms), and a sort on a stored field keeps a bounded top-k instead of fully sorting every row (1.9 MB to 2 KB of sort memory). Unsorted or unpaged queries compile the same in both modes.

**Tie order.** Rows that are equal on every sort key may come back in a different order, or a different one of them may land on a page boundary: Neo4j plans a bounded `Top` instead of a full `Sort`, and neither keeps ties in a defined order. Cypher never guaranteed their order, but if you page on a key that is not unique, add a unique field (`id`) as the last sort key, in either mode. Default mode emits exactly the previous Cypher and does not warn, as its result is correct.

#### 50. A bare `ogm.model()` on an OGM configured with `policies` (since 2.24.0)

```typescript
const ogm = new OGM({ typeDefs, driver, policies });
await ogm.model('Book').find();                        // no policy applies
await ogm.withContext(ctx).model('Book').find();       // policies apply
await ogm.unsafe.bypassPolicies().model('Book').find(); // explicit system access
// default: the bare lookup works as before and warns once per OGM and type
// strict:  OGMError from ogm.model() / ogm.interfaceModel(), naming both alternatives
```

`ogm.model()` and `ogm.interfaceModel()` carry no request context, so they apply no [Node-Level Security](#node-level-security) policy at all, even on an OGM that declares them, which is easy to miss when a code path forgets `withContext`. Default mode keeps the behaviour and the Cypher exactly as before and warns (code `model-without-context`); strict mode throws from the lookup itself, not from each query. The `unsafe.bypassPolicies()` clone, models from `withContext`, and OGMs without `policies` (or with only empty policy arrays) never warn or throw.

#### Not behind the switch: `aggregate` on list fields

`avg` / `sum` on an `[Int]` / `[Float]` field made the server reject the whole aggregate query. Since 2.6.0, in both modes, those keys come back `null` and the rest of the aggregate works: `{ scores: { min, max, average: null, sum: null } }`.

#### Not behind the switch: `_GT` / `_LT` on a Duration field

Before 2.15.0 they compiled to a plain `n.ttl > $p`, which Neo4j evaluates to `null` for two durations, so they never matched a row. Since 2.15.0, in both modes, they compare at the current instant (see [Duration fields](#where-operators)).

---

## Advanced Features

### Fulltext Search

Requires a `@fulltext` directive on the node type and the index to exist in Neo4j. Use `assertIndexesAndConstraints` to create indexes automatically:

```typescript
await ogm.assertIndexesAndConstraints({ options: { create: true } });

const Book = ogm.model('Book');

// Basic search
const results = await Book.find({
  fulltext: {
    BookSearch: { phrase: 'graph databases' },
  },
  select: { id: true, title: true },
});

// With score threshold
const highRelevance = await Book.find({
  fulltext: {
    BookSearch: { phrase: 'graph', score: 1.0 },
  },
});

// Combined with where filters
const affordable = await Book.find({
  fulltext: {
    BookSearch: { phrase: 'art' },
  },
  where: { price_LT: 10 },
});

// Logical composition
const either = await Book.find({
  fulltext: {
    OR: [
      { BookSearch: { phrase: 'graph' } },
      { BookSearch: { phrase: 'database' } },
    ],
  },
});
```

**Typed index names (v1.3.0+).** The generated `<Node>FulltextInput` type now carries the list of valid index names as literal-keyed optional fields. Typos surface as TypeScript errors and IDEs autocomplete the available indexes.

```typescript
// v1.3.0+ — `BokSearch` is a compile-time error (before v1.3.0 any string key
// compiled, and the typo only failed at runtime)
// @ts-expect-error — no index named BokSearch on Book
await Book.find({ fulltext: { BokSearch: { phrase: 'graph' } } });

// `BookSearch` autocompletes
await Book.find({ fulltext: { BookSearch: { phrase: 'graph' } } });
```

The runtime compiler is unchanged; this is a purely ergonomic type-level improvement. The global `FulltextInput`, `FulltextLeaf`, and `FulltextIndexEntry` exports remain for writing generic helpers across models.

**One index per leaf (v2.0.0+).** A fulltext leaf references exactly one index. To search several, compose them with `AND` / `OR` — which is what those operators are for:

```typescript
// ✅ correct — both indexes are searched
await Book.find({
  fulltext: {
    AND: [
      { BookSearch: { phrase: 'graph' } },
      { BlurbSearch: { phrase: 'neo4j' } },
    ],
  },
});

// ❌ rejected — compile error, and throws at runtime
await Book.find({
  // @ts-expect-error — two indexes in one leaf
  fulltext: {
    BookSearch: { phrase: 'graph' },
    BlurbSearch: { phrase: 'neo4j' },
  },
});
```

Before v2.0.0 the second form compiled to a search of `BookSearch` **only**; `BlurbSearch` and its phrase were dropped with no error, so the query returned a strictly *wider* result set than intended. `AND` compiles to correlated subqueries, `OR` to a `UNION` with `max(score)` deduplication.

**One operator per object (v2.0.0+).** The same rule applies to `AND` / `OR` / `NOT` — they nest, they don't stack:

```typescript
// ✅ correct — nest to combine
await Book.find({
  fulltext: {
    AND: [
      { OR: [{ BookSearch: { phrase: 'graph' } }, { BookSearch: { phrase: 'db' } }] },
      { NOT: { BlurbSearch: { phrase: 'draft' } } },
    ],
  },
});

// ❌ rejected — two operators in one object
await Book.find({
  // @ts-expect-error — OR and AND in one object
  fulltext: {
    OR: [{ BookSearch: { phrase: 'graph' } }],
    AND: [{ BlurbSearch: { phrase: 'neo4j' } }],
  },
});
```

The compiler reads `OR`, then `AND`, then `NOT`, and stops at the first one it finds. Before v2.0.0 the rest were dropped silently — and because `AND` is checked before `NOT`, writing `{ NOT: …, AND: … }` compiled the `AND` alone and **discarded the exclusion entirely**. Mixing an operator with a bare index key (`{ OR: [...], BookSearch: {...} }`) is rejected at runtime; TypeScript can't express that one.

### Subgraph Operations

Clone or delete entire subgraphs using APOC procedures. Requires the APOC plugin installed in Neo4j.

The traversal starts at the root and follows `ownedRelationships` into nodes carrying one of `ownedLabels`. A bare type such as `'HAS_CHAPTER'` is followed **outgoing only**; write `'<CHILD_OF'` to follow a relationship incoming, or `'<LINKED>'` to follow it both ways. Before v2.5.0 a bare type was followed both ways, so deleting one book could climb from a chapter it shared with another book up to that book and delete it too; add `<…>` to keep the old behavior for a type.

The root is matched as `(:rootLabel {id: rootId})`, with `rootLabel` defaulting to the first entry of `ownedLabels` (v2.5.0; before, a node of any label with that id was a root). Set `rootLabel` when the root is not of that label — a delete whose root isn't found deletes nothing and returns `deletedCount: 0`. `cloneSubgraph` maps every owned node by its `id`, so it refuses, before cloning anything, a subgraph in which an owned node has no `id` or shares one with another owned node.

Every relationship between two owned nodes is cloned clone to clone. `referenceRelationships` are for links to nodes outside the subgraph (an author, a language): the clone is linked to the same target. A reference whose target is itself owned is also re-attached to the source's original in 2.x, so the clone gets it twice; pass `strict` to skip it (see [strict item 26](#26-clonesubgraph-reference-relationships-between-owned-nodes-since-2160)).

```typescript
import { cloneSubgraph, deleteSubgraph } from 'grafeo-ogm';

// Clone a subgraph rooted at a node
const cloneResult = await cloneSubgraph(
  'source-node-id',
  {
    ownedLabels: ['Book', 'Chapter', 'Section'],
    ownedRelationships: ['HAS_CHAPTER', 'HAS_SECTION'],
    maxLevel: 5,
    referenceRelationships: [
      { fromLabel: 'Book', relationshipType: 'WRITTEN_BY', direction: 'OUT' },
    ],
  },
  transaction,
);
// cloneResult: {
//   clonedRootId,
//   nodeMapping: Map<originalId, newId>,
//   nodesByLabel: Map<label, newId[]>,   // v1.13.0+ — multi-label nodes appear under each label
// }

// v1.13.0+ — post-process only the nodes of one label, no broad-IN filtering:
const chapterIds = cloneResult.nodesByLabel.get('Chapter') ?? [];

// Delete a subgraph rooted at a Chapter: its sections, not its Book
const deleteResult = await deleteSubgraph(
  'chapter-node-id',
  {
    rootLabel: 'Chapter', // v2.5.0+ — defaults to ownedLabels[0]
    ownedLabels: ['Chapter', 'Section'],
    ownedRelationships: ['HAS_SECTION'], // outgoing; '<TYPE' incoming, '<TYPE>' both
    maxLevel: 5,
    referenceRelationships: [],
  },
  transaction,
);
```

### Computed Fields with @cypher

The `@cypher` directive declares a field whose value is produced by a custom Cypher statement at query time. Scalar `@cypher` fields are resolved in three scopes — `select` / `selectionSet`, `where`, and `options.sort` — so you can project, filter, and order by them just like stored properties.

#### Declaration

```graphql
type Book @node {
  id: ID! @id
  title: String!
  published: DateTime

  # Computed: lowercased title for case-insensitive sort/filter
  insensitiveTitle: String @cypher(
    statement: "RETURN toLower(this.title) AS result"
    columnName: "result"
  )

  # Computed: count of related reviews
  reviewCount: Int @cypher(
    statement: "MATCH (this)-[:HAS_REVIEW]->(r) RETURN count(r) AS count"
    columnName: "count"
  )

  # Computed: average review rating (aggregating relationship-property data)
  averageRating: Float @cypher(
    statement: "MATCH (this)-[:HAS_REVIEW]->(r) RETURN avg(r.rating) AS avg"
    columnName: "avg"
  )
}
```

`statement` is the Cypher body — `this` is bound to the matched node. `columnName` is the alias the OGM reads from the `RETURN` clause; if omitted it defaults to the field name.

**Row semantics (v2.4.0+).** A `@cypher` field always resolves to **one value per node**, in every scope (select, where, sort, nested selections):

- If the statement returns **no rows**, the field is `null` and the node is still returned. A filter like `where: { status: null }` matches it, and it sorts as `null`.
- If the statement returns **several rows**, the field takes the **first** row's `columnName` value, and the node is returned once. Add an `ORDER BY` to the statement when it matters which row is first.
- **List fields** (`tags: [String] @cypher(…)`) follow the same rule by default, so a statement that returns one row per element yields only the first element. This is deprecated: with `strict: true` (the default in 3.0) a list field collects every row into the list, as `@neo4j/graphql` does. See [Strict mode, item 24](#24-list-cypher-fields-since-2140).

Before v2.4.0, top-level fields dropped nodes whose statement returned no rows and duplicated nodes whose statement returned several. See the [2.4.0 changelog](CHANGELOG.md).

> **Security — `@cypher` SDL is trusted code, not data.** The `statement` argument is interpolated **verbatim** into the compiled Cypher (no parameterisation, no escaping). Treat `@cypher` directives the same way you treat `eval()` in your application code: the string MUST be a constant authored at development time, never built from runtime input. If your `typeDefs` are ever assembled from user input, environment variables, database records, or remote configuration, you have a Cypher-injection vector equivalent to RCE on the database (`MATCH (n) DETACH DELETE n RETURN '' AS x` in a `statement` will wipe the graph). The grafeo-ogm runtime cannot distinguish between developer-authored and user-derived SDL — that boundary is the application's responsibility.

#### Using @cypher in SELECT

```typescript
const books = await Book.find({
  select: {
    id: true,
    title: true,
    insensitiveTitle: true,
    reviewCount: true,
    averageRating: true,
  },
});

// Or via the legacy selectionSet API:
const viaSelectionSet = await Book.find({
  selectionSet: '{ id title insensitiveTitle reviewCount averageRating }',
});
```

#### Using @cypher in WHERE

```typescript
// Case-insensitive prefix match
await Book.find({
  where: { insensitiveTitle_STARTS_WITH: 'the' },
});

// Combined with stored fields under AND/OR
await Book.find({
  where: {
    AND: [
      { insensitiveTitle_CONTAINS: 'graph' },
      { reviewCount_GT: 5 },
    ],
  },
});

// Nested inside a relationship quantifier
// Find authors who have at least one book with more than 5 reviews
await Author.find({
  where: { books_SOME: { reviewCount_GT: 5 } },
});
```

All standard operator suffixes are supported (`_EQ`, `_NOT`, `_IN`, `_NOT_IN`, `_LT`, `_LTE`, `_GT`, `_GTE`, `_CONTAINS`, `_NOT_CONTAINS`, `_STARTS_WITH`, `_ENDS_WITH`, `_MATCHES`).

A `@cypher` field whose type is a node, interface or union type is filtered with its target's where input (since 2.25.0, as in `@neo4j/graphql` 5.x): a singular field takes the where object itself, a list field takes `_SOME`, `_NONE`, `_ALL` and `_SINGLE`, with the same meaning as on a relationship.

```typescript
await User.find({ where: { topPost: { title_CONTAINS: 'graph' } } });   // topPost: Post @cypher(…)
await User.find({ where: { posts_ALL: { rank_GT: 2 } } });               // posts: [Post!]! @cypher(…)
```

Before v2.25.0 the object was compared with the node itself and never matched. The filter sees the value as a selection returns it: with [Node-Level Security](#node-level-security), a node the target's `read` policy hides counts as `null` (and is left out of a list), so a filter cannot tell whether it exists, and relationship filters inside the target where apply their own targets' policies. A target where that needs `@cypher` projections (it filters on the target's own `@cypher` fields, or the target's read policy does) throws `OGMError`. `topPost: null` / `topPost_NOT: null` still test whether the field has a value. The generated `<Type>Where` offers these keys.

#### Using @cypher in ORDER BY

```typescript
await Book.find({
  where: { insensitiveTitle_STARTS_WITH: 'g' },
  options: { sort: [{ insensitiveTitle: SortDirection.Asc }] },
  select: { id: true, title: true, reviewCount: true },
});
```

#### Limitations

`@cypher` fields work at the top level and through relationships — nested selections (`select: { author: { select: { upper: true } } }`) and connection filters (`authorsConnection_SOME: { node: { upper: 'ANN' } }`) included. Two positions throw `OGMError` at compile time with a clear hint, rather than silently misbehaving:

- **An aggregating statement selected through a relationship** — e.g. `postCount: … RETURN count(p) AS postCount` in `{ author { postCount } }`. Nested fields are projected inline (`head(COLLECT { … })`), and Neo4j 5 rejects aggregation there. Select it at the top level (`Author.find({ select: { postCount: true } })`), where it is computed in a `CALL` subquery and works.
- **`_SINGLE` / `Connection_SINGLE` on a `@cypher` field.** Workaround: combine `_SOME` and `_NONE` to express "exactly one match."

These are Cypher-language constraints, not OGM bugs: a pattern comprehension cannot host a `CALL` subquery, and aggregation is not allowed inside one.

#### Performance

Each scope (`where`, `select`, sort) emits its own `CALL { WITH n; WITH n AS this; <statement> }` block per `@cypher` field reference. A query that references the same `@cypher` field in all three scopes emits three `CALL` blocks. This is functionally correct and parameter-isolated, but worth knowing if your statement is expensive (multi-hop traversals, aggregations over large fan-outs). For frequently-accessed computed values, consider materializing as a stored property updated on write instead.

### Node-Level Security

Node-Level Security (NLS) is a per-request filter layer that compiles into the existing WHERE pipeline. It is opt-in: an OGM constructed without the `policies` option emits byte-identical Cypher to a no-policy OGM. Policies return `<Node>Where` partials, so every operator, quantifier, connection filter, and nested traversal already supported by `WhereCompiler` is automatically available inside policies — no new DSL.

#### Declaration

```typescript
import { OGM, override, permissive, restrictive } from 'grafeo-ogm';

// Any object type works, `interface` or `type`.
interface RequestCtx {
  userId: string;
  capabilities: string[];
  tierIds: string[];
}

// The third generic (v2.31.0+) types the context: `c` is RequestCtx in
// every policy callback below, and withContext() checks its argument.
const ogm = new OGM<ModelMap, InterfaceModelMap, RequestCtx>({
  typeDefs,
  driver,
  policies: {
    Book: [
      // Compile-time short-circuit. When `when(ctx)` returns true, ALL
      // other policies for `Book.read` are dropped — query is byte-
      // identical to a no-policy query. Zero runtime cost for admins.
      override({
        operations: ['*'],
        when: (c) => c.capabilities.includes('admin'),
        name: 'admin-bypass',
      }),

      // OR-grant. Multiple permissives compose with OR — any match grants.
      permissive({
        operations: ['read'],
        when: (c) => ({ ownerId: c.userId }),
        name: 'owner-can-read',
      }),

      // Read-side restrictive — AND-row predicate. Compiles into the
      // WHERE clause and applies to read|delete|aggregate|count.
      // `when` receives only `ctx` and returns a where-partial (or
      // `false` for a hard deny).
      restrictive({
        operations: ['read'],
        when: (c) => ({ tierIds_IN: c.tierIds }),
        name: 'tier-isolation',
      }),

      // Write-side restrictive — Postgres `WITH CHECK` semantics. Runs
      // at the application layer for create|update only; receives both
      // `ctx` and the user-submitted `input`. MUST return a boolean.
      // The OGM rejects mixed read+write `operations` arrays — split a
      // single restrictive into two if you need both read- and write-
      // side coverage.
      restrictive({
        operations: ['create', 'update'],
        when: (c, input) =>
          (input as { ownerId?: string }).ownerId === c.userId,
        name: 'cannot-set-other-owner',
      }),
    ],
  },
  policyDefaults: {
    onDeny: 'empty', // Or 'throw' — raises PolicyDeniedError pre-compile.
    auditMetadata: true,
  },
});

// Per request:
async function visibleBooks(ctx: RequestCtx) {
  const Books = ogm.withContext(ctx).model('Book');
  return Books.find({ where: { published_GT: '2024-01-01' } });
}
```

Policies written inline in `policies` infer the context from the third generic. A policy built elsewhere takes it explicitly: `const ownBooks = permissive<RequestCtx>({ … })`. Without the third generic, callbacks receive `PolicyContext` (`Record<string, unknown>`), as before v2.31.0.

> **Policies apply only through `withContext`.** A model from a bare `ogm.model('Book')` / `ogm.interfaceModel(...)` carries no context, so it applies **no** policy: not the type's own, and not those of the types it reaches through relationships, nested writes or connects. Use `ogm.withContext(ctx).model(...)` for every request, and `ogm.unsafe.bypassPolicies().model(...)` when you mean system access (migrations, seeds, admin jobs). Since v2.24.0 a bare lookup on an OGM with `policies` warns once per OGM and type in 2.x and throws `OGMError` under `strict: true` (see [strict item 50](#50-a-bare-ogmmodel-on-an-ogm-configured-with-policies-since-2240)).

The Cypher emitted for the call above is roughly:

```cypher
MATCH (n:`Book`)
WHERE (n.`published` > $param0) AND ((n.`ownerId` = $param1) AND n.`tierIds` IN $param2)
RETURN n { .id, .title, .ownerId, .tierIds, ... }
```

#### Hierarchical ACL example

Combine permissives to express "owner OR member of an allowed tier":

```typescript
import { permissive, type PoliciesByModel } from 'grafeo-ogm';

const policies: PoliciesByModel<ModelMap> = {
  Book: [
    permissive({
      operations: ['read'],
      when: (c) => ({ ownerId: c.userId }),
      name: 'owner-can-read',
    }),
    permissive({
      operations: ['read'],
      // Returns a where-partial that uses the existing _SOME quantifier.
      when: (c) => ({ tiers_SOME: { id_IN: c.tierIds } }),
      name: 'tier-can-read',
    }),
  ],
};
```

Both permissives OR together — a row passes if either branch matches.

#### Interface inheritance

Policies on an interface AND with policies on every implementing concrete type. Concrete types can only narrow restrictives, never broaden — predictable. `OR` composition for permissives lets concrete types add allow paths their interface didn't anticipate.

```typescript
import { permissive, restrictive, type PoliciesByModel } from 'grafeo-ogm';

const policies: PoliciesByModel<ModelMap> = {
  Resource: [
    // Tenant isolation applies to every type that implements Resource.
    restrictive({ operations: ['read'], when: (c) => ({ tenantId: c.tenantId }) }),
  ],
  Book: [
    // Additional grant only for Book — composed via OR with any
    // Resource-level permissives.
    permissive({ operations: ['read'], when: (c) => ({ authorId: c.userId }) }),
  ],
};
```

#### Counting

`count()` is governed by the same policies as `aggregate()`: the type's `aggregate` policies, falling back to its `read` policies when it has none. Those decide the grant (permissives), the override short-circuit and default-deny. In addition, since v2.12.3, every **restrictive** registered on `count` is ANDed onto that clause. A restrictive that already applied because it also lists the resolved operation (`['read', 'count']`) is not added twice, so such policy sets compile exactly as before; a type whose only policy is a `count` restrictive counts the rows the restrictive admits. `InterfaceModel.count` does this per implementer, so each branch is exactly what that member's own `count()` enforces, and an interface-level `count` restrictive reaches every implementer.

A **permissive** registered on `count` alone grants nothing: there is no count-only grant in 2.x, because honouring one would change what `count()` returns. The OGM logs a warning once per such policy at construction (`count-permissive-ignored`). A permissive that also lists `read` or `aggregate` (or `'*'`) takes part through that operation, as before.

The audit metadata of a `count()` reports `operation: 'aggregate'`. On `Model.count`, `policiesEvaluated` lists the `count` restrictives that applied after the `aggregate` / `read` ones; `InterfaceModel.count` keeps listing only the interface's own resolved policies. `count` restrictives apply to `count()` only: `aggregate({ aggregate: { count: true } })` follows the `aggregate` / `read` policies, as before. Relationship `<rel>Aggregate { count }` fields and connection `totalCount` are selections of a read and apply the target type's `read` policy (see [Relationship aggregate selections](#relationship-aggregate-selections)).

> **Before v2.12.3** a `restrictive({ operations: ['count'] })` was never enforced: `count()` resolved only the `aggregate` / `read` policies, so a count that was meant to leave rows out counted them. Policy sets without a count-only restrictive compile the same Cypher as before.

#### Relationships and nested writes

Policies protect a **type**, wherever it is reached from. When a bound model reaches another type through a relationship, that type's own policies apply, whether or not the root type has any.

Reads:
- **Nested selection**: related nodes are filtered by their type's `read` policy.
- **Relationship filters** (`_SOME`, `_NONE`, `_ALL`, `_SINGLE`, `…Connection`, and since v2.28.1 `rel: null` / `rel_NOT: null`): these range over the related nodes the caller may see. At any depth, a hidden node neither satisfies nor falsifies the quantifier.
- **Relationship fulltext** (`fulltext: { charts: { TaggedFt: { phrase } } }`, since v2.28.1): a matching relationship counts only when the caller may see the related node. Before, edge text on a relationship to a hidden node made the root match.
- **Interface and union targets**: each related node is checked against the policy of its concrete type (`CASE WHEN n:Chart THEN <Chart policy> WHEN n:Drug THEN <Drug policy> … ELSE false END`).

Writes follow one principle: **a nested write enforces exactly what the equivalent direct write on the target type would.**

| Nested operation | Target-type policy applied |
|---|---|
| `connect` / `disconnect` (in `create` or `update`) | `read`: only visible nodes can be linked or unlinked |
| nested `update` | `update` row filter, plus its write restrictives (`WITH CHECK`) on the nested input |
| nested `create` (in `create` or `update`) | `create`: at least one permissive must apply, plus its write restrictives on the nested input |
| `delete` inside `update`, cascade `delete` | `delete` row filter |

Write restrictives and create default-deny are checked before the query runs, so a rejected nested write throws `PolicyDeniedError` and nothing is written.

**Mutation responses are reads.** The nodes that `create`, `update` and `upsert` return are filtered by the root type's `read` policy, checked against the node as it is after the write, just as `find` would filter them. A write to a node the context may update or create but not read still happens, but that node is left out of the response: it is missing from the `<plural>` array, and `upsert` returns `null`. The `info` counters still count it. Nested selections in the response were already filtered by their own target-type policies. Before v2.6.1 the root node came back in full, including fields its `read` policy hides.

> **A type without policies is open, but not a gateway.** Before v2.3.0, reading or writing through a type with no policies of its own skipped the policies of the types beyond it, and nested writes enforced no target-type policy at all. If a nested write into a protected type now gets filtered or denied, add the matching policy for that operation on the target type, or perform the write directly on its model.

#### Runtime labels

`create`, `createMany` and `upsert` accept `labels`, and `setLabels` accepts `addLabels` / `removeLabels`: extra labels for multi-label nodes. A label that **another declared node type carries** (its type name, or one of its `@node(labels: [...])`) puts the node in that type, where that type's model reaches it. Since v2.10.1 such a label is a write on that type and its policies apply; before v2.10.1 only the label string was validated, so `Public.create({ labels: ['Secret'] })` minted a `Secret` with none of `Secret`'s policies, `setLabels` converted rows into it, and a context that could update but not read a `Secret` could relabel it into an unprotected type and read it there.

| Call | Policy applied |
|---|---|
| `create`, `createMany`, `upsert` with `labels` naming type `T` | `T.create`: at least one `create` permissive must apply, and its write restrictives (`WITH CHECK`) must accept each input, as for a nested create. For `upsert` that is the `create` input and, in default mode, the `update` input too, since the labels also go on the node the MERGE matches. Denied → `PolicyDeniedError`, nothing is written. |
| `setLabels({ addLabels })` naming type `T` | `T.create` as above, with an **empty input** for `WITH CHECK` (the call carries no properties; a restrictive that inspects the input rejects, so create the node as `T` instead). The matched node must also pass the root type's **`read`** filter, beside its `update` filter: it becomes reachable through `T`'s model, so the context must be able to see it through this one. |
| `setLabels({ removeLabels })` naming type `T` (the root type included) | `T.delete`: the node must pass `T`'s `delete` row filter. Leaving a type is a delete from it. |
| default-mode `upsert` / `createMany({ skipDuplicates })` with `labels` naming `T` | the existing node the MERGE matches is relabelled (and, for `upsert`, updated) only where it passes the root `update` **and `read`** filters. Strict mode puts the labels on created nodes only. |

A label no declared type carries is unaffected, and so are a policy-free OGM and a bypass. For a node the call creates, a type counts only when the node will carry all of its labels; for an existing node, any shared label counts. Interface policies apply through the implementer. `policiesEvaluated` in the audit metadata lists these policies after the root's own.

#### Enforcement boundary

> **The OGM enforces policies at the compiler.** Policies do NOT apply to `ogm.$queryRaw`, `ogm.$executeRaw`, or to `@cypher` directive bodies that traverse from a stored field. If you need raw-Cypher enforcement, write the predicate into your raw Cypher manually or layer a Neo4j role/RBAC at the database.

#### Escape hatches

```typescript
const Books = ogm.withContext(ctx).model('Book');

// Disable policies for a single call. Logged via logger.warn.
await Books.find({ where: { id: 'b1' }, unsafe: { bypassPolicies: true } });

// Disable policies for a derived OGM (data migrations, admin scripts).
const adminOgm = ogm.unsafe.bypassPolicies();
```

Both paths emit byte-identical Cypher to a no-policy OGM.

#### Audit metadata

When `policies` is configured, every OGM-emitted query attaches transaction metadata:

```typescript
// The metadata of a policy-bound Book read:
const metadata = {
  ogmPolicySetVersion: '1.7.0',
  ctxFingerprint: '<sha256 of sorted ctx KEYS — never values>',
  modelType: 'Book',
  operation: 'read',
  policiesEvaluated: ['owner-can-read', 'tier-isolation'],
  bypassed: false,
};
```

Disable via `policyDefaults: { auditMetadata: false }`. The fingerprint is intentionally key-only — no ctx values are leaked.

> **Inside a transaction the per-call audit metadata does not reach the server.** neo4j-driver accepts transaction metadata only when a transaction begins, so it is attached on the OGM's own auto-commit sessions and on a caller-supplied `session`, but not to a call that runs in an already-open transaction (`$transaction`, an explicit `beginTransaction()` tx, or an `executeRead`/`executeWrite` managed tx). Since v2.4.8 each such call logs a `warn` instead of dropping the metadata silently; before v2.4.8 the docs claimed it was forwarded. To tag the transaction itself, pass metadata when it opens: `ogm.$transaction(fn, { metadata })`, `session.beginTransaction({ metadata })`, or `session.executeWrite(fn, { metadata })`.

`policiesEvaluated` lists only the policies that **applied** to the query. A restrictive whose `appliesWhen(ctx)` returned `false` is omitted (before v2.2.0 it was listed even though it contributed nothing). `explainPolicies` calls add `explain: true` and are always recorded, even with `auditMetadata: false`.

#### Explaining policy decisions

When a policy-bound read hides a node, `find` can only show *that* the node disappeared. `explainPolicies` shows *which* named clause decided it. It evaluates every `read` policy for the type separately, for each candidate node, without short-circuiting. Both `when:` and `cypher:` clauses are covered, and nodes the policies reject are returned too.

```typescript
const candidateIds = ['chart-8617', 'chart-8618'];
const report = await ogm
  .withContext(ctx)
  .model('Chart')
  .explainPolicies({ where: { id_IN: candidateIds }, select: { id: true } });

// [{
//   node: { id: 'chart-8617' },
//   visible: false,                        // exactly what `find` would enforce
//   overriddenBy: null,
//   permissiveGranted: true,
//   failedRestrictives: ['chart.dose-translation-coverage'],
//   policies: [
//     { name: 'chart.read-grant', kind: 'permissive', source: 'Chart', applied: true, outcome: 'pass' },
//     { name: 'chart.weight-zone', kind: 'restrictive', source: 'Chart', applied: true, outcome: 'pass' },
//     { name: 'chart.text-field-scope', kind: 'restrictive', source: 'Chart', applied: false, outcome: 'not-applied' },
//     { name: 'chart.dose-translation-coverage', kind: 'restrictive', source: 'Chart', applied: true, outcome: 'fail' },
//   ],
// }]
```

| `outcome` | Meaning |
|---|---|
| `pass` | Applied, and its predicate evaluated to `true`. |
| `fail` | Applied, and it evaluated to `false`. This includes a restrictive hard deny (`when: () => false`). |
| `null` | Applied, and it evaluated to NULL (for example, a missing property). Enforcement treats NULL as not-true. It is reported separately from `fail` because the fix is different. |
| `abstain` | Applied, but it emitted no predicate. A permissive abstain grants nothing; a restrictive abstain restricts nothing. |
| `not-applied` | `appliesWhen(ctx)` returned `false` (for an override: `when(ctx)` returned `false`). The policy was not evaluated. |
| `skipped` | Not evaluated, because an earlier override fired. |

How it works:

- **Same predicates as `find`.** The explain query projects the exact compiled fragments `find` would enforce. `visible` is computed from the same composed predicate `find` puts in its `WHERE`. The verdict recomputed from the per-policy outcomes must agree with it; if it ever doesn't, the call throws instead of returning a wrong explanation.
- **Candidate selection.** `where` and `labels` select candidates exactly as in `find`, including target-type policies on relationship filters. The root type's policy clause is reported, not used as a filter. Candidates that don't match `where` are simply absent from the result.
- **Selection.** `select` / `selectionSet` accept everything `find` accepts. Relationships in the selection are still filtered by their own target-type policies. Only the root type's policies are explained.
- **Read-only.** When grafeo opens the session itself, it opens it in `READ` access mode, so the server rejects any write. If you pass your own `transaction` or `session`, it is used as-is, and you control its access mode.
- **Bounded.** `options.limit` defaults to 100, and values above 1,000 are rejected. Each candidate evaluates every policy, and the enforcement predicate is evaluated a second time for the cross-check, so explain costs more than a normal read. `sort` and `offset` are supported.
- **Unnamed policies** are reported as `<source>.<kind>[<index>]` with `named: false`. Give every policy a `name` if you want stable, readable output.
- **Default deny is reported, not thrown.** With `onDeny: 'throw'`, `explainPolicies` still returns rows with `visible: false` and `permissiveGranted: false`.

> **Security: `explainPolicies` bypasses policy filtering by design.** It returns nodes the bound context cannot see, together with their selected fields. Expose it only on admin-only diagnostic paths, and never let request input decide whether it runs. Every call logs a `warn` and is tagged `explain: true` in the transaction metadata. It is only available on policy-bound models (`ogm.withContext(ctx).model(...)`) and throws on a model with no policy binding or on a policy-bypassed OGM. In this release it covers `Model` and the `read` operation only: `InterfaceModel`, `count`, `aggregate`, and `delete` are not supported yet.

#### Limitations

- **`@cypher` scalar fields inside a policy `where`-partial throw when the policy is injected into nested-selection enforcement.** Refactor the policy to use stored properties or a relationship traversal.
- **A `@cypher` field whose type is a node, interface or union type is read through that type's `read` policy** wherever its value is used: selected bare (since 2.20.1), and in a `where` filter or as a sort key (since 2.22.1), at the root, inside `_SOME` / `_NONE` / `_ALL` / `_SINGLE` and connection filters, in `count` / `aggregate`, through `InterfaceModel`, and as a nested `sort` key. A hidden node reads as `null`, and hidden elements are removed from a list, so `topPost_NOT: null` or `options.sort: [{ topPost: DESC }]` cannot tell that a hidden node exists. If the target's read policy itself depends on a `@cypher` field, filtering or sorting by such a field throws (fail closed).
- **`upsert`** enforces exactly what the equivalent direct calls would. When no node matches the `where`, it creates one under the `create` policy (default-deny and `WITH CHECK`). When a node matches, the type's `update` row filter applies to it, the same clause a direct `update` puts in its `WHERE`: the node is updated only if it passes, and if it fails nothing is written and `upsert` returns `null`, just as a direct `update` matches 0 rows. The update input is also checked against the update `WITH CHECK`. As with `update`, the matched node does not have to be readable. With `skipDuplicates`, `createMany` adds default-mode `labels` to an existing node it matches only if that node passes the `update` row filter. Before v2.6.1 only the `WITH CHECK` ran, so `upsert` could rewrite any existing node, including the owner field the update policy keys on.
- **Restrictives are split into read-side and write-side flavors.** A restrictive's `operations` array determines which `when` signature applies. Read-side ops (`read|delete|aggregate|count`) → `when(ctx)` returns a where-partial or boolean. Write-side ops (`create|update`) → `when(ctx, input)` returns a boolean only. Mixed arrays (e.g. `['read', 'create']`) are rejected at construction time — split into two restrictives. Each flavor is invoked exactly once per query (read-side at compile, write-side at the application layer). Use `isReadRestrictive` / `isWriteRestrictive` if you need to inspect a policy at runtime.
- **InterfaceModel branches.** Each implementer's `CASE` branch is exactly the policy clause that implementer's own model enforces, including the interface-level policies it inherits. An implementer with no policies of its own therefore gets only the interface-level ones. The OGM emits a `logger.warn` at construction time when an interface has policies and one of its implementers does not. Silence it by registering an explicit policy on each implementer.
- **`edge` filters in nested-write `where`** (connect, disconnect, nested update and delete) are not supported and throw.
- **`@cypher` fields in the policies of more than one member of an interface or union** cannot be combined in one query and throw. Refactor all but one to stored properties.
- **No AsyncLocalStorage integration.** Context is supplied via explicit `withContext()` only — create one wrapper per request, discard after.

### Raw Cypher

```typescript
// Read query
const results = await ogm.$queryRaw<{ name: string; count: number }>(
  'MATCH (a:Author)-[:WRITTEN_BY]-(b:Book) RETURN a.name AS name, count(b) AS count',
);

// Write operation
const { recordsAffected } = await ogm.$executeRaw(
  'MATCH (b:Book) WHERE b.published < $cutoff DELETE b',
  { cutoff: '2020-01-01' },
);
```

### Transactions

```typescript
// Callback style — interactive transaction
await ogm.$transaction(async (ctx) => {
  await Book.create({ input: [{ title: 'Book A' }], context: ctx });
  await Book.update({
    where: { id: 'book-1' },
    update: { title: 'Updated' },
    context: ctx,
  });
  // Committed on success, rolled back on error
});

// Sequential style — array of operations
const [books, authors] = await ogm.$transaction([
  (ctx) => Book.find({ select: { id: true }, context: ctx }),
  (ctx) => Author.find({ select: { id: true }, context: ctx }),
]);

// Transaction metadata (v2.4.8) — sent to the server when the tx begins,
// visible in SHOW TRANSACTIONS and the query log
await ogm.$transaction(
  async (ctx) => {
    /* ... */
  },
  { metadata: { job: 'nightly-import' } },
);
```

Per-call policy audit metadata cannot be attached once a transaction is open; see [Audit metadata](#audit-metadata).

### Interface Models

Query across all types implementing a shared interface:

```typescript
const Entity = ogm.interfaceModel('Entity');

// Returns both Users and Organizations with __typename
const entities = await Entity.find({
  where: { name_CONTAINS: 'Acme' },
  selectionSet: `{ id name }`,
});
// [{ id: '1', name: 'Acme Corp', __typename: 'Organization' }, ...]

// Count across all implementing types
const total = await Entity.count();

// Aggregate across all implementing types
const agg = await Entity.aggregate({
  aggregate: { count: true },
});
```

Interface models are **read-only**. Use `ogm.model('User')` or `ogm.model('Organization')` for mutations.

Since v2.5.0 they match nodes by their implementors' labels (`MATCH (n:(User|Organization))`), so nodes written with `ogm.model('User').create(...)` are found without carrying an `Entity` label. Each implementor's own read policy applies to its rows.

### Aggregation

```typescript
const Book = ogm.model('Book');

// Simple count
const total = await Book.count();
const published = await Book.count({ where: { status: BookStatus.Published } });

// Field aggregation (min, max, average)
const priceStats = await Book.aggregate({
  aggregate: { count: true, price: true },
});
// { count: 42, price: { min: 9.99, max: 59.99, average: 24.50 } }

// With where filter
const publishedStats = await Book.aggregate({
  where: { status: BookStatus.Published },
  aggregate: { count: true, price: true },
});
```

### Relationship aggregate selections

Since 2.7.0, every relationship `posts` has a `postsAggregate` field you can select next to the others, in a `selectionSet` or the typed `select`. It has the shape and the semantics of `@neo4j/graphql` 5.x:

```typescript
const [author] = await Author.find({
  where: { id },
  selectionSet: `{
    id
    postsAggregate(where: { published: true }) {
      count
      node { title { shortest longest } views { min max average sum } }
      edge { weight { max } }
    }
  }`,
});
// author.postsAggregate.count → 3
// author.postsAggregate.node.views → { min: 10, max: 950, average: 326.66…, sum: 980 }

await Author.find({
  select: {
    id: true,
    postsAggregate: {
      where: { published: true },
      select: { count: true, node: { select: { views: { select: { sum: true } } } } },
    },
    friendsAggregate: true, // count and every aggregate of every field
  },
});
```

| Field type | Aggregates | Result |
|---|---|---|
| `count` | | `Int`: matched relationships (0 for none) |
| `ID` | `shortest`, `longest` (lexicographic min / max, as upstream), `min`, `max` | string |
| `String` | `shortest`, `longest` (by length; nulls ignored), `min`, `max` (lexicographic) | string |
| `Int` | `min`, `max`, `sum`; `average` (a float) | number |
| `Float` | `min`, `max`, `average`, `sum` | number |
| `BigInt` | `min`, `max`, `average`, `sum` | **string**, as upstream's `BigInt` scalar (exact past 2^53) |
| `DateTime`, `LocalDateTime`, `LocalTime`, `Time`, `Duration` | `min`, `max` | ISO string, as the node fields |
| `Boolean`, `Date`, enums, points, lists, `@cypher` fields | none (selecting one throws) | |

The generated aggregate types still declare v2.6.3's list-field members (e.g. `tags: StringAggregateSelection`) so existing code keeps compiling; they are `@deprecated` and go in 3.0.

On an empty set `count` and `sum` are `0` (`"0"` for BigInt) and every other aggregate is `null`. `average` and `sum` follow Neo4j's own `avg()` / `sum()` exactly. That includes the incremental mean and an integer sum that overflows into a float.

- **Arguments:** `where` (the target type's where input, compiled like any relationship filter) and `directed` (`false` matches the relationship in either direction). Selection `options` are rejected.
- **Targets:** concrete, interface (node aggregates over the interface's fields) and union (`count` and `edge` only; a union has no common node fields). `edge { … }` needs `@relationshipProperties`.
- **Everywhere:** root, nested at any depth, connection `node` selections, inline fragments, `InterfaceModel` (including relationships declared on the interface) and mutation response selections.
- **Policies:** an aggregate measures exactly what the same relationship selected as a list returns under the same context: `where` AND the target's `read` policy (per member for an interface / union target), and, under `strict: true`, the member restriction of an abstract target. A node the context cannot read never changes `count`, `min`, `max` or any other aggregate, and edge aggregates only measure edges to readable nodes.
- **Cypher:** everything is an expression (`COUNT { … }` and `reduce(…)` over a pattern comprehension), valid at any depth on Neo4j 5.x. There is no aggregating function, no `CALL` and no APOC.

The generated types carry `<relationship>Aggregate?: Maybe<…AggregationSelection>` on node and interface types and in the `SelectFields`. The `<relationship>Aggregate` **where** filters (`postsAggregate: { count_GT: 1 }` in `where`) are still not supported.

---

## Vector Search

grafeo-ogm supports Neo4j's native vector indexes via the `@vector` directive. The directive lives on `@node` types, mirrors the official `@neo4j/graphql` spec shape, and enables two typed query methods on the generated model: `searchByVector` (pass a pre-computed embedding) and `searchByPhrase` (encode text server-side via the Neo4j GenAI plugin). Results are returned as `Array<{ node, score }>`.

### Schema

Declare one or more vector indexes on a node type. Set `provider` only on indexes that should support phrase search; plain vector search is always available.

```graphql
type Article @node @vector(indexes: [
  {
    indexName: "article_content_idx"
    queryName: "similarArticles"
    embeddingProperty: "embedding"
    provider: "OpenAI"
  },
  {
    indexName: "article_title_idx"
    queryName: "similarTitles"
    embeddingProperty: "titleEmbedding"
    # no provider — only searchByVector is available for this index
  }
]) {
  id: ID! @id
  title: String!
  content: String!
  embedding: [Float!]!
  titleEmbedding: [Float!]!
  published: Boolean!
}
```

### Creating the index in Neo4j

The `grafeo db push` CLI creates `@vector` indexes for you — the directive carries no dimensions, so supply them in your config's `vectorIndexes` map (keyed by index name) and `db push` issues the `CREATE VECTOR INDEX`. See the [CLI → `grafeo db push`](#grafeo-db-push) section. The runtime `assertIndexesAndConstraints()` does **not** create vector indexes (only fulltext indexes and unique constraints).

You can also run the Cypher yourself as part of a migration:

```cypher
CREATE VECTOR INDEX article_content_idx FOR (n:Article) ON n.embedding
OPTIONS { indexConfig: { 'vector.dimensions': 1536, 'vector.similarity_function': 'cosine' } }
```

### `searchByVector` — top-k similarity with a pre-computed embedding

Use this when you already have an embedding vector (for example, computed via an external SDK in your application code). `k` is clamped to the range `[1, 1000]`.

```typescript
const Article = ogm.model('Article');

const vector = await myEmbedder.embed('distributed consensus algorithms');

const results = await Article.searchByVector({
  indexName: 'article_content_idx',
  vector,
  k: 10,
  where: { published: true },
  select: { id: true, title: true },
});
// results: Array<{ node: { id: string, title: string }, score: number }>
```

Compiles to:

```cypher
CALL db.index.vector.queryNodes($v_name, $v_k, $v_vector) YIELD node AS n, score
WHERE n.published = $param0
RETURN n { .id, .title } AS n, score
```

### `searchByPhrase` — server-side encoding via Neo4j GenAI

Use this when you want Neo4j to encode the phrase for you. This requires two things:

1. The index's `@vector` entry has a `provider` set (e.g. `"OpenAI"`, `"AzureOpenAI"`, `"VertexAI"` — whatever the GenAI plugin accepts).
2. The **Neo4j GenAI plugin** is installed on the database.

API credentials never appear in the schema. Pass them at query time via `providerConfig`:

```typescript
const Article = ogm.model('Article');

const results = await Article.searchByPhrase({
  indexName: 'article_content_idx',
  phrase: 'distributed consensus algorithms',
  k: 10,
  providerConfig: { token: process.env.OPENAI_API_KEY },
  where: { published: true },
  select: { id: true, title: true },
});
// results: Array<{ node: { id: string, title: string }, score: number }>
```

Compiles to:

```cypher
CALL genai.vector.encode($v_phrase, $v_provider, $v_providerConfig) YIELD vector AS __v_encoded
CALL db.index.vector.queryNodes($v_name, $v_k, __v_encoded) YIELD node AS n, score
WHERE n.published = $param0
RETURN n { .id, .title } AS n, score
```

Calling `searchByPhrase` on an index that does not have `provider` set throws at compile time with a descriptive error.

### Generated types

For the `Article` schema above, `generateTypes` emits typed helpers with literal-string index names:

```typescript
export type ArticleVectorResult = { node: Article; score: number };

export type ArticleVectorSearchByVectorInput = {
  indexName: 'article_content_idx' | 'article_title_idx';
  vector: number[];
  k: number;
  where?: ArticleWhere;
  selectionSet?: string;
  labels?: string[];
};

export type ArticleVectorSearchByPhraseInput = {
  indexName: 'article_content_idx'; // only indexes with provider set
  phrase: string;
  k: number;
  providerConfig?: Record<string, unknown>;
  where?: ArticleWhere;
  selectionSet?: string;
  labels?: string[];
};
```

`ArticleVectorSearchByPhraseInput` is only emitted when at least one `@vector` index declares `provider`. Index-name typos surface as TypeScript errors.

### Not supported (deferred)

The following were intentionally left out of this release:

- **`@embedded(from:, using:)` auto-write directive** — automatic embedding on create / update. Requires a pluggable embedder port and peer-dependency adapters.
- **Third-party embedder SDKs** (`grafeo-ogm/embedders/openai`, etc.) — tracked for a future release with optional peer dependencies.
- **Relationship-level `@vector` indexes** — the current Neo4j / official spec only supports node vector indexes.
- **Vector index creation via the runtime `assertIndexesAndConstraints`** — that method covers fulltext indexes and unique constraints only. Create vector indexes with the `grafeo db push` CLI (see [CLI](#cli)) or run `CREATE VECTOR INDEX` yourself.

---

## Type Generation

Generate TypeScript types from your schema for compile-time safety. **No Neo4j driver connection needed at build time.**

### Usage

```typescript
import { generateTypes } from 'grafeo-ogm';
import fs from 'fs';

const result = await generateTypes({
  typeDefs: fs.readFileSync('./schema.graphql', 'utf-8'),
  outFile: './src/generated/ogm-types.ts',
});

console.log(`Generated ${result.typeCount} types in ${result.durationMs}ms`);
```

### Using Generated Types

```typescript
import { OGM } from 'grafeo-ogm';
import type { ModelMap } from './generated/ogm-types';

const ogm = new OGM<ModelMap>({ typeDefs, driver });

// ogm.model('Book') is now fully typed:
const Book = ogm.model('Book');

// Book.find() returns typed Book objects
// Book.create() accepts typed BookCreateInput
// Book.find({ where: ... }) validates BookWhere
// Book.find({ select: ... }) validates BookSelectFields
```

### Configuration

| Option | Type | Default | Description |
|---|---|---|---|
| `typeDefs` | `string` | *(required)* | Raw GraphQL schema string |
| `outFile` | `string` | *(required)* | Output file path |
| `config.packageName` | `string` | `'grafeo-ogm'` | Package name in generated import statements |
| `config.stringMatchesFilter` | `boolean` | `true` | Enable `_MATCHES` regex operator in where types |
| `config.formatOutput` | `boolean` | `true` | Format output with Prettier |
| `config.prettierConfig` | `object` | `undefined` | Custom Prettier configuration |
| `config.header` | `string` | `undefined` | Custom header comment prepended to the file |

### Custom Package Name

If you install grafeo-ogm under an npm alias:

```typescript
import { generateTypes } from 'grafeo-ogm';

await generateTypes({
  typeDefs,
  outFile: './src/generated/ogm-types.ts',
  config: { packageName: '@myorg/ogm' },
});
```

### What Gets Generated

The generator runs 16 specialized emitters to produce:

- **Node types** -- TypeScript interfaces for each `@node` type (e.g., `Book`, `Author`)
- **Where types** -- All operator suffixes per field (e.g., `BookWhere` with `title_CONTAINS`, `id_IN`)
- **CreateInput / UpdateInput** -- Typed mutation inputs with nested relationship operations
- **ConnectInput / DisconnectInput** -- Relationship operation inputs
- **SelectFields** -- Types for the programmatic `select: {}` API
- **SelectResult** -- The shape a `select` produces, as a standalone type (`SelectResult<Book, typeof select>`); model methods still return the full node type
- **ConnectionWhere** -- Edge property filtering types
- **SortInput** -- Sort options with direction constraints
- **AggregateSelection** -- Aggregation return types
- **MutationResponse** -- Typed mutation return shapes
- **FulltextInput** -- Fulltext search input types
- **ModelMap / InterfaceModelMap** -- Generic maps for `ogm.model()` and `ogm.interfaceModel()`

---

## Testing Utilities

Import from `grafeo-ogm/testing`:

```typescript
import {
  createCompileOnlyOgm,
  compile,
  normalizeCompiled,
  CypherAssert,
  Neo4jRecordFactory,
  SelectionSetFactory,
} from 'grafeo-ogm/testing';
```

(Every testing export is also available from `grafeo-ogm`.)

### Compile-only OGM

Since v2.27.0. A unit test that mocks `model.find` never reaches grafeo, so
nothing grafeo decides (how a `where` compiles, a filter dropped by an
empty `AND`, a `_MATCHES` pattern the ReDoS guard refuses, a strict-mode
rejection, where a policy predicate goes) is visible in your CI. A
compile-only OGM turns a model call into the statement it would send, with
no driver and no database, in milliseconds:

```typescript
import { createCompileOnlyOgm, compile } from 'grafeo-ogm/testing';
import type { ModelMap, InterfaceModelMap } from './grafeo.generated';

// Same config as your production OGM, minus driver / database.
const ogm = createCompileOnlyOgm<ModelMap, InterfaceModelMap>({
  typeDefs,
  strict: true,
  policies,
});

const q = await compile(ogm.model('Book')).find({
  where: { title_CONTAINS: 'graph', mode: 'insensitive' },
});
expect(q.cypher).toContain('toLower(n.`title`) CONTAINS toLower($param0)');
expect(q.params).toEqual({ param0: 'graph' });

// Whatever the real call throws before it reaches the database, compile rejects with.
await expect(
  compile(ogm.model('Book')).find({ where: { title_MATCHES: '(a+)+' } }),
).rejects.toThrow(/Unsafe `_MATCHES` pattern/);

// Policies: the predicate and the audit metadata the call sends.
const scoped = await compile(ogm.withContext({ tenantId: 't1' }).model('Book')).update({
  where: { id: 'b1' },
  connect: { author: { where: { node: { id: 'a1' } } } },
});
expect(scoped.metadata).toMatchObject({ modelType: 'Book', operation: 'update' });
```

`compile(model)` wraps any model of a compile-only OGM: `ogm.model(name)`,
`ogm.interfaceModel(name)`, `ogm.withContext(ctx).model(name)`,
`ogm.unsafe.bypassPolicies().model(name)`. It offers every method that
compiles to one statement — `find`, `findFirst`, `findUnique`,
`findFirstOrThrow`, `findUniqueOrThrow`, `count`, `aggregate`, `create`,
`createMany`, `update`, `updateMany`, `delete`, `deleteMany`, `upsert`,
`setLabels`, `searchByVector`, `searchByPhrase`, `explainPolicies` (an
interface model: its read methods) — with the same parameters as the real
method, generated types included. Each resolves to a `CompiledQuery`:

| Field | |
|---|---|
| `cypher` | The Cypher text, exactly as the real call sends it |
| `params` | The parameters, exactly as sent (neo4j `Integer`s, temporals, …) |
| `metadata` | Transaction metadata the call sends (policy audit fields), if any |
| `accessMode` | `'READ'` when the call opens a read session (`explainPolicies`) |
| `warnings` | The default-mode warnings logged while compiling this call — every call, not once per OGM |

The statement is produced by the real model method — there is no second
compiler — so strict mode, `features`, unknown-key checks, the `_MATCHES`
guard and policies (default-deny, WITH CHECK, nested-write checks) all run.
What a method does with the *result* is not run: `findFirstOrThrow` does not
throw `RecordNotFoundError`, and mutation counters do not exist. For
`update` / `updateMany`, `compile` returns the statement as first sent: in
default mode, a statement whose nested delete is reached through a cycle is
re-run once with an alive guard if the server reports `EntityNotFound`, and
that re-run is not compiled (strict mode compiles the guard up front).

Limits:

- `context` takes only `metadata`; a `transaction`, `session` or
  `executionContext` is refused, since it would run the statement.
- A model method called directly on a compile-only OGM rejects with an
  `OGMError`, and so do `$queryRaw`, `$executeRaw`, `$transaction`,
  `$cloneSubgraph`, `$deleteSubgraph` and `assertIndexesAndConstraints`.
- `compile()` refuses a model from an OGM with a real driver.

**Stability.** The `CompiledQuery` shape, the list of compilable methods
and the `normalizeCompiled` rules follow semver. **The Cypher text does
not**: it can change in any release that fixes or improves a statement
(the CHANGELOG says so when it does). Assert on what matters to you
(`toContain`, `CypherAssert`), and treat snapshots as a diff to review when
you upgrade, not as a contract.

`normalizeCompiled(q)` returns a snapshot-friendly copy: neo4j `Integer` →
number (decimal string outside the safe range), `bigint` → decimal string,
JS `Date` → ISO string, temporal and point values → their `toString()`,
object keys sorted, trailing whitespace trimmed from each Cypher line.
Param names are left as they are: they are numbered deterministically per
call.

```typescript
import { compile, normalizeCompiled } from 'grafeo-ogm/testing';

const where = { title_CONTAINS: 'graph' };
expect(normalizeCompiled(await compile(ogm.model('Book')).find({ where }))).toMatchSnapshot();
```

### `_MATCHES` guard

`assertSafeRegexPattern(pattern, context)` (since 2.27.0, also from
`grafeo-ogm`) is the guard every `_MATCHES` value passes: it throws the
`OGMError` the query would throw. `isSafeRegexPattern(pattern)` returns
`true` / `false` instead. The accepted set can tighten in a security
release, so test the patterns your code sends. See
[`_MATCHES` and the ReDoS guard](#where-operators) for what it accepts.

```typescript
import { isSafeRegexPattern } from 'grafeo-ogm/testing';

expect(isSafeRegexPattern('^ABC-[0-9]+$')).toBe(true);
expect(isSafeRegexPattern('(?is).*term.*')).toBe(true); // dot-all contains form
expect(isSafeRegexPattern('(?i).*term.*')).toBe(false); // quadratic without (?s)
```

### CypherAssert

Assert on compiled Cypher and its parameters:

```typescript
// Equal after collapsing whitespace and renaming params to $p0, $p1, …
CypherAssert.assertStructurallyEqual(cypher, 'MATCH (n:`Book`) RETURN n');

// A clause is present and contains a fragment
CypherAssert.assertContainsClause(cypher, 'WHERE', 'n.price');

// A fragment is absent
CypherAssert.assertNotContainsClause(cypher, 'DELETE');

// Only the listed keys are checked. Object key order doesn't matter;
// bigints compare by value, and a neo4j Integer never equals a plain number.
CypherAssert.assertParams(params, { param0: 'Graph Databases' });
```

### Neo4jRecordFactory

Build mock Neo4j values for unit tests without a running database:

```typescript
const record = Neo4jRecordFactory.create({ title: 'Test Book', count: 2 });
const count = Neo4jRecordFactory.integer(42);

// Same fields and toString() as the driver's datetime($iso): the offset,
// all nine fractional digits and an [Area/City] zone id are kept (v2.4.8).
const dt = Neo4jRecordFactory.dateTime('2024-01-01T10:00:00.123456789+02:00');

// v2.9.0 — { strict: true } (the default in 3.0) also matches Neo4j where
// the 2.x default keeps its v2.8.0 value: it throws where Neo4j rejects the
// string and spells zone ids as Neo4j does. See Strict mode, item 21.
Neo4jRecordFactory.dateTime('2024-07-01T10:00:00[europe/berlin]', { strict: true });
// => 2024-07-01T10:00:00+02:00[Europe/Berlin]  (default: [europe/berlin], and warns)
Neo4jRecordFactory.dateTime('2024-07-01T10:00:00Z[Europe/Berlin]', { strict: true });
// => throws: timezone and offset do not match  (default: 10:00Z[Europe/Berlin], and warns)

// Properties are stored as given; use integer() where the driver would
// return an Integer. The third argument (v2.4.8) sets identity / elementId.
const node = Neo4jRecordFactory.node(
  ['Book'],
  { title: 'Mock', pages: Neo4jRecordFactory.integer(300) },
  { identity: 1, elementId: '4:test:1' },
);
```

### SelectionSetFactory

Build selection sets programmatically:

```typescript
SelectionSetFactory.gql(['id', 'title', { author: ['name'] }]);
// => '{ id title author { name } }'

SelectionSetFactory.select(['id', 'title', { author: ['name'] }]);
// => { id: true, title: true, author: { select: { name: true } } }
```

---

## How grafeo-ogm stays correct

grafeo-ogm has shipped many releases, and its security fixes are disclosed in published advisories. This is how fixes are found, proven and released.

**Tested against a real database, not only mocks**

- Every pull request, every push to `main` and every npm publish runs the live suites (`tests/integration/`: 100 suites, 1,100+ tests) against Neo4j 5.26 with APOC and GenAI ([`live.yml`](./.github/workflows/live.yml)). The publish job in [`release.yml`](./.github/workflows/release.yml) cannot start until that run is green.
- Each live suite is opt-in on an environment variable, so a missing variable could quietly skip it. [`assert-live-suites-ran.cjs`](./scripts/ci/assert-live-suites-ran.cjs) fails the job if any live test was skipped or any spec file is missing from the report.
- Seven property-based suites (`tests/integration/properties/`, fast-check, fixed seed) run randomly generated reads and writes on the server and check the invariants below, plus scalar round-trips, aggregate counts, and that an allow-all policy set behaves exactly like no policies.

**Invariants every change must keep**

- Generated Cypher runs on Neo4j 5.x (5.26 LTS, Aura): you get a result or an `OGMError`, never a server syntax error.
- A write returns each updated node exactly once, whatever the nested operations match, and does not half-commit when a nested match finds nothing.
- A write changes only what it names: matched roots, nodes reached by nested operations, new nodes and the named relationships.
- A type's [node-level security](#node-level-security) policy applies on every path that reaches it: root, nested selection, relationship filters, connect / disconnect, nested create / update and cascade delete.
- Write input the runtime does not support throws `OGMError` instead of being silently dropped.

**Security practice**

- Values are always Cypher parameters; identifiers and labels are validated and backtick-escaped; `_MATCHES` patterns must pass a fail-closed ReDoS guard. See [Security](#security).
- An OGM without `policies` emits byte-identical Cypher, pinned by a regression test, so the policy layer costs nothing when unused.
- A bug fix starts with a failing test against a live Neo4j 5.26 and is shown to fail on the code before the fix.
- Security fixes are disclosed in public [GitHub security advisories](https://github.com/neomodular/grafeo-ogm/security/advisories) (13 published so far) and in the [CHANGELOG](./CHANGELOG.md). To report one privately, see [SECURITY.md](./SECURITY.md).

**Versioning**

- Semantic versioning, with every release in the [CHANGELOG](./CHANGELOG.md). A fix that changes behaviour callers may rely on ships as a minor release with a "Behavior changes" section, never as a patch.
- Since 2.9.0, when a fix would change results that existing code may rely on, the default keeps the old behaviour and logs a one-time warning; the corrected behaviour is opt-in with [`strict: true`](#strict-mode), which becomes the default in 3.0. Security fixes, and fixes for input that was silently dropped or rejected by the server, are not held behind the switch.

---

## Security

See also: [How grafeo-ogm stays correct](#how-grafeo-ogm-stays-correct) and [SECURITY.md](./SECURITY.md) for reporting a vulnerability.

grafeo-ogm implements 8 layered security controls. Every user-provided value passes through validation before it reaches the Cypher string.

### 1. Parameterization

All user values become `$paramN` references. No value is ever string-interpolated into Cypher:

```typescript
// Input:  { name: "'; DROP DATABASE neo4j; //" }
// Cypher: n.name = $param0
// Params: { param0: "'; DROP DATABASE neo4j; //" }
```

### 2. Identifier Validation

Field names, sort fields, and aggregate fields are validated against `/^[a-zA-Z_][a-zA-Z0-9_]*$/`. Any identifier containing special characters is rejected before query compilation.

### 3. Label Validation

Labels used in `MATCH`, `SET`, and `REMOVE` are validated with the same regex, preventing label injection attacks.

### 4. Prototype Pollution Prevention

Keys `__proto__`, `constructor`, and `prototype` are blocked in all `where` and `update` inputs. The ResultMapper uses `Object.create(null)` for all output objects to prevent prototype chain attacks.

### 5. Lucene Escaping

Special Lucene characters (`+ - && || ! ( ) { } [ ] ^ " ~ * ? : \ /`) are escaped before being passed to fulltext queries.

### 6. Depth Limiting

- WhereCompiler: max recursion depth of 10
- SelectionCompiler: configurable max relationship traversal depth (default 5)

Prevents denial-of-service via deeply nested or circular inputs.

### 7. Sort Direction Validation

Sort directions are strictly validated as `"ASC"` or `"DESC"`. Any other value -- including injected Cypher fragments -- is rejected.

### 8. `_MATCHES` ReDoS guard

A `_MATCHES` value is a regex, and parameterization does not make it harmless: the pattern itself is what runs. Neo4j runs `=~` on Java's backtracking engine. **A running regex cannot be interrupted.** On Neo4j 5.26, a query whose transaction had timed out (`db.transaction.timeout` or a driver `timeout`) and that had been killed with `TERMINATE TRANSACTION` was reported as terminated, but kept one CPU core at 100% until the regex finished. The cost also adds up over every row scanned.

That is why the guard fails closed. It accepts a pattern only when it can prove linear-time matching, and refuses everything else, with no bypass. See [`_MATCHES` and the ReDoS guard](#where-operators) for what it accepts and refuses. To remove the operator from your API entirely, set `features.filters.String.MATCHES: false`.

### Best Practices

- Always use the OGM's query methods instead of raw Cypher when possible
- Use `generateTypes()` for compile-time validation of inputs
- Set appropriate depth limits for your schema's relationship density
- Use `$transaction()` for multi-step operations to maintain consistency
- Keep `@unique` constraints on fields used for `findUnique` lookups

---

## Migration from @neo4j/graphql-ogm

grafeo-ogm keeps the `@neo4j/graphql-ogm` API, so the switch starts with a dependency and an import change. Then check your code against the differences listed below ([What's the Same](#whats-the-same), [What Changed](#what-changed-under-the-hood), [`OR: []`](#deliberate-divergence-or--matches-nothing)) and the 2.x defaults that [strict mode](#strict-mode) changes, and adopt the new features at your own pace.

> Hit `ERESOLVE … peer neo4j-driver@"^5.8.0" from @neo4j/graphql-ogm` or `No matching version found for @neo4j/graphql-ogm@6`? See [Using the OGM on neo4j-driver 6](docs/migrate-from-neo4j-graphql-ogm.md) for why it happens and your options.

### Step 1: Replace the dependency

```bash
npm uninstall @neo4j/graphql-ogm
npm install grafeo-ogm
```

### Step 2: Update imports

```diff
- import { OGM } from '@neo4j/graphql-ogm';
+ import { OGM } from 'grafeo-ogm';
```

### Step 3: Update type generation

`@neo4j/graphql-ogm`'s `generate({ ogm, outFile })` takes an `OGM` instance and runs GraphQL Code Generator over the `@neo4j/graphql` schema. grafeo-ogm's `generateTypes({ typeDefs, outFile })` (or `grafeo generate`) reads the SDL directly. Neither connects to Neo4j. Regenerate your types with it and fix what no longer compiles.

### Step 4 (optional): Adopt new features

These are incremental improvements you can adopt at your own pace:

| Old Pattern | New Alternative | Benefit |
|---|---|---|
| `selectionSet` strings | `select: { field: true }` | Compile-time type checking |
| `find()` + manual null check | `findFirstOrThrow()` | Throws `RecordNotFoundError` automatically |
| `find({ where, options: { limit: 1 } })` | `findFirst({ where })` | Cleaner API, returns `T \| null` |
| Manual bulk loops | `createMany()`, `updateMany()`, `deleteMany()` | Single query, returns `{ count }` |
| Manual label management | `setLabels()`, `labels` parameter | Built-in label add/remove/filter |

### What's the Same

- `new OGM({ typeDefs, driver, database })` -- same options; `typeDefs` must be an SDL string (upstream also took a `DocumentNode` or an array), and upstream's `resolvers`, `debug` and `validate` are not read
- `ogm.model('Name')` -- same API
- `model.find()`, `model.create()`, `model.update()`, `model.delete()`, `model.aggregate()` -- same `where`, `options`, `fulltext`, input and `selectionSet` parameters. `args` and `rootValue` are not supported ([strict item 34](#34-unknown-parameters-of-model--interfacemodel-methods-since-2190)), and `context` takes `{ transaction }`, `{ session }` or `{ executionContext: transaction }` (upstream's `executionContext` also took a driver or session)
- `selectionSet` -- fully supported
- `init()` -- still works (now a no-op since schema parsing is synchronous; upstream required it before the first query)
- `assertIndexesAndConstraints({ options: { create: true } })` -- creates the unique constraints and fulltext indexes. **Without `create` it does nothing**, while upstream checks that they exist and throws if one is missing

### `<relationship>Aggregate` selections (since 2.7.0)

`selectionSet`s written for `@neo4j/graphql-ogm` that select `postsAggregate { count node { … } edge { … } }` work unchanged: same arguments (`where`, `directed`), same aggregates per type, same `null` / `0` on an empty set, BigInt aggregates as strings. Before 2.7.0 grafeo-ogm left the field out of the result (2.6.3 warned, or threw under `strict: true`), so a count read through it came back `undefined`. Differences from upstream, all documented in [Relationship aggregate selections](#relationship-aggregate-selections):

- `DateTime` `min` / `max` come back in grafeo's ISO form for DateTime fields. Upstream reformatted them with an APOC call, which grafeo does not need.
- grafeo also accepts aggregates upstream did not generate: on union targets (`count` and `edge`), on relationships declared on an interface, and lexicographic `min` / `max` on ID and String fields.
- The `<relationship>Aggregate` where filters remain unsupported.

### What Changed (Under the Hood)

- grafeo-ogm compiles Cypher itself; `@neo4j/graphql-ogm` wraps `@neo4j/graphql` and runs each `Model` call as a GraphQL operation against its generated schema
- Relationship reads use **pattern comprehensions** (upstream uses a `CALL` subquery per relationship) -- one row per node, same results
- Type generation reads the SDL directly instead of running GraphQL Code Generator over the `@neo4j/graphql` schema

### Upgrading to 2.5.0 or later: `selectionSet` arguments

Before v2.5.0, `selectionSet` field arguments were parsed and **ignored**. Since v2.5.0 they take effect, and an argument the OGM cannot honour throws `OGMError` instead of being dropped. On connection fields, 2.5.0 to 2.6.x accepted only `where`: a carried-over `xConnection(sort: …)` (or `first`, `after`, …), which had never applied, now threw. The `model.selectionSet = …` setter parses its value at once, so a default selection set assigned in a constructor throws at **assignment** (often application startup), not on the first query, and unit tests that mock the model don't parse it.

Since v2.7.0 a connection `sort` is honoured (see [Nested Sorting](#nested-sorting)): it now sorts the edges, which it never did before 2.5.0. Remove it to keep the old, unsorted result. Any other unsupported connection argument still throws; the message names the typed `select` alternative.

### Deliberate divergence: `OR: []` matches nothing

This difference from `@neo4j/graphql-ogm` is intentional and holds in both modes (it is not a [strict mode](#strict-mode) item). `@neo4j/graphql-ogm` silently drops empty `OR` arrays from the WHERE clause, so `delete({ where: { OR: [] } })` compiles to an *unfiltered* `MATCH ... DETACH DELETE` — a full-label wipe. The realistic trigger is a dynamically built filter (`OR: ids.map((id) => ({ id }))`) receiving an empty list.

grafeo-ogm follows **Prisma semantics** instead: an `OR` with zero effective disjuncts compiles to `false` and matches **nothing** — at the top level, inside relationship quantifiers (`_SOME`/`_NONE`/...), in connection filters, and in nested `connect`/`disconnect` operations. `AND: []` still matches everything (the empty conjunction is true, also per Prisma). If you relied on `OR: []` behaving as "no filter", pass no `where` (or omit the `OR` key) instead.

When this happens at runtime, the compiler emits a `warn` through your configured `OGMConfig.logger`, so an accidentally empty filter shows up in your logs instead of failing silently.

---

## Comparisons

### grafeo-ogm vs. raw `neo4j-driver`

If you're writing Cypher strings by hand and concatenating user input, you have two problems: every query is unvalidated against your schema, and every query is a potential injection vector. grafeo-ogm gives you typed CRUD on top of the same driver — your existing `Driver` instance is what you pass to `new OGM(config)`. Raw Cypher is still available via `ogm.$queryRaw(...)` when you need it.

### grafeo-ogm vs. `@neo4j/graphql-ogm` (discontinued after v5)

grafeo-ogm keeps the same constructor shape, the same `model().find()` API and the same selection set strings. It compiles Cypher itself instead of wrapping `@neo4j/graphql`, and generates types from the SDL instead of through GraphQL Code Generator. The differences that matter are in the [table at the top](#why-grafeo-ogm) and the [Migration section](#migration-from-neo4jgraphql-ogm).

### grafeo-ogm vs. Prisma (for graph users)

Prisma does not support Neo4j ([supported databases](https://www.prisma.io/docs/orm/reference/supported-databases)). grafeo-ogm borrows Prisma's method names for Neo4j — `find`, `findFirst`, `findUnique`, `findFirstOrThrow`, `create`, `createMany`, `update`, `upsert`, `delete`, `deleteMany`, `count`, `aggregate` — and a Prisma-style typed `select`. Filters keep the `@neo4j/graphql` shape (`{ email_CONTAINS: 'foo' }`, not Prisma's `{ email: { contains: 'foo' } }`).

### grafeo-ogm vs. Cypher query builders

Pure query builders (e.g. `cypher-query-builder`) help you compose Cypher fragments but don't model your schema, don't generate types, and don't validate identifiers against your data model. grafeo-ogm builds the Cypher for you from a schema-aware API, so you write `User.find({ where: { email_CONTAINS: 'foo' } })` instead of stringifying clauses by hand.

### grafeo-ogm vs. neogma

[neogma](https://github.com/themetalfleece/neogma) is an OGM where you define models in code: TypeScript classes with decorators (`@Node`, `@Property`, `@Relationship`) or `ModelFactory` in plain JavaScript. grafeo-ogm is **schema-first**: you write your data model once in `.graphql`, and TypeScript types + runtime validation are generated from it. If you want to keep schema as the single source of truth shared with frontend GraphQL consumers, grafeo-ogm fits naturally.

---

## FAQ

### Is grafeo-ogm production-ready?

Yes. The library has over 4,000 unit tests covering compilers, mutations, fulltext, transactions, security, scalar type mapping, the CLI, and edge cases, plus opt-in **live suites** (`tests/integration/`, run with `NEO4J_URI` set) that execute every fix against a real Neo4j 5.26 and assert on database outcomes. It targets Neo4j 5.x and follows semver — see [CHANGELOG.md](CHANGELOG.md).

### Does grafeo-ogm work with Neo4j Aura?

Yes. grafeo-ogm uses the standard `neo4j-driver` package (`^5` or `^6`) — anywhere the official driver works, grafeo-ogm works. Aura, self-hosted Neo4j 5.x, Docker images, embedded — all supported. The generated Cypher is kept valid on **Neo4j 5.x**, including 5.26 LTS and Aura 5.27, which are stricter than 2025.x+ (for example, a `CALL` subquery may not directly follow a write clause); the live suites run against 5.26.

Optional server features:

| Feature | Needs |
|---|---|
| Nested `orderBy`, `selectionSet` `options.sort` and connection `sort` | APOC (`apoc.coll.sortMulti`) |
| `cloneSubgraph` / `deleteSubgraph` | APOC |
| `searchByVector` | Neo4j 5.11+ (vector indexes) |
| `searchByPhrase` | Neo4j 5.11+ with the GenAI plugin |
| Relationship `<rel>Aggregate` `sum` and `BigInt` aggregates, and a list-typed node `@cypher` field under a `read` policy (default mode) | Neo4j 5.9+ (type predicates, `x IS :: INTEGER`) |

Without APOC, a query or subgraph operation that needs it fails with an `OGMError` (`SubgraphOperationError` for the subgraph operations) that names the feature and links here, with the Neo4j error as `cause` (since 2.26.0; before, Neo4j's raw `Unknown function` / `There is no procedure` error).

### Do I need to know Cypher?

For most CRUD work, no. `find`, `create`, `update`, and the rest cover 95% of typical applications. For complex queries (custom scoring, multi-hop algorithms), use `@cypher` directives in your schema or `ogm.$queryRaw(...)` for ad-hoc Cypher. grafeo-ogm doesn't hide Cypher — it generates it transparently and you can log every query via `Executor.debug = true` (to the OGM's `logger.debug`, or to stderr when no `logger` is configured).

### Can I use grafeo-ogm with a GraphQL server (Apollo, Yoga, etc.)?

Yes — grafeo-ogm is GraphQL-SDL-driven, so the same `typeDefs` you pass to `new OGM(config)` can be used as your GraphQL schema. Resolvers call `ogm.model(...)` methods. There is no built-in resolver auto-generation (unlike `@neo4j/graphql`) — you write your own resolvers and call into the OGM, giving you full control over auth, validation, and business logic.

### How is grafeo-ogm different from `@neo4j/graphql`?

`@neo4j/graphql` generates a complete GraphQL API from your type definitions: an executable schema with its queries, mutations and resolvers, which you serve with a GraphQL server such as Apollo Server. grafeo-ogm generates no GraphQL API — you import it into any TypeScript app (Express, Fastify, Hono, NestJS, Next.js API routes, scripts, workers) and call typed methods. If you want to write your own API and business logic, choose grafeo-ogm. If you want a generated GraphQL API over Neo4j, choose `@neo4j/graphql`.

### Does it support transactions?

Yes — `ogm.$transaction(async (ctx) => { ... })` runs multiple operations atomically. Pass the `ctx` object as the `context` field of any model method's params — `Book.create({ input, context: ctx })` — to run it in the active transaction. It must go *inside* the params object: a second argument is ignored, and the call then runs outside the transaction and is not rolled back. See [Advanced Features → Transactions](#transactions).

### Does it support multi-database / multi-tenant Neo4j setups?

Yes — instantiate one OGM per database with `new OGM({ typeDefs, driver, database: 'tenant-a' })` (v2.4.8); every session the OGM opens then targets that database. Alternatively, open the session or transaction yourself (`driver.session({ database })`) and pass it via `{ context: { session } }` / `{ context: { transaction } }`. (Before v2.4.8 this answer claimed a per-query `database` option on `ExecutionContext`; there is none.) Multi-label nodes (`@node(labels: [...])`) handle a different multi-tenant pattern where tenants share a graph but have isolated label sets.

### What's the performance overhead vs. raw Cypher?

Negligible. grafeo-ogm compiles each query once per shape (selection sets are cached), then sends a parameterized Cypher string + params to the driver. There is no runtime ORM hydration layer in the hot path — results come back from `neo4j-driver`, are converted from Neo4j types (Integer, DateTime, Point), and are returned as plain JS objects.

### Is there a CLI / migration tool / studio?

There is a CLI — the `grafeo` binary ships with the package (`grafeo generate`, `grafeo db push`, `grafeo db seed`). See the [CLI](#cli) section. There is no studio. Data migrations are intentionally out of scope: `db push` syncs SDL-declared constraints and indexes only, never data. Neo4j's labels and properties are flexible enough that you typically migrate data via Cypher scripts (`MATCH (n:OldLabel) SET n:NewLabel REMOVE n:OldLabel`) which you can run via `ogm.$executeRaw(...)`.

### How do I report a bug or request a feature?

Open an issue on [GitHub](https://github.com/neomodular/grafeo-ogm/issues). For security issues, see [SECURITY.md](SECURITY.md).

---

## API Reference

### OGM

| Method | Description |
|---|---|
| `new OGM(config)` | Create an OGM instance with `{ typeDefs, driver, database?, logger?, features? }` |
| `model(name)` | Get a typed Model for a node type |
| `interfaceModel(name)` | Get a typed InterfaceModel for an interface type |
| `$queryRaw(cypher, params?)` | Execute a read query and return mapped results |
| `$executeRaw(cypher, params?)` | Execute a write operation and return affected counts |
| `$transaction(fn, options?)` | Execute operations in an atomic transaction; `options.metadata` is attached when it begins |
| `assertIndexesAndConstraints(options?)` | Create fulltext indexes and uniqueness constraints |
| `close()` | Clear caches and release references |

### Model

| Method | Returns | Description |
|---|---|---|
| `find(options?)` | `T[]` | Find all nodes matching filters |
| `findFirst(options?)` | `T \| null` | Find first matching node |
| `findUnique(options)` | `T \| null` | Find by unique identifier |
| `findFirstOrThrow(options?)` | `T` | Find first match or throw `RecordNotFoundError` |
| `findUniqueOrThrow(options)` | `T` | Find by unique identifier or throw |
| `create(options)` | `MutationResponse` | Create one or more nodes with optional relationships |
| `createMany(options)` | `{ count }` | Bulk create nodes |
| `update(options)` | `MutationResponse` | Update matched nodes with connect/disconnect |
| `updateMany(options)` | `{ count }` | Bulk update matched nodes |
| `delete(options)` | `DeleteInfo` | Delete matched nodes with optional cascade |
| `deleteMany(options)` | `{ count }` | Bulk delete matched nodes |
| `upsert(options)` | `T` | Create if not found, update if exists |
| `count(options?)` | `number` | Count matching nodes |
| `aggregate(options)` | `AggregateResult` | Aggregate values (min, max, avg, count) |
| `setLabels(options)` | `void` | Add or remove labels on matching nodes |
| `explainPolicies(options?)` | `PolicyExplanation<T>[]` | Per-clause `read` policy outcomes per candidate, including hidden nodes (policy-bound models only; see [Explaining policy decisions](#explaining-policy-decisions)) |

### InterfaceModel

| Method | Returns | Description |
|---|---|---|
| `find(options?)` | `T[]` | Find nodes across all implementing types |
| `findFirst(options?)` | `T \| null` | Find first match |
| `findUnique(options)` | `T \| null` | Find by unique identifier |
| `findFirstOrThrow(options?)` | `T` | Find first match or throw |
| `findUniqueOrThrow(options)` | `T` | Find by unique identifier or throw |
| `count(options?)` | `number` | Count matching nodes |
| `aggregate(options)` | `AggregateResult` | Aggregate across implementing types |

### generateTypes(options)

| Option | Type | Default | Description |
|---|---|---|---|
| `typeDefs` | `string` | *(required)* | Raw GraphQL schema string |
| `outFile` | `string` | *(required)* | Output file path |
| `config.packageName` | `string` | `'grafeo-ogm'` | Package name in generated imports |
| `config.stringMatchesFilter` | `boolean` | `true` | Enable `_MATCHES` operator |
| `config.formatOutput` | `boolean` | `true` | Format with Prettier |
| `config.prettierConfig` | `object` | — | Custom Prettier config |
| `config.header` | `string` | — | Custom header comment |

Returns `GenerateTypesResult`:

| Field | Type | Description |
|---|---|---|
| `outputPath` | `string` | Absolute path of the written file |
| `typeCount` | `number` | Number of exported types/interfaces/enums |
| `fileSize` | `number` | File size in bytes |
| `durationMs` | `number` | Generation duration in milliseconds |
| `warnings` | `GeneratorWarning[]` | Non-fatal warnings encountered |

For detailed usage examples, see the [`examples/`](./examples/) directory. Coding agents and LLM tools can start from [`llms.txt`](./llms.txt) (an index) or [`llms-full.txt`](./llms-full.txt) (a self-contained API reference).

---

## Contributing

Contributions are welcome. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

```bash
# Clone and install
git clone https://github.com/neomodular/grafeo-ogm.git
cd grafeo-ogm
pnpm install

# Run tests
pnpm test

# Lint and format
pnpm run lint
pnpm run format

# Build
pnpm run build
```

---

## License

[MIT](LICENSE)
