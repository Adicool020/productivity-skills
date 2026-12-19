---
name: automation-checklist
description: "Automate a repeated task only when it truly pays back."
---

# Automation Checklist

Automate a repeated task only when it truly pays back.

## Workflow

1. Count how often the task runs and how long it takes manually.
2. Automate the stable middle; keep judgment steps human.
3. Add logging and a failure alert before trusting it unattended.
4. Test with edge cases: empty input, duplicates, and partial failure.
5. Write the manual fallback next to the automation, and review it monthly.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Keep personal data out of shared notes and automations; review what a tool can access before connecting it.
- Document what was actually done, with dates and versions, so results stay reproducible.
