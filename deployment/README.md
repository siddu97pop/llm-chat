# Open WebUI deployment (chat.lexitools.tech)

Runs as the `chat/` stack of [mini-homelab](https://github.com/siddu97pop/mini-homelab) on the Mac mini (OrbStack Docker, Traefik on the `homelab` network, Cloudflare tunnel wildcard → Access gate).

```bash
cp .env.example .env   # fill from ~/homelab/authentik/CLIENTS.txt on the mini (client "open-webui")
docker compose --env-file .env up -d
```

- **SSO:** Authentik OIDC (`https://auth.lexitools.tech/application/o/open-webui/.well-known/openid-configuration`, redirect `https://chat.lexitools.tech/oauth/oidc/callback`). v0.13.5 keeps the SSO config in its DB (`ENABLE_OAUTH_PERSISTENT_CONFIG=true`); env seeds defaults only — after changing env, restart the container (`load_oauth_providers()` runs at startup).
- **Login UX:** `OAUTH_AUTO_REDIRECT=true` + `ui.enable_login_form=false` (Admin Settings → API writes it; needs a full AdminConfig round-trip) → cold visitors go straight to Authentik.
- **Gotchas:** Traefik 404s for ~30 s after every recreate (re-registration race); Cloudflare bot protection 403s `python-urllib` UAs against `auth.lexitools.tech` (httpx passes).
