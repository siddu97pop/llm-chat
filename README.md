# LLM Chat — superseded by Open WebUI

> **2026-12-01:** `chat.lexitools.tech` no longer serves this Next.js app. It now runs **[Open WebUI](https://github.com/open-webui/open-webui) v0.13.5** on the Mac mini, behind Cloudflare Access, logging in with **Authentik SSO**, chatting with **Qwen3.8 Flash-Next** via the `models.lexitools.tech` gateway. This repo keeps the legacy app source (rollback path: re-point the `chat` CNAME to `cname.vercel-dns.com`).

## Current deployment (chat.lexitools.tech)

- **Stack:** `chat/` in [`siddu97pop/mini-homelab`](https://github.com/siddu97pop/mini-homelab) — `ghcr.io/open-webui/open-webui:v0.13.5` on OrbStack, Traefik Host router (`chat.lexitools.tech`), external network `homelab`, volume `open-webui-data`. A sanitized copy lives in [`deployment/`](deployment/).
- **Login:** Cloudflare Access (`homelab-private` app) → **Authentik** OIDC. App-level SSO: OIDC client `open-webui` on `auth.lexitools.tech` (RS256, `homelab-oidc` keypair), auto-redirect on, password form hidden. Standing rule: every product we build logs in with Authentik.
- **Model:** connection `Qwen3.8 (Sid gateway)` → `https://models.lexitools.tech/v1` with a scoped `sk-…` gateway key (model `qwen3.8-flash-next-unsloth-ud-q4_k_xl`). The gateway runs on the MacBook — chat 502s while it sleeps.
- **Signups:** closed. Single admin account (merged with the Authentik identity by email).

Secrets (OIDC client secret, admin password, gateway key) live only on the Mac mini (`~/homelab/chat/`, `~/homelab/authentik/CLIENTS.txt`) — never in this repo.

## Legacy app (this repo's code)

Personal LLM chat interface — OpenRouter + Ollama, streaming, tok/s status bar. Next.js App Router, TypeScript, Tailwind. Was deployed to Vercel at `chat.lexitools.tech` until 2026-12-01.

```bash
npm install
npm run dev
```
