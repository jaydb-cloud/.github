<p align="center">
  <a href="https://jaydb.com">
    <img src="https://raw.githubusercontent.com/jaydb-cloud/.github/main/assets/hero.svg" alt="jaydb — Ship apps with no backend at all. Static files on a CDN; jaydb is the login and the database, reached straight from the browser." width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://app.jaydb.com/"><img src="https://img.shields.io/badge/start%20free-app.jaydb.com-7ce8c8?style=flat-square&labelColor=09214d" alt="Start free" /></a>
  <a href="https://jaydb.com"><img src="https://img.shields.io/badge/site-jaydb.com-133e87?style=flat-square&labelColor=09214d" alt="Website" /></a>
  <a href="https://jaydb.com/docs/"><img src="https://img.shields.io/badge/docs-jaydb.com%2Fdocs-133e87?style=flat-square&labelColor=09214d" alt="Docs" /></a>
  <a href="https://jaydb-cloud.github.io/jaydb-kanban-demo/"><img src="https://img.shields.io/badge/demo-Kanban-7ce8c8?style=flat-square&labelColor=09214d" alt="Live Kanban Demo" /></a>
  <a href="https://github.com/jaydb-cloud/jaydb/discussions"><img src="https://img.shields.io/badge/community-Discussions-133e87?style=flat-square&labelColor=09214d" alt="Discussions" /></a>
  <a href="https://github.com/jaydb-cloud/jaydb/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-7ce8c8?style=flat-square&labelColor=09214d" alt="License: MIT" /></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/jaydb-cloud/.github/main/assets/trust-strip.svg" alt="0 servers to run, patch, or scale. Real login with per-tenant OIDC and PKCE. $0 cost while idle. MIT license, 100% open source." width="100%" />
</p>

---

### Repositories

| Repository | Description | Links |
| :--- | :--- | :--- |
| [**`jaydb`**](https://github.com/jaydb-cloud/jaydb) | Open-source (MIT) cache-accelerated Go document store backed by S3/R2/MinIO, singleflight read coalescing, ETag CAS, and SWIM gossip TCP mesh. | [Docs](https://jaydb.com/docs/) · [Discussions](https://github.com/jaydb-cloud/jaydb/discussions) |
| [**`jaydb-cloud-sdk`**](https://github.com/jaydb-cloud/jaydb-cloud-sdk) | Zero-dependency frontend SDK (`@jaydb/cloud`) for browser-direct OIDC PKCE auth, typed CAS operations, and stateless `TreeACL` share links. | [npm](https://www.npmjs.com/package/@jaydb/cloud) · [Playground](https://jaydb-cloud.github.io/jaydb-cloud-sdk/) |
| [**`jaydb-mcp`**](https://github.com/jaydb-cloud/jaydb-mcp) | Model Context Protocol server (`@jaydb/mcp`) giving Cursor, Claude Desktop, Cline, and Antigravity safe CAS document access. | [npm](https://www.npmjs.com/package/@jaydb/mcp) |
| [**`jaydb-kanban-demo`**](https://github.com/jaydb-cloud/jaydb-kanban-demo) | Real-time, multi-user Kanban board built with static HTML/JS and **zero backend servers** — open two windows side by side to watch it sync. | [Live Demo](https://jaydb-cloud.github.io/jaydb-kanban-demo/) |

---

<p align="center">
  <img src="https://raw.githubusercontent.com/jaydb-cloud/.github/main/assets/delete-ledger.svg" alt="Delete the backend. Keep the app. Remove auth service, session store, API server, ORM, connection pool, and server deploy pipeline; ship index.html, app.js, and styles.css." width="100%" />
</p>

---

### Try it in 30 seconds

**Browser sign-in + direct read/write (`@jaydb/cloud`):**

```js
import { Auth, JayDB } from '@jaydb/cloud';

const auth = new Auth({
  tenant: 'acme',
  clientId: 'app_kanban',
  scopes: ['openid', 'profile', 'email', 'read:boards/*', 'write:boards/*'],
});

// 1. On callback (?code=...), exchanges it for the user's token and cleans the URL.
await auth.handleCallback();
if (!auth.isSignedIn()) await auth.signIn();

// 2. Talk to the database directly as that user.
const db = new JayDB({ tenant: 'acme', namespace: 'main', auth });
const board = await db.get('boards/demo');
```

- **Frontend apps:** `npm install @jaydb/cloud` (or native `<script type="module">` importmap — no bundler required)
- **AI assistants (MCP):** `npx -y @jaydb/mcp`
- **Go library / self-host:** `go get github.com/avivklas/jaydb` (built-in `memory` and `fs` drivers need zero Docker or cloud credentials)
- **Agents & LLMs:** single-fetch specs at [`jaydb.com/llms.txt`](https://jaydb.com/llms.txt) and [`jaydb.com/api.md`](https://jaydb.com/api.md)

---

> [!NOTE]
> **When NOT to use JayDB:** We don't recommend JayDB for relational joins, multi-document transactions, ad-hoc analytical queries, full-text search, or a single hot key under heavy write contention. It is built for read-heavy access by key or prefix, where writes are frequent but rarely collide.

### Questions & Community

Have a question, benchmark, or showcase app? Join **[GitHub Discussions](https://github.com/jaydb-cloud/jaydb/discussions)** on `jaydb-cloud/jaydb`, read the **[Blog](https://jaydb.com/blog/)**, or check **[Status](https://jaydb.com/status/)**.

<p align="center">
  <a href="https://jaydb.com">
    <img src="https://raw.githubusercontent.com/jaydb-cloud/.github/main/assets/footer-banner.svg" alt="jaydb — Built on the open-source jaydb engine. MIT licensed — self-host the same engine. jaydb.com · © 2026" width="100%" />
  </a>
</p>
