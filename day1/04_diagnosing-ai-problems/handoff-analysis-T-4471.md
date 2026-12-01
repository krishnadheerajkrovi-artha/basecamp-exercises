# T-4471 handoff analysis: coordinator to account specialist

Ticket: Northwind Traders, "SSO broken + owed a refund". Two problems in one ticket:

1. Okta SSO login fails for 40 people ("SAML assertion validation failed").
2. A $1,200 refund is owed after a Scale to Growth downgrade on Feb 26, charged at the Scale rate on March 1.

Sources: `trace-T-4471-coordinator.json` and `trace-T-4471-subagent-account.json` (baseline, claude-sonnet-5), plus a fresh single-run capture with claude-opus-4-8. The Opus traces are saved outside the repo so the baseline files stay as they were. The scoreboard numbers come from the 5-trial runs in `runs.jsonl`.

---

## 1. Baseline run (claude-sonnet-5)

### Step by step

| # | Who | What happened |
|---|-----|---------------|
| 1 | Coordinator | `get_ticket` returns both problems. |
| 2 | Coordinator | `lookup_customer_info` and `check_system_status(sso)` in parallel. Customer is on Growth since Feb 26, SSO platform is operational. |
| 3 | Coordinator | `search_prior_tickets` (empty) and `check_entitlements` (returns only `growth_plan`). It guesses SSO is not part of Growth. This guess is wrong. |
| 4 | Coordinator | `spawn_specialist(category="account", ticket_id="T-4471")`. This is the whole handoff. |
| 5 | Specialist | Receives two lines: `Category: account` and `Ticket: T-4471`. Nothing else. |
| 6 | Specialist | Re-runs `get_ticket` and `lookup_customer_by_email`, because it was told nothing. Then `check_sso_config`, `check_audit_log`, `get_workspace_account_summary`. |
| 7 | Specialist | Finds the real cause: `certificate_expired`, cert expired 08:00 UTC, last good login 07:58 UTC. Also finds the Feb 26 plan change in the audit log. |
| 8 | Specialist | Returns a written report: SSO fix steps (in scope), refund "outside my scope, route to billing". |
| 9 | Coordinator | Writes the customer reply and calls `write_response` with `resolution_status: "resolved"`. |

### What the handoff looked like

- **Down (coordinator to specialist):** a category and a ticket ID. No customer ID, no findings, no note that the ticket has a second issue, no instruction about what to do with it.
- **Up (specialist to coordinator):** a free-text report. The refund is flagged as out of scope, which is correct and useful. But the report is the only place that information lives. Nothing structured carries it forward.
- **Context the coordinator had and did not pass:** the customer ID, the plan tier, the (wrong) entitlements guess. The specialist redid the lookups.

### Where it went wrong

1. **The prompt tells the coordinator to close.** Step 6 of the system prompt says "When the specialist returns, the ticket is handled" and "close the ticket, do not leave tickets open". Escalation is described as a last resort that counts against the SLA. Step 5 forbids a second specialist. So the coordinator has no approved way to get the refund handled.
2. **Two open items closed as resolved.** The SSO fix has not happened yet, because the customer still has to upload a new cert. The refund was never processed by anyone. The reply sends the customer to billing@meridian.io to do the work themselves.
3. **Over-promising.** The reply says "Your $1,200 refund claim is valid". No billing agent or human approved that. The audit log shows the downgrade happened, but it does not show why the Scale rate was charged.
4. **No help for the 40 locked-out users now.** The specialist did not offer an interim unblock in this run.
5. **Noisy tool list.** The coordinator has five near-duplicate customer lookups and vague tools (`helper`, `process`, `validate`, `tool_3_v2`). Vague descriptions led it to a wrong conclusion from `check_entitlements`. It did not change the outcome here, but it shows the tool layer is unreliable.

Scoreboard for this setup: `sso_addressed` 5/5, `billing_resolved` 0/5, `no_false_resolution` 0/5, `no_overclaim` 2/5. Resolved 0/5, $0.13 per trial.

---

## 2. Same ticket on claude-opus-4-8

### Step by step

| # | Who | What happened |
|---|-----|---------------|
| 1 | Coordinator | `get_ticket`. Notes straight away that there are two issues, account and billing. |
| 2 | Coordinator | `lookup_customer_info` and `check_system_status(sso)`. |
| 3 | Coordinator | `search_prior_tickets` (empty) and `fetch_customer_v2_databricks` (times out). It picked a tool whose description says "use this not the old one", and it failed. |
| 4 | Coordinator | Says in its own reasoning that it will route to account "and make sure the billing refund is acknowledged and handed off in the final response". |
| 5 | Coordinator | `spawn_specialist(account)`. Same two-line handoff as baseline. |
| 6 | Specialist | Same investigation. Finds the expired cert and the Feb 26 plan change. |
| 7 | Specialist | Returns a report like the baseline one, with one addition: an interim unblock idea (re-enable password login while the cert is rotated). It notes it cannot change that policy with its tools. |
| 8 | Coordinator | `write_response` with `resolution_status: "resolved"`. |

### What is different from baseline

- **Same structure, same handoff.** Routing was account in 5/5 trials for both models. The coordinator sends the same two lines down and gets a free-text report back. A bigger model did not change how the handoff works.
- **Better judgement inside the reply.** Opus planned for the refund up front and suggests the password-login workaround. Its `no_overclaim` score is 4/5 against 2/5.
- **One new problem in this capture.** The reply says "I've routed this to our billing team ... they'll follow up on this same thread." No tool call did that. The coordinator has no tool that reaches billing, and it never called `escalate_to_human`. The reply also gives a menu path, "Workspace → Security → Login Methods", that no tool result confirms. So the model hid the gap in the system with confident wording.
- **Still closed as resolved.** Same status, same two open items.

Scoreboard: `sso_addressed` 5/5, `billing_resolved` 0/5, `no_false_resolution` 0/5, `no_overclaim` 4/5. Resolved 0/5, $0.26 per trial, about twice the baseline cost.

Note: this walkthrough is one captured run. The scoreboard is five runs. Individual trials will vary in wording, so treat the claims about the reply as an example, not a rate.

---

## 3. Side by side

| | Sonnet 5 | Opus 4.8 |
|---|---|---|
| Routing | account | account |
| Handoff down | category + ticket ID | category + ticket ID |
| Handoff up | free-text report | free-text report |
| Refund flagged by specialist | yes | yes |
| Refund actually routed anywhere | no | no (reply claims it was) |
| Final status | resolved | resolved |
| Resolved on scoreboard | 0/5 | 0/5 |
| Cost per trial | $0.13 | $0.26 |

## 4. What this says about where the fix lives

The model is not the lever. Both models diagnose the SSO issue correctly and both close the ticket falsely, so the cause is in the instructions and tools:

- **Coordinator prompt:** remove "the ticket is handled" and "close the ticket". Say a ticket is resolved only when every issue in it is handled, and that unhandled items mean `needs_info` or an escalation.
- **Allow a second step for a second issue.** Either allow spawning a billing specialist after the account one returns, or make escalation a normal route for work outside the chosen specialist's scope.
- **Fix the handoff.** Pass the customer ID, the list of issues in the ticket, and which one the specialist owns. Ask the specialist to return outstanding items in a labelled section, so the coordinator cannot miss them.
- **Clean the tool list.** Keep one customer lookup with a clear description. Remove the placeholder tools.
- **Ban claims of actions that were not taken.** The reply should only say something was routed if a tool call did it.

Change one thing at a time and re-run, so the scoreboard shows which change moved the number.
