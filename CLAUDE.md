# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The repository's agent instructions live in `AGENTS.md`, and the domain vocabulary lives in `CONTEXT.md`. Both are imported
here so that there is one source of truth. Update those files, not this one.

@AGENTS.md
@CONTEXT.md

## Notes Not Covered Above

- Use the terms in `CONTEXT.md` exactly. For example, a memo has an internal **Memo ID** and a public **Memo UID**, and a
  **Space** is not a tenant or a workspace. Each entry lists the words to avoid.
- A request goes `cmd/memos` → `server.NewServer` (`server/server.go`) → the transports under `server/`. The API in
  `server/api` serves both Connect RPC and gRPC-Gateway REST from the same service implementations. Interceptors and authz
  live in `connect_interceptors.go` and `authz.go`. The MCP server sends its tool calls through these same API routes.
- Request body size limits are set per procedure in `server/api/api.go`. A new procedure that carries file bytes needs an
  entry there.
- The store routes writes that must validate what they read through `runSerializable`, which owns the transaction and its
  retries. Drivers supply only the SQL that differs between databases. Read `store/doc.go` before you change a write path.
- Migrations use `store/migration/<driver>/YY.MM/NN__description.sql`, with the same `YY.MM/NN` for every driver. Store
  tests fail when the drivers disagree. Do not move the 0.31.8 baseline. See `store/migration/README.md`.
- To cut, promote, or check a release, use the release skill in `.agents/skills/release/SKILL.md`.
