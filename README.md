# Rego in JavaScript desk round: Friday 11 December 2026

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/asdjiaju/rego-js-20261213/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/asdjiaju/rego-js-20261213/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This is the entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the campaign
the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves
of the design the campaign's desk credits while the round is open, each one a submission the desk checked on
the house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules,
Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})`
in `src/index.js`: it answers what `opa eval --format json` answers for OPA v1.23.0. The design and the leaves
are public in the campaign's repository; each leaf is one construct of the language, one compile check or one
family of builtins, built on the campaign's latest head and sent to its desk one leaf a submission.
