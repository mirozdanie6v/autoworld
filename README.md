![autoworld — VIIVERSION engineering portfolio](https://raw.githubusercontent.com/mirozdanie6v/viiversion/refs/heads/main/docs/assets/autoworld-cover.svg)

# AutoWorld Georgia

**Commercial client project** — Telegram-native vehicle catalog and enquiry workflows, with a Node.js backend and cloud persistence.

[Open application](https://awgcars.ru/) · [Engineering portfolio](https://github.com/mirozdanie6v/viiversion) · [Engineering standards](https://github.com/mirozdanie6v/viiversion/blob/main/docs/engineering-handbook.md)

<p><a href="https://awgcars.ru/"><img src="https://raw.githubusercontent.com/mirozdanie6v/viiversion/refs/heads/viiversion/site_assets/cases/autoworld-georgia.svg" width="680" alt="Illustrated Telegram channel, bot and application flow (not a screenshot)"></a></p>

*Illustrated product flow, not a screenshot.*

## Recorded walkthrough

[![Recorded autoworld interface](https://raw.githubusercontent.com/mirozdanie6v/viiversion/main/docs/assets/demos/autoworld.webp)](https://github.com/mirozdanie6v/viiversion/blob/main/docs/assets/demos/autoworld.gif)

[Open the short animation](https://github.com/mirozdanie6v/viiversion/blob/main/docs/assets/demos/autoworld.gif) · [Scenario and recording notes](https://github.com/mirozdanie6v/viiversion/tree/main/docs/assets/demos)

Recorded from the public interface on 2026-11-30 (Asia/Bangkok). This browsing walkthrough stops before submitting customer data, bookings or payments. The static preview keeps animation downloads optional.

## System overview

<img src="https://raw.githubusercontent.com/mirozdanie6v/viiversion/main/docs/assets/architecture/autoworld.png?v=20261130.2" width="744" alt="autoworld system overview">

[Editable Mermaid source](https://github.com/mirozdanie6v/viiversion/blob/main/docs/assets/architecture/autoworld.mmd)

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

## Local build and runtime

Use Node.js 22 or newer. `npm run check` uses the POSIX `rm` command; run the full check in Linux/WSL or another POSIX shell. For a Windows-native build, use `node scripts/build-autoworld.mjs` after installing dependencies.

```bash
npm ci
npm run build
npm run start:yandex
```

The service listens on `PORT` (default 8080) and serves `dist/`. Data-backed routes require `YDB_CONNECTION_STRING` and authorized Yandex credentials. `AUTO_SALE_API_KEY` protects configured service access; `AUTO_SALE_MEDIA_BUCKET` configures object storage. Telegram and VK integrations need their own approved server-side credentials. Keep values outside Git and do not enable public demo writes against client data. See [Yandex migration notes](YANDEX_MIGRATION.md) and the runtime modules in `server/` for provider-specific configuration.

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


<!-- viiversion-case-library -->
## Portfolio case

[Product purpose, user journey and engineering evidence](https://github.com/mirozdanie6v/viiversion/blob/main/docs/cases/autoworld.md) · [All VIIVERSION cases](https://github.com/mirozdanie6v/viiversion/blob/main/docs/cases/README.md)
