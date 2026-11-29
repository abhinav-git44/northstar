# North Star: debt-settlement financial clarity (case study)

**Live prototype (public):** https://claude.ai/artifact/PNeMii7tFj7KTfcudQ7V6N  
**Mirror on GitHub Pages:** https://abhinav-git44.github.io/northstar/ (once Pages is enabled)  
**Repository:** https://github.com/abhinav-git44/northstar
**Submission PDF:** `NorthStar_Product_Strategy_and_Design.pdf` (19 pages, 16:9)

> **New: ClearPath (8-page version of this assignment).** See the [`clearpath/`](clearpath/) folder for the 8-page proposal PDF and a working prototype. On GitHub Pages the prototype is at https://abhinav-git44.github.io/northstar/clearpath/prototype/

## Product overview
North Star is a customer-facing web app (mobile-first) for people enrolled in a US debt-settlement program. It shows where their money stands (available, reserved, pending), how their plan is progressing, and what to do when a payment goes wrong.

## Problem
Customers make monthly ACH contributions into a dedicated program account. They can't easily tell cleared from pending from committed money. Their bank app shows a debit days before it is safe to count. Failures arrive as generic errors with no next step. The result is anxiety, duplicate payments, support calls and missed contributions that stall settlements.

## Solution
- **Balance model:** Available = ledger posted balance − reserved. Pending is never counted and is drawn outside the balance bar.
- **8 customer states** (Scheduled, Processing, Taking longer, Completed, Couldn't complete, Returned, Reversed, Cancelled), mapped from backend and ACH events.
- **Five questions on every payment:** what happened, what it means, the effect on my money, what's next, and whether I need to act.
- **Recovery by reason:** R01 make-up with a date picker; R02–R04 add a new account; pre-send failure re-verify; reversal (R10) retry blocked plus a specialist.
- **Context-aware escalation:** support requests carry the transaction, status and code.

## Key features (prototype)
Dashboard · My plan (debts, reconciliation, rights) · Activity with filters · Transaction detail with timeline · 3-step contribution flow (validation, business-day dates, authorization, duplicate warning, idempotent submit) · Add bank account (routing checksum) · Failed, returned, delayed and reversed recovery screens · Support request with status · Help with FAQ and requests · Responsive layout (bottom tabs under 900px) · Light and dark themes.

## Design decisions
See "Rationale and limitations" in the PDF. In short: the conservative number leads, states stay few and plain, every problem ends in a button, tones are calm rather than alarm red, and the ledger is the only source of numbers.

## Architecture (prototype)
A single self-contained HTML file in vanilla JavaScript. Package installs weren't available in the build environment, so the React/Vite stack was swapped for plain JavaScript; the screens and logic are framework-agnostic.
- `history()` and `novTx()` build a **simulated ledger** of transactions.
- `bal()` derives balances **only from posted entries**: completed contributions (+), settlement payments, fees and adjustments (−). Pending is summed separately.
- `explain()` holds the five-question copy for every state.
- Hash routes (`#home`, `#plan`, `#activity`, `#payments`, `#help`, `#contribute`, `#tx-<id>`, `#fix-<id>`, `#support-<id>`, `#addbank`) let alerts deep-link.
- Submissions carry an idempotency key; a duplicate key never creates a second contribution.

In production, balances would come from the ledger API and statuses from the processor's event stream. See the "Non-functional requirements and data model" page of the PDF.

## Demo instructions
1. Open the prototype and click **Demo controls** (bottom right).
2. Pick a scenario: Processing (default), Completed, Delayed, Couldn't complete, Returned (R01), Returned (R02), or Reversed after completion (R10).
3. Follow the Home alert into the recovery flow. For example, in R01 choose **Make it up** and complete the contribution, and the alert changes to "made up". In R02, add an account with routing `011000015` (any 4–17 digit account number).
4. Tick **Drop the connection on the next submit** to see duplicate-safe recovery.
5. Make a $410 contribution dated within 6 days of the in-flight one to see the duplicate warning.

Illustrative balances: account $2,978.00 = available $1,738.00 + reserved $1,240.00, pending $410.00. Completed → available $2,148.00. Reversed → available $1,328.00.

## Known limitations
- All data, people, creditors and banks are simulated; no real ACH.
- No customer research has been conducted; personas and metrics targets are hypotheses.
- Timings, limits ($25–$5,000), SLAs and cut-offs are placeholders pending partner, ops and compliance confirmation.
- The Inter font loads from Google Fonts and falls back to the system font if blocked.

## Future roadmap
Phase 0 discovery and validation → Phase 1 MVP (above) → Phase 2: self-serve schedule changes, funding forecast, notification tuning → Phase 3 (evidence-gated): in-app settlement approval, withdrawal requests, payday-aligned dates, native apps.
