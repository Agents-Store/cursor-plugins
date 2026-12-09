# social-ops (Cursor plugin)

Organic social posting for a product through a self-hosted Postiz: brand voice from the product's site and code, a monthly plan, weekly drafts kept as files, one approval per brand and week, then a batch scheduled to Facebook and Instagram (X and LinkedIn later). Every publish waits for a person: the week is sent only with the approval code of the texts the person read, a run without a person cannot post, and a guard hook refuses Postiz MCP writes and asks about other Postiz calls. Health check of channels and stuck posts.

## Install

Drop this directory into `~/.cursor/plugins/local/`, or publish via [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).

## MCP servers

Required environment variables (set in your shell or Cursor MCP env):

- `POSTIZ_API_KEY`
- `POSTIZ_URL`

## Source

Auto-generated from the canonical Claude Code plugin. Do not edit directly.

Canonical: https://github.com/agents-store/claude-public-plugins