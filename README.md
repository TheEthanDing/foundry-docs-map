# Foundry Docs — Complexity Map

An interactive canvas graph of **Palantir Foundry's** entire public documentation, mapped by page length / complexity.

Every one of the ~4,380 pages under [`palantir.com/docs/foundry`](https://www.palantir.com/docs/foundry/) was crawled and measured by word count, then laid out as a force-directed graph:

- **Node size** = page length (word count)
- **Color** = product domain (148 doc sections bundled into ~10 domains)
- **Hierarchy** = Foundry → domain → section → pages, clustered into separated regions
- **Labels** = collision-aware, capped, and revealed progressively as you zoom
- **Click** any node to open the real doc

## Run locally

No dependencies — just Node.

```bash
npm start
# open http://localhost:8753
```

Or any static server, e.g. `python3 -m http.server 8753`.

## Files

| File | What |
|------|------|
| `index.html` | The whole app (uses [`force-graph`](https://github.com/vasturiano/force-graph) via CDN) |
| `data.json`  | Crawled page data: url, word count, char count, title |
| `server.js`  | Tiny zero-dependency static server (binds `$PORT` for deployment) |

## Data

`data.json` is a snapshot of the Foundry docs from June 2026. It is derived from Palantir's public sitemap; page text was measured, not copied.

---
🤖 Built with [Claude Code](https://claude.com/claude-code)
