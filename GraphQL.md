# GraphQL

**What is GraphQL?**

> A query language + runtime for APIs. Unlike REST (many endpoints), GraphQL exposes **one endpoint,** and the client specifies exactly what data it wants in the query. The server validates queries against a **schema** (a typed contract of queries, mutations, types, and fields).
> 

Why GraphQL has vulnerabilities?

- One endpoint = one place to test, but the schema behind it is huge.
- **Introspection** (built-in schema query feature) is great for devs, dangerous in prod — leaks the entire API structure.
- **Arguments** often fetch objects directly by ID → IDOR / broken access control.
- Flexible request formats (GET, form-encoded) → **CSRF**.
- Query batching / aliases → **brute force & rate-limit bypass**.

```go
┌─────────────────────────────────────────────────────────────┐
│                    GRAPHQL TESTING FLOW                      │
└─────────────────────────────────────────────────────────────┘

  [1] FIND ENDPOINT
        │  POST {"query":"query{__typename}"}
        │  to /graphql /api /api/graphql /graphql/api /graphql/graphql (+/v1)
        │  retry: GET · POST x-www-form-urlencoded
        ▼
  response contains {"data":{"__typename":"query"}} ? ──no──► keep probing
        │yes
        ▼
  [2] MAP SCHEMA
        │  probe: {"query":"{__schema{queryType{name}}}"}
        ▼
  introspection ON ? ──yes──► full introspection query ──► visualize (Voyager)
        │no
        ▼
  suggestions leak? ──yes──► Clairvoyance to rebuild schema
        │
        ▼
  [3] TEST ARGUMENTS  ──► IDOR / broken access control
        │                  (spot ID gaps → query directly)
        ▼
  [4] OTHER VECTORS  ──► CSRF (GET / form-encoded accepted)
                         batching & aliases (brute force / rate-limit bypass)
```
