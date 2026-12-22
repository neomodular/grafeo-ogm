# Fix `peer neo4j-driver@"^5.8.0" from @neo4j/graphql-ogm`: using the OGM on neo4j-driver 6

If you landed here from one of the errors below, here is the short version. `@neo4j/graphql-ogm` was removed from `@neo4j/graphql` 6.0.0, and its 5.x line only accepts `neo4j-driver` 5. You can stay on driver 5, or switch to [grafeo-ogm](https://github.com/neomodular/grafeo-ogm), which keeps the same `OGM` / `Model` API and supports `neo4j-driver` 5 **and** 6.

> grafeo-ogm is an independent project. It is not affiliated with or endorsed by Neo4j.

## The errors

Installing the OGM next to `neo4j-driver` 6:

```text
$ npm install @neo4j/graphql-ogm neo4j-driver@6
npm error code ERESOLVE
npm error ERESOLVE unable to resolve dependency tree
npm error
npm error Found: neo4j-driver@6.3.2
npm error node_modules/neo4j-driver
npm error   neo4j-driver@"6" from the root project
npm error
npm error Could not resolve dependency:
npm error peer neo4j-driver@"^5.8.0" from @neo4j/graphql-ogm@5.11.4
npm error node_modules/@neo4j/graphql-ogm
npm error   @neo4j/graphql-ogm@"5.11.4" from the root project
npm error
npm error Fix the upstream dependency conflict, or retry this command with --force or --legacy-peer-deps to accept an incorrect (and potentially broken) dependency resolution.
```

Looking for a 6.x OGM to match `@neo4j/graphql` 6:

```text
$ npm install @neo4j/graphql-ogm@6
npm error code ETARGET
npm error notarget No matching version found for @neo4j/graphql-ogm@6.
```

(Output from npm 11, December 2026. The version numbers in your output may differ.)

## Why it happens

- `@neo4j/graphql` 6.0.0 removed the OGM. No `@neo4j/graphql-ogm` 6.x exists, and the upstream request for one ([neo4j/graphql#5756](https://github.com/neo4j/graphql/issues/5756)) was closed as "not planned".
- The 5.x LTS line still ships (`latest` 5.11.4, `lts` 5.12.18 at the time of writing). It declares `peerDependencies: { "neo4j-driver": "^5.8.0" }`, so npm refuses `neo4j-driver` 6.
- Installing `@neo4j/graphql@6` next to the OGM does **not** fail: the OGM depends on its own `@neo4j/graphql` 5.x. You end up with two copies, and the OGM keeps running on 5.x.

Check what you have:

```bash
npm view @neo4j/graphql-ogm peerDependencies
npm ls neo4j-driver @neo4j/graphql
```

## Your options

| Option | When it fits | Cost |
|---|---|---|
| Stay on `@neo4j/graphql-ogm` 5.x + `neo4j-driver` 5 | You don't need driver 6 yet | None today. You stay on a line whose driver peer range is capped at 5 |
| `--legacy-peer-deps` / `--force` | Not recommended | npm's own words: "an incorrect (and potentially broken) dependency resolution". The OGM declares that it does not support driver 6 |
| Switch to grafeo-ogm | You want driver 6, or an OGM that is still developed | A dependency and import change, regenerated types, then a review of the [differences](#before-you-ship-check-these-differences) |

## Switch to grafeo-ogm

grafeo-ogm's peer range is `neo4j-driver: ^5.0.0 || ^6.0.0`, and CI runs every test, including the live Neo4j 5.26 suites, on both drivers.

### 1. Replace the dependency

```bash
npm uninstall @neo4j/graphql-ogm
npm install grafeo-ogm neo4j-driver@6 graphql
```

### 2. Change the import

```diff
- import { OGM } from '@neo4j/graphql-ogm';
+ import { OGM } from 'grafeo-ogm';
```

Constructing the OGM and querying a model look the same:

```ts
import neo4j from 'neo4j-driver';
import { OGM } from 'grafeo-ogm';
import type { ModelMap } from './grafeo.generated';

const driver = neo4j.driver(
  'bolt://localhost:7687',
  neo4j.auth.basic('neo4j', 'password'),
);
const ogm = new OGM<ModelMap>({ typeDefs, driver });

const Book = ogm.model('Book');
const books = await Book.find({
  where: { title_CONTAINS: 'Graph' },
  selectionSet: '{ id title }',
});
```

`typeDefs` is your SDL as a **string**. The upstream OGM also took a `DocumentNode` or an array.

### 3. Regenerate your types

The upstream `generate({ ogm, outFile })` runs GraphQL Code Generator over the `@neo4j/graphql` schema. grafeo-ogm reads the SDL directly:

```bash
npx grafeo generate
```

or call `generateTypes({ typeDefs, outFile })` from a script. Neither one connects to Neo4j. Fix whatever no longer compiles. See [Type Generation](../README.md#type-generation) and [CLI](../README.md#cli).

### 4. Run your tests against a real database

Point your test suite at a throwaway Neo4j and run it before you deploy. Then go through the list below.

## Before you ship: check these differences

The API is the same, but a few behaviours differ on purpose. The full list is in the README's [Migration section](../README.md#migration-from-neo4jgraphql-ogm). These are the ones that change results:

- **`OR: []` matches nothing.** Upstream drops an empty `OR`, so `delete({ where: { OR: [] } })` deletes every node of that label. grafeo-ogm matches nothing, as Prisma does. Watch for filters built from a list that can be empty (`OR: ids.map((id) => ({ id }))`). [Details](../README.md#deliberate-divergence-or--matches-nothing).
- **`assertIndexesAndConstraints()` without `create: true` does nothing.** Upstream checks that the constraints and indexes exist and throws if one is missing. [Details](../README.md#whats-the-same).
- **`context`** takes `{ transaction }`, `{ session }` or `{ executionContext: transaction }`. Upstream's `executionContext` also took a driver or a session. `args` and `rootValue` are not supported.
- **Nested operation order in `update`** differs from upstream. `strict: true` uses upstream's order. [Details](../README.md#19-op-order-in-update-since-290).
- **Strict mode.** In 2.x, several upstream-incompatible inputs warn instead of throwing. Turn on `strict: true` while you migrate to surface them. [Strict mode](../README.md#strict-mode).

Then, at your own pace: typed `select` instead of `selectionSet` strings, `findFirst` / `findUniqueOrThrow`, `createMany` / `updateMany` / `deleteMany`, and node-level security policies. All of these are optional.

## Help

Open an [issue](https://github.com/neomodular/grafeo-ogm/issues) with the error and your `npm ls neo4j-driver @neo4j/graphql` output.
