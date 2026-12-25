<div align="center">

<img src="https://raw.githubusercontent.com/jaydb-cloud/jaydb/main/assets/logo.svg" alt="JayDB" width="220" />

**Ship apps with no backend at all.**

*Cache-accelerated document store backed by S3/R2 · Per-tenant OIDC PKCE login · Zero-dependency SDK · MCP server for AI agents*

[![Website](https://img.shields.io/badge/site-jaydb.com-133e87?style=flat-square)](https://jaydb.com)
[![Docs](https://img.shields.io/badge/docs-jaydb.com%2Fdocs-09214d?style=flat-square)](https://jaydb.com/docs/)
[![Live Demo](https://img.shields.io/badge/demo-Kanban-7ce8c8?style=flat-square&labelColor=09214d)](https://jaydb-cloud.github.io/jaydb-kanban-demo/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/jaydb-cloud/jaydb/blob/main/LICENSE)

</div>

---

For builders starting something new, **JayDB** removes the backend layer entirely: your app ships as static files, and JayDB handles both **per-user login (OIDC + PKCE)** and **document storage with optimistic concurrency (ETag CAS)** directly from the browser. **$0 while idle.**

### Repositories

| Repository | Description | Links |
| :--- | :--- | :--- |
| [**`jaydb`**](https://github.com/jaydb-cloud/jaydb) | Open-source (MIT) cache-accelerated Go document store backed by S3/R2/MinIO, singleflight read coalescing, ETag CAS, and SWIM gossip TCP mesh. | [Docs](https://jaydb.com/docs/) · [Discussions](https://github.com/jaydb-cloud/jaydb/discussions) |
| [**`jaydb-cloud-sdk`**](https://github.com/jaydb-cloud/jaydb-cloud-sdk) | Zero-dependency frontend SDK (`@jaydb/cloud`) for browser-direct OIDC PKCE auth, typed CAS operations, and stateless `TreeACL` share links. | [npm](https://www.npmjs.com/package/@jaydb/cloud) · [Playground](https://jaydb-cloud.github.io/jaydb-cloud-sdk/) |
| [**`jaydb-mcp`**](https://github.com/jaydb-cloud/jaydb-mcp) | Model Context Protocol server (`@jaydb/mcp`) giving Cursor, Claude Desktop, Cline, and Antigravity safe CAS document access. | [npm](https://www.npmjs.com/package/@jaydb/mcp) |
| [**`jaydb-kanban-demo`**](https://github.com/jaydb-cloud/jaydb-kanban-demo) | Real-time, multi-user Kanban board built with static HTML/JS and **zero backend servers** — open two windows side by side to watch it sync. | [Live Demo](https://jaydb-cloud.github.io/jaydb-kanban-demo/) |

### Try it in 30 seconds

- **Frontend apps:** `npm install @jaydb/cloud` (or native `<script type="module">` importmap — no bundler required)
- **AI assistants (MCP):** `npx -y @jaydb/mcp`
- **Go library / self-host:** `go get github.com/avivklas/jaydb` (built-in `memory` and `fs` drivers need zero Docker or cloud credentials)
- **Agents & LLMs:** single-fetch specs at [`jaydb.com/llms.txt`](https://jaydb.com/llms.txt) and [`jaydb.com/api.md`](https://jaydb.com/api.md)

### When NOT to use JayDB

We don't recommend JayDB for relational joins, multi-document transactions, ad-hoc analytical queries, full-text search, or a single hot key under heavy write contention. It is built for read-heavy access by key or prefix, where writes are frequent but rarely collide.

### Questions & Community

Have a question, benchmark, or showcase app? Join **[GitHub Discussions](https://github.com/jaydb-cloud/jaydb/discussions)** on `jaydb-cloud/jaydb`.
