# FanBar 270 — timed restore, curve edits and approval

[Issue #269](https://github.com/helson-lin/FanBar/issues/269) · [Previous acceptance criteria](https://github.com/qqtired/FanBar/blob/81e9c73b1d75b7e93de9916ed41dca0f68b75303/docs/review-269/follow-up/Spec.md) · [Review of 96bbaa3](https://github.com/helson-lin/FanBar/pull/270#issuecomment-8258625865)

## Acceptance

1. **AC-1.** A connected SMC error on timer expiry or a missing-temperature release ends the old manual session, leaves ownership unconfirmed and reports a failure. No successful restore notice, stale curve in CLI, preset replay or stale timer. Keep the existing paced release retry and explicit retry until confirmation. A forward jump over the deadline triggers release on refresh, including when readings fail. Sleep still pauses the deadline. Check with an actual short timer, a simulated clock jump and absent temperatures. Raise the fake CPU to 95 °C after rejection and check four mixed-mode samples, status and recovery.
2. **AC-2.** A rejected curve edit cannot bypass the monitor on subsequent ticks. Spend one correction on mixed [1,3] modes, reject a forced hysteresis edit, then count attempts across five refreshes. Do not retry the manual write. Request Automatic and handle a refusal as unconfirmed. Verify a fresh session can still correct once and wake or reconnect can reapply at an unchanged temperature after missing samples.
3. **AC-3.** Re-read registration at release, including a direct hand-back from a spent retry or unverified samples inside the 30-second cache window. When approval has changed use only the existing answered connection and skip reconnecting fan reads. Check revocation after scheduling, a disabled lost service, and an approved release. Do not renew a stale manual command.

## Scope and verification

- FanController and simulated tests only for control. No root helper, XPC signature, authorization, write timeout, RPM bounds or sleep changes. Preserve single/dual fan support, macOS 11+, Apple silicon and Intel.
- Existing CLI error, widget and panel states and translated messages cover unconfirmed ownership. No new strings, formats, preferences or commands. Existing users and older helpers need no migration.
- Local evidence uses fakes. Real hardware, legacy mode 2, the missing-key fallback, and signed cross-version acceptance remain separate. No live control changes.
- Reproduce before applying changes, then run targeted regressions, hook, warnings-as-errors build, Release build, full coverage, pinned style/lint and unused scans. Verify the pushed SHA, independent re-review and contact the maintainer in Draft. Preserve CLA. Reverting this isolated change restores the prior implementation.

Related checks. When an edit was waiting for a temperature, a recovery that already applied that edit must not cause another forced write. Verify a jump while a correction is queued, a sleeping timer, and approval revoked before a background retry. The review's separate Raycast note is limited to distinguishing CLI usage errors (code 2) from the app being unreachable (code 3).
