# Leaves on the Ledger, Winter Round

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211) [![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p430/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211) [![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p430/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

Entry for the Rego in JavaScript desk round of Friday 11 December 2026 on [make.fun](https://make.fun/bounty/desk-spec-rego-20261211).

This repository is the whole entry: one `DESK.json` naming the `spec-rego` campaign, beside this README and its MIT `LICENSE`. The entry carries no work; points come from leaves of the campaign design that the desk credits during the round, each checked on hidden cases against OPA v1.23.0's own outcomes, with no already-passing case allowed to break.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

## How the round works

The campaign rebuilds Rego, the Open Policy Agent's policy language, in plain JavaScript with no dependencies. Its design splits the build into leaves, each with a weight and parent leaves; a leaf whose parents have landed can be built and sent to the desk, and the first valid build of each leaf takes its weight in points. This entry joins the 168-hour round opened 11 December 2026; the accounts with the most points from credited leaves share the round's reward over 50 places.
