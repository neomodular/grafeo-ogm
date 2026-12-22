---
title: "The driver-6 migration guide is titled after the real npm error, because passive posts brought no visitors"
author: Ale
date: 2026-12-22
branch: main
cost: { minutes: 17, tokens: 47474 }
id: l-05012440
scope: repo
status: active
src: agent
touches:
  - README.md
  - docs/migrate-from-neo4j-graphql-ogm.md
  - llms.txt
  - scripts/docs/typecheck-examples.mjs
---

## Decided
The migration guide for people stuck on the old Neo4j OGM is titled with the exact npm error they paste into a search engine, not a product pitch. Every error quoted in it was reproduced with npm dry-runs first.

## Tried and ruled out
A forum post, a comment on the closed upstream request for a 6.x OGM, and the Context7 listing. After 3–5 weeks they had brought no measurable visitors: GitHub saw 4 unique visitors in 14 days, and the only referrer was github.com. The npm weekly peaks in December were single burst days, not new users.

## Watch out
Installing @neo4j/graphql 6 next to the old OGM does NOT fail: the OGM pulls in its own @neo4j/graphql 5.x, so you get two copies. Don't claim an error there. Only the driver-6 peer conflict (ERESOLVE) and asking for OGM 6 (ETARGET) fail.
Before calling a week of npm downloads a lift, check the daily range.

In the code:
- docs/migrate-from-neo4j-graphql-ogm.md, linked from the README Migration section and llms.txt
- scripts/docs/typecheck-examples.mjs DEFAULT_FILES now includes the guide
- Reproduce: npm install --dry-run @neo4j/graphql-ogm neo4j-driver@6 (ERESOLVE, peer neo4j-driver@"^5.8.0"); npm install --dry-run @neo4j/graphql-ogm@6 (ETARGET)
- Daily downloads: https://api.npmjs.org/downloads/range/<from>:<to>/grafeo-ogm
