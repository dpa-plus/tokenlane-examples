<p align="center">
  <a href="https://tokenlane.de/"><img src="https://raw.githubusercontent.com/dpa-plus/tokenlane-examples/main/.github/assets/tokenlane.png" width="100%" alt="Tokenlane workflow examples" /></a>
</p>

<p align="center">
  <a href="n8n/"><strong>n8n</strong></a> &nbsp;·&nbsp; <a href="openclaw/"><strong>OpenClaw</strong></a> &nbsp;·&nbsp; <a href="openclaw/de.md"><strong>OpenClaw auf Deutsch</strong></a> &nbsp;·&nbsp; <a href="https://tokenlane.de/docs"><strong>Tokenlane docs</strong></a>
</p>

Try a workflow with synthetic data and check its output before connecting a business system. Use a separate Tokenlane inference key with a spending limit for each integration.

## Pick an example

| Task | Start here | Expected result |
| --- | --- | --- |
| Extract totals from a PDF | [Invoice workflow](n8n/invoice.json) | Invoice `INV-2026-147` for `147.50 EUR` |
| Mask contact details and route a ticket | [Support workflow](n8n/redact.json) | Queue `access` with a review flag |
| Run a local agent turn | [OpenClaw setup](openclaw/) · [Deutsch](openclaw/de.md) | Release code `amber314` |

Both n8n workflows use built-in HTTP Request nodes and leave the final decision to a reviewer. Follow the [credential setup](n8n/#setup) before running them.

## Use a dedicated integration

| Tool | What you can do |
| --- | --- |
| [n8n](https://github.com/dpa-plus/n8n-nodes-tokenlane) | Connect an agent, search documents or check budgets with five Tokenlane nodes |
| [Dify](https://github.com/dpa-plus/dify-tokenlane) | Build a knowledge app with chat and embeddings |
| [Pi](https://github.com/dpa-plus/pi-provider) | Switch coding models and adjust routing per session |
| [Hermes Agent](https://github.com/dpa-plus/hermes-tokenlane) | Discover tool-capable models and choose a pinned version or alias |

## Before using customer data

Review the data each node sends, the local execution history and any connected tools. Model calls may incur charges. Keep secrets in the application’s credential store.

---

[Tokenlane](https://tokenlane.de/) · [API documentation](https://tokenlane.de/docs) · [Report an issue](https://github.com/dpa-plus/tokenlane-examples/issues)

Keep keys, prompts and customer data out of public issues.
