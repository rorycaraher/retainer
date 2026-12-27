# Retainer

A private, self-hosted, single-user notes and checklists app: Go + SQLite backend (`server/`), Svelte + TypeScript frontend (`web/`).

Verify changes the way CI does:
- Server: `cd server && go build ./... && go vet ./... && go test -race ./...`
- Web: `cd web && npm run check && npm run build`

Use the domain terms in [CONTEXT.md](CONTEXT.md) for code, UI and docs, and respect its _Avoid_ lists.

Read when relevant:
- [README.md](README.md): dev setup, architecture, environment variables, deployment
- [docs/adr/](docs/adr/): read before changing sync, storage, notifications, audio or mobile
- [IDEAS.md](IDEAS.md): deliberately out of scope for v1
