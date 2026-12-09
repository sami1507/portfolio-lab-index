# Projects

| # | Started | Project | Idea | Stack | Repository | Visibility | Status | Last check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-30 | **Turs · تُرس** | Fault, downtime and spare-parts tracking for small production lines, in Arabic and English. Distinguishing feature: a shift handover sheet generated from the data. | A · web — React 19 + TypeScript, Node.js 22 + Express 5, PostgreSQL 16 | [sami1507/turs-maintenance-tracker](https://github.com/sami1507/turs-maintenance-tracker) | Public | **Complete** — built 30 Nov, uploaded 3 Dec | 2026-12-03 — GitHub Actions green (run 47036232276): format, lint, types, 41 API + 28 web tests, build, migrate + seed, smoke. Locally also: clean-clone run, browser journey 21/21, axe 0 violations. Not deployed. |
| 2 | 2026-12-03 | **Mawqid — order & loyalty platform** | Ordering, live tracking and loyalty for a restaurant, café or drinks shop: customer PWA (Arabic RTL / English), cashier, kitchen and manager screens, public number screen, developer console with an isolated sandbox. Built from the owner's own detailed brief. | Web — Next.js 16 + TypeScript + React 19, PostgreSQL 16 with row-level security, Server-Sent Events | [sami1507/order-loyalty-platform](https://github.com/sami1507/order-loyalty-platform) | Public | **In progress** — core journey built and verified (57 tests, 56-check browser journey); menu editor (PR #1), shop settings (PR #2), staff accounts (PR #3) and shop identity (PR #4) await review; Web Push, payment simulator, logo / colours remain | green on `main` (run 47169320707) and on the four open pull requests (runs 47859635537, 47904625167, 48342802966, 48348509172) |

## Notes

- Dates are in Asia/Jerusalem.
- "Last check" lists only checks that were actually run; anything not verified is recorded in each project's own `PROGRESS.md`.
- Project 2 follows a brief supplied by the owner and takes the slot the rotation had reserved for Android; the rotation resumes with Android once project 2 is complete.
