<!-- Default pull-request template for AIKitLLC repositories without their own. See AGENTS.md. -->

## WHY

- Closes #<number>:
- Problem, impact, first principle, options and chosen trade-off:
- SKY/SSOT (live sources, explicitly labelled inferences):

## GOALS

- Acceptance and scope:

## RULES

- Organization + repository rules, applicable approvals:

## GATES

- Base SHA:
- Head SHA:
- Local checks (commands/results):
- Required CI run links/results:
- Independent reviewer evidence (identity, exact SHA, link):

## ARCH

- Analyzer version/config/scope, actual dependency SCCs and boundary violations, baseline → head:
- Raw PKG/ACDC/WCA new/changed/resolved findings and per-finding disposition (stable members/edges, independent reviewer):
- Verified new architecture regressions / unresolved review findings (both must be zero):
- ARC/LIMBO advisory if applicable:

## SEC

- Auth/data/input/egress/secret/fail-closed evidence; separate security reviewer on head if applicable:

## PERF

- Resource/cost limits, measurements, live activation prerequisites:

## Checklist

- [ ] All applicable axes independently reviewed on current HEAD; genuine n/a has a reason
- [ ] No new verified architecture regression or unresolved review finding
- [ ] No secrets, tokens, or personal data are included
- [ ] No deploy, visibility, or settings change is part of this pull request
- [ ] Agent-authored changes: an agent opened this pull request and did not merge it (see [AGENTS.md](https://github.com/AIKitLLC/.github/blob/main/AGENTS.md))
- [ ] AI assistance is disclosed in this description, if any (see [AI_POLICY.md](https://github.com/AIKitLLC/.github/blob/main/AI_POLICY.md))
