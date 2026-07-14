# tg-commerce-bot

Telegram-first commerce system: sales bot + payment processing + automatic provisioning + support handoff, for a subscription product with thousands of customers. **Source is closed**; this is an architecture write-up.

## What it does

- Full purchase funnel inside Telegram: tariff selection → payment → instant key provisioning → web cabinet auto-creation.
- Renewals that actually renew: expired subscriptions extend the **existing** account (keeping devices and history) instead of silently creating a new one — a whole class of "my devices disappeared" tickets eliminated.
- Per-tariff device slots enforced against the control plane, with never-lower HWID guard on renewal (parses the panel's error response to avoid clobbering slots the user already consumed).
- Ops tooling in the same bot: revenue/tariff stats from purchase logs, device-count inference by price, outreach campaigns to inactive users (Telegram via SOCKS5 + transactional email).
- Fleet of 48 redirect bots funneling traffic into the main bot (single-instance guard, 409-safe).

## Engineering notes

- **Idempotency first**: payment webhooks are deduplicated (finally-guaranteed cleanup), balance-renewal and GB-purchase flows share one dedup layer — double-charge class of bugs closed after an audit of 16 issues.
- **State without a heavy DB**: hot data in JSON stores with file-lock discipline; survived a MySQL rollback incident with a documented recovery path (rebuilt affected purchases from independent payment stats).
- **Email deliverability is a feature**: typo-guard on user emails at three entry points, SMTP relay with provider quirks handled (silent daily-limit drops, one inbox provider blackholing an entire IP range — detected and worked around).

## Stack

Python, aiogram 3, payment provider API, FastAPI (web cabinet backend), WordPress bridge, systemd.

