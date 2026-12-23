---
name: app-store-audit
description: >-
  Runs a pre-submission App Store and Google Play compliance review of a local
  iOS or Android app using the machine playbook checkout. Use when the user
  asks to audit, review, or check an app for App Store, TestFlight, Play
  Console, rejection risk, privacy labels, privacy manifest, or store listing
  readiness. Not for ordinary feature work on an unfinished app.
---

# App Store audit

Thin wrapper around the local playbook. The scanner and docs live in the checkout, not in this skill.

**Playbook root:** `$HOME/Developer/Projects/tools/app-store-compliance`

If that folder is missing, stop and say so. Do not clone, do not run the playbook `install.sh`, and do not wire Cursor or Grok hooks unless the user asks.

## When to run

- User asks to audit, review, or check a store app
- Before TestFlight, App Store Connect, or Play Console upload
- After a rejection, to map the cited guideline to a fix

Skip this skill during ordinary screen or feature work unless the user asked for a store review.

## Steps

1. Resolve the app path. Use the path the user named, otherwise the current product repo root.
2. Confirm the playbook checkout exists and read `VERSION`.
3. Run the guard. Do not modify the app.

```bash
bash "$HOME/Developer/Projects/tools/app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh" "/path/to/app"
```

4. Read the verdict line: `BLOCKED.`, `CLEAR.`, `NOT CHECKED.`, or `Rule pack STALE.`
5. If the rule pack is stale, say so and offer `git -C "$HOME/Developer/Projects/tools/app-store-compliance" pull`. Do not pull unless the user agrees.
6. Walk the human checks the scan cannot prove, using `$ROOT/docs/PRE-SUBMISSION-CHECKLIST.md` and `$ROOT/docs/WHAT-THE-SCAN-PROVES.md`. Load only the sections that match this app.
7. Report findings. Do not edit product code, `app.json`, listing copy, or privacy files unless the user asks for fixes.

## How to read the scan

- `CLEAR.` means no critical code risk found. It is not store approval.
- `NOT CHECKED.` on a managed Expo app with no `ios/` or `android/` folder is expected. Native checks wait until a native iOS or Android project exists. Do not generate those folders unless the user asks.
- Deadline lines in the guard output apply only when that region or product type matches the app. Do not treat every global deadline as a blocker for this product.
- Unfinished apps can be audited. Say what is incomplete (placeholder screens, missing privacy policy) and keep the verdict honest.

## Human checks to cover

Always separate scanner findings from these:

- Privacy policy URL, reachable in the app
- Privacy labels / Data Safety match runtime, including SDKs
- Demo account, or a written not-applicable reason when the app has no login
- Account deletion, or not-applicable when there is no account
- Listing name, screenshots, and price match the build
- Review notes with the tap path for non-obvious features
- Store billing for digital goods; real-world payments stay off in-app purchase

## Output

Use this shape:

```markdown
## Verdict
CLEAR / BLOCKED / NOT CHECKED — one sentence.

## Scan
- Playbook version
- Critical / high / medium counts
- Coverage limits (Expo config only, missing native folders, etc.)

## Findings
Ranked table: severity, id or check, evidence, fix.

## Human checks
What a person still has to prove.

## Next
Smallest next action. No hook install unless asked.
```

## Do not

- Copy the playbook into the product repo or into `how-to-use-cursor/skills/`
- Install the always-on submit hook
- Star, follow, or fork the upstream GitHub repo
- Claim the app is approved for the store
