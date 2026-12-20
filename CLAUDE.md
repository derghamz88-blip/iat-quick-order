# CLAUDE.md — iat-quick-order (IAT Quick Order)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Staff phone app (single `index.html` + `lists.json`, no build), GitHub Pages: derghamz88-blip.github.io/iat-quick-order/. In production since 2026-12-05. A copy lives on OneDrive `IAT_Quick_Order`. Live on merge.

## What it does
Staff type an order (customer, products, qty, notes) and the app sends it as a WhatsApp message to the order groups. The message text must stay in the exact format IAT Orders and wa_app parse.

## Data flow
Customer and product lists come from the office apps behind a PIN (never expose or log the PIN; never change the Odoo main name, only the reference). A typed name not in the list becomes "🆕 New customer" and the message customer line becomes "🆕 Name". Per-phone history is kept in localStorage keys `iatq_*`. UI rules from the user: small, ONE column, items one under another, small in-page drop-down, −/+ stepper, no auto keyboard; chicken packing goes in the ( ) note. Full data flow: private repo iat-hub, `docs/apps/phone-apps.md`.

## Rules (قواعد ثابتة)
- Before any change read `IAT_APPS_MAP.md` (OneDrive `IAT_backup\`) and open the latest real file; never rely on an old chat or memory. After a change, update its change log (سجل التعديلات) and tell Dergham where the new file goes.
- Never move or rename files in the map section 3 "الملفات اللي الشغل معتمد عليها" (production.xlsm, print stickers.xlsx, iat_learn.json, iat_learn_drop.json, names_book.json, products_book.json, signal files, IAT_archive/, IAT_tender_days/, Desktop date/print folders).
- Never commit, print or show `odoo_key.txt` or any key, password, PIN, token, `config.json`, WhatsApp link folder. Settings, state, books and logs stay out of git.
- Odoo: show Dergham any change before doing it. The Odoo MCP connector is read-only.
- Dubai time (UTC+4). Next Day orders/quotations arriving after ~10:00 Dubai belong to the NEXT production day; Tender goes to a later day too. Only Fresh can be same-day.
- Breast stays kg (never turn "kg breast" into trays/Breast 500).
- Cancelling in the quotations app (wa_app) removes it from quotations ONLY, never from IAT Orders. Cancels from WhatsApp X / reply / deleted message still sync.
- WhatsApp message formats (orders, date message, alerts, replies like "S05340 HABIB") must not change: bots and parsers depend on them.
- Driver names have one source: production.xlsm sheet DAta O4:O14.
- Reply to Dergham in Levantine Arabic; code and files in English.

## Workflow
Change = branch + pull request. Dergham approves the merge. Never push to main. PR body starts with the attribution lines required by the project.

## Keep this file current
Any PR that changes how this app works, a rule, a file location or a definition must update this file in the same PR, and add a one-line dated entry to "Recent changes" below. Keep it short: no keys, passwords, PINs or tokens, and no details that are already clear from the code.

A GitHub check (`CLAUDE.md check`, `.github/workflows/docs-check.yml`) fails a PR that changes code without also changing this file; docs-only PRs pass, and the label `no-docs-needed` skips it for a tiny fix.

After a merge, a GitHub Action (`.github/workflows/log-merged-pr.yml`) adds one `(auto-logged)` line (date, PR number, title) to "Recent changes" by itself when the PR did not touch this file; label `no-auto-log` skips it. It never replaces updating this file by hand when behaviour, a rule or a file location changes. Keep the list at most 25 lines (the Action trims older ones).

## Recent changes
- 2026-12-20: Added the auto-log Action (`log-merged-pr.yml`): after each merged PR it adds a line to this list.
- 2026-12-20: Added the CLAUDE.md check (GitHub Action) that fails PRs changing code without CLAUDE.md.
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
- 2026-12-20: Internal details (paths, backend names, PIN scheme) moved to the private iat-hub; this file keeps only generic text.
