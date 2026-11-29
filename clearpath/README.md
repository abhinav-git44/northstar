# ClearPath

A mobile view that helps people in a debt settlement program understand their savings and payments.

This is a Product Manager take-home assignment: *Mobile Personal Finance Management for Debt Settlement*.

## What's here

| Path | What it is |
|---|---|
| [`proposal/ClearPath.pdf`](proposal/ClearPath.pdf) | The 8-page product proposal (the submission) |
| [`prototype/index.html`](prototype/index.html) | The working prototype. It is one self-contained page, so you can open it in any browser |
| `proposal/clearpath-source.html` | The HTML source the PDF is printed from |

**Live prototype:** https://claude.ai/artifact/4RsbhMmFK1U31xCRQgGFoB  
**On GitHub Pages:** https://abhinav-git44.github.io/northstar/clearpath/prototype/ (when Pages is enabled for this repo)

## The idea in one line

Show money by how certain it is:

- **available**
- **kept aside for a payment**
- **on its way**
- **not arrived yet**

Each payment is shown step by step, in a way that fits how it's paid (bank transfer, check or wire). Problems are explained in plain words, and every money movement has a record that is never overwritten.

## Trying the prototype

- **The phone** works like the real app: Home, Debts, Transactions, Documents and More, plus statements, budget, payment details and problem screens.
- **"What happens next?"** (left panel) plays what the bank or the team does. For example: a deposit arrives or bounces, a check is cashed, a payment fails, is slow, comes back or is re-sent. The app updates live.
- **"Behind the scenes"** (right panel) shows what support staff see: the balance maths, every record with its links, and the bank's message log.

## Example numbers (all made up)

| Line | Amount |
|---|---:|
| In the account | $5,240.00 |
| − On its way (Bluefield check, not cashed yet) | −$1,150.00 |
| − Kept for upcoming payments (Northway $620, Harbor $480, fee $185) | −$1,285.00 |
| **= Available for new settlements** | **$2,805.00** |
| Deposit on the way (not counted until it arrives) | +$410.00 |

All people, companies, amounts and IDs are made up for this assignment.

## Note on AI use

An AI assistant (Claude, by Anthropic) helped structure the proposal, simplify its wording, lay out the screens and build the prototype. No real personal, banking or customer data was used.
