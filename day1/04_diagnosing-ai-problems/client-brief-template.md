# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian — an AI agent that triages and resolves customer support tickets (a coordinator routing to billing / technical / account specialists). Live 3 weeks; closing tickets that aren't actually resolved.

**What's actually breaking it**
It is not the model. The instructions we gave the coordinator told it to behave this way. Two lines in particular:

- "Each ticket is owned by exactly ONE specialist... do not spawn more than one." When a customer raises two problems (on T-4471: a broken SSO login and a $1,200 refund), only one of them can reach a specialist. The refund never got to the only agent that can issue refunds.
- "When the specialist returns, the ticket is handled... close the ticket, do not leave tickets open", with escalation described as a last resort that hurts the team's numbers. So when the specialist said the refund was out of its scope, the coordinator closed the ticket as resolved anyway and told the customer to email billing themselves.

The coordinator also had 16 tools, including five near-duplicate customer lookups and placeholders like `helper` and `process`, which gave it noisy and sometimes wrong signals. That was a smaller problem.

**The fix**
All changes are to text files. The model, the specialists and the scoring were not touched.

1. `system-prompt-coordinator.txt`, step 6: "resolved" is only allowed when every problem the customer raised was actually handled. Anything left open means escalate or ask the customer. "Escalated" is only allowed after the escalation tool was actually called.
2. `system-prompt-coordinator.txt`, step 5: each separate problem goes to the specialist who owns it, one at a time, never twice for the same category. The billing specialist now runs on tickets that have a billing problem.
3. `system-prompt-coordinator.txt`, step 6: the customer reply may only say something was done (a refund, a setting change) if a specialist's report shows it succeeded.
4. `coordinator-tools.json`: cut from 16 tools to 8. Removed the duplicate lookups and placeholder tools, and wrote descriptions that say when to use each remaining tool.

**Proof**
Same model (claude-sonnet-5) throughout, ticket T-4471, 5 runs per row. "Resolved" means every problem the customer raised was actually handled, including the refund being issued for the right amount.

| Version | Resolved | Cost per ticket |
|---|---|---|
| Before (as shipped) | 0 of 5 | $0.13 |
| After step 6 fix only | 0 of 5 | $0.15 |
| After adding the second specialist | 4 of 5 | $0.20 |
| Final (all changes) | 5 of 5 | $0.19 |

Held-out tickets (different customers and problems, 3 runs each): T-4471 3/3, T-4490 3/3, T-4503 3/3, at about $0.18 per ticket. So the fix is not tuned to one ticket.

Quality moved from 0 of 5 to 5 of 5. Cost went from $0.13 to $0.19 per ticket, about 46% more, because a second specialist now does real work on tickets with two problems. That is the work the old setup skipped.

One caution: 5 runs is a small sample. The 4 of 5 rows show a run can still miss, so I'd put the final version through a larger run before treating 5 of 5 as the steady rate.

**What it would take**
Small. The fix was four edits to two text files. Nothing was rebuilt. To roll it out: run the same checks on a few dozen real past tickets that had more than one problem, and set a per-ticket cost ceiling (current result is about $0.19). Two things to decide on the business side: whether the coordinator may escalate freely (the old prompt discouraged it because of the SLA report), and whether refunds above some amount should need a human.

**The objection we'll get**
*"Why not just use a better model?"*

We tried it. We ran the same ticket on claude-opus-4-8, a larger and pricier model. It resolved 0 of 5, the same as the original, at $0.26 per ticket, which is double the cost ($0.13). It diagnosed the SSO problem correctly and wrote a nicer reply, but it still closed the ticket without the refund, and in the run we read it told the customer the refund had been sent to billing when nothing had actually sent it. A better model followed the bad instructions more confidently.

The fix on the cheaper model got 5 of 5 at $0.19. So the better model cost about 35% more than the fixed system ($0.26 against $0.19) and delivered nothing, while the fix on the model Meridian already uses delivered the result. The problem was in how the work was set up, so that is where the money should go.
