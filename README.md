# RRA founder journal

[Русский](README.ru.md) · [简体中文](README.zh-CN.md)

I’m RRA. Here I tell the story of developing my own ERP, specialized workspaces, a marketplace, and AI agents. I manage the development and describe my contribution separately from the work of others.

I wanted to cover gaps in the warehouse, where manual controls were no longer enough. A solution built with GPT’s help began developing into an ERP. The [first entry](posts/001-why-my-own-erp.en.md) tells that story based on my recollections. The exact starting date has not been reconstructed; implementation is still underway. Separately documented development milestones follow below.

## Published entries

- [001 — Why I started building my own ERP](posts/001-why-my-own-erp.en.md) — published 6 October 2026 (Asia/Shanghai).
- [002 — Preparing a warehouse check before connecting real inventory records](posts/002-before-real-integration.en.md) — published 13 October 2026 (Asia/Shanghai).
- [003 — A catalog on screen and a request in the system: what lies between them?](posts/003-catalog-and-draft.en.md) — planned for 19 October 2026 (Asia/Shanghai).
- [004 — The system is installed. Has the workflow been accepted?](posts/004-installation-and-session-checks.en.md) — planned for 22 October 2026 (Asia/Shanghai).
- [005 — A closed pilot: what is known, and what still needs checking](posts/005-closed-pilot-and-report-limits.en.md) — planned for 25 October 2026 (Asia/Shanghai).
- [006 — An action history does not mean the supplier has been verified](posts/006-action-history-and-supplier-verification.en.md) — planned for 27 October 2026 (Asia/Shanghai).
- [007 — A clearer PDF refusal should preserve the check](posts/007-clear-pdf-refusal-and-validation.en.md) — planned for 31 October 2026 (Asia/Shanghai).
- [008 — The save is confirmed, but refresh failed: what should be repeated?](posts/008-confirmed-save-and-failed-refresh.en.md)
- [009 — The server has moved — can the team get back to work?](posts/009-first-server-move.en.md)
- [010 — Five AI roles: who assembles one article?](posts/010-five-roles-one-author.en.md)
- [011 — The file is stored. Can an employee use it?](posts/011-stored-file-connected-workflow.en.md) — planned for 16 November 2026 (Asia/Shanghai).
- [012 — One request, two entry points: who is responsible?](posts/012-one-intake-clear-owner.en.md) — planned for 4 December 2026 (Asia/Shanghai).
- [014 — The image file exists. Why does its path still matter?](posts/014-image-path-and-reader.en.md) — planned for 8 December 2026 (Asia/Shanghai).
- [015 — What can your teammate see in the article preview?](posts/015-article-preview-and-handoff.en.md)
- [013 — The content was ready. Publication was not.](posts/013-collected-versus-published.en.md) — planned for 6 December 2026 (Asia/Shanghai).

## Documented milestones

These are event dates in 2026, not journal publication dates. The chronology draws on saved reports and evidence. No fresh check of the operational services was performed for this journal; continuous operation between milestones has not been confirmed. The earliest milestone found does not establish when development began.

| Event date | What was confirmed and what remained open |
|---|---|
| 22 August | A local warehouse core package was assembled for testing with training data. It had no persistent storage or real integrations; physical acceptance was not confirmed. |
| 18 September | An audit of the marketplace prototype confirmed catalog elements and local scenarios. Full trading and an operational release had not yet been confirmed. |
| 20 September | One client prototype prepared local cargo and processing request drafts, saved only in the current session. Real integrations were not connected at this stage. |
| 25 September | The warehouse ERP received a server deployment with installation checks. Physical printing, scanning, and an end-to-end operational order remained open. |
| 27 September | The procurement workspace received a fix for session timing. Checks stopped treating expired access as a valid session; this change did not enable connections to the ERP or external services. |
| 28 September | The client workspace was deployed as a closed owner pilot. Real data sources, client permissions, and exchange with the ERP still required verification. |
| 29 September | According to a dated report, the logistics workspace received a domestic transport module with vehicles, drivers, and manual requests. Operation after sign-in and external connections remained a separate verification stage. |
| 29 September | Action history and built-in guidance were added to the procurement workspace. Importing information was kept separate from verifying a supplier, and an assistant’s action from an employee’s action. This release did not enable ERP or AI connections. |
| 2 October | The logistics workspace began showing the reason for a PDF preparation failure in the card. Unverified data continued to block the document. Acceptance of an operational trip remained open. |
| 4 October | Saved evidence confirms the server installation of warehouse ERP R46A. Receiving, 3D pallet placement, and loading modes were improved. Physical acceptance and real connections between workspaces remain open. |
| 4 October | Client release R6P5 received an updated interface and 2D/3D planner code as installed code in a closed owner pilot. Real catalogs, client permissions, and actual warehouse operations were not activated. |
| 4 October | A composition of marketplace modules passed bounded independent QA in an isolated environment. The main screens are not connected; user operation and full trading require separate acceptance. |

## What the journal will cover

I want to show the path from the problem and decision to the work, verified result, difficulties, and next step. Verified savings figures and testimonials are not yet available for the journal. Public material excludes closed source code and private business information.

Services around these systems are a future direction, rather than a ready commercial platform. Russian, English, and Chinese editions carry the same facts and limitations. Publication date: 6 October 2026 (Asia/Shanghai).

RRA
