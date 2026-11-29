![autoworld — VIIVERSION engineering portfolio](https://raw.githubusercontent.com/mirozdanie6v/viiversion/refs/heads/main/docs/assets/autoworld-cover.svg)

# AutoWorld Georgia

**Commercial client project** — Telegram-native vehicle catalog and enquiry workflows, with a Node.js backend and cloud persistence.

[Open application](https://awgcars.ru/) · [Engineering portfolio](https://github.com/mirozdanie6v/viiversion) · [Engineering standards](https://github.com/mirozdanie6v/viiversion/blob/main/docs/engineering-handbook.md)

<p><a href="https://awgcars.ru/"><img src="https://raw.githubusercontent.com/mirozdanie6v/viiversion/refs/heads/viiversion/site_assets/cases/autoworld-georgia.svg" width="680" alt="Illustrated Telegram channel, bot and application flow (not a screenshot)"></a></p>

*Illustrated product flow, not a screenshot.*

## System overview

```mermaid
flowchart LR
  A[Telegram / browser] --> B[Mini App]
  B --> C[Node.js backend]
  C --> D[YDB]
  C --> E[Object storage]
  F[Telegram bot / webhook] --> C
```

**Local verification:** `npm ci` · `npm run check`

[Workflow history](https://github.com/mirozdanie6v/autoworld/actions) · [Security contact](https://github.com/mirozdanie6v/viiversion/blob/main/SECURITY.md)

---

Canonical source repository for the AutoWorld Georgia Telegram Mini App and Yandex Cloud backend.

## Runtime
- Frontend: static Mini App in `public/`
- Backend: Node.js service in `server/`
- Persistence: YDB Serverless
- Media: Yandex Object Storage
- Telegram: bot/webhook integration plus optional relay
- Deployment: Yandex Serverless Containers
- Legacy compatibility: `wrangler.jsonc` preserves the former Cloudflare/D1 worker contract for regression tests; it is not the canonical production runtime.

## Access
Administrative access is restricted by application configuration. Review the authorization policy before deployment.

## Verification
Run:
```bash
npm ci
npm run check
```

## Migration provenance
Initial isolated snapshot was migrated from
`mirozdanie6v/uniq-smart-rent`,
branch `autosale/post-delete-cleanup`,
commit `f9c87829591ff97d4f5e4223c875a96a7329a51a`.

The old mixed repository is a historical source only for AutoWorld after cutover.
