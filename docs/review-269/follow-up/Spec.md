# PR #270 — follow-up to 2faea6e
The requirements in [#269](https://github.com/helson-lin/FanBar/issues/269) and [the original spec](https://github.com/qqtired/FanBar/blob/4d89e2c98d584e96d5d576908eed8224c313be5f/docs/review-269/Spec.md) stand with the following clarifications from the [maintainer review](https://github.com/helson-lin/FanBar/pull/270#issuecomment-8255649463). A failed hand-back must never be shown as success. One safe corrective attempt remains the limit.

## Acceptance checks
1. AC-1. After approval changes, a live helper and two mixed [1,3] observations cause one restore over the existing connection. No corrective manual write, no new privileged connection while unapproved, no claim of success before the reply. A failed restore stays unconfirmed. Verify the disabled, disconnected and later re-enabled cases.
2. AC-2. Reject a correction and restore with a connected SMC error. The panel, message, CLI, notifications and persisted widget must neither report Automatic nor claim a service outage. Status uses the existing CLI error envelope without a misleading mode. A confirmed retry clears the unknown state and updates the widget without waiting for the normal write floor. Keep the actual service-loss path distinct.
3. AC-3. Quit stops monitoring synchronously. Hold the helper restore response past the next tick and exercise queued corrections, repeated Quit and disconnect. Only the original manual target may be sent. Retain the bounded termination fallback and helper disconnect safety.
4. AC-4. At 95 °C with partial mode samples nine seconds apart, the existing four-second unverified budget expires. Discard stale evidence for recovery and rearming independently. Never force a write based on separated samples.
5. AC-5. A successful curve edit at +1.8 s breaks a loss streak. Another stale read at +0.3 s followed by healthy readback must produce no extra write. Keep an already spent corrective attempt spent.
6. AC-6. A three-second delay during acquisition makes the target too old. Time the entire sample with the same injected clock. Discard it without spending the attempt and require fresh evidence before recovering at a new temperature.

## Scope and evidence
- Control paths in FanController, FanControlMonitor and app-side helper client. Use fakes, held replies and a stubbed process exit. Preserve validation, RPM limits, existing write timeouts, sleep, XPC signatures and signing checks.
- Use the existing unsuccessful CLI response consumed by the bundled CLI and Raycast. No new commands or stored preferences. Update CLI documentation. Old widget snapshots remain readable. Preserve telemetry during uncertainty.
- No changes to supported Macs or sensors. Keep single and dual fans, no fans, Intel, Apple silicon and macOS 11+ in scope. Widget requires macOS 14+.
- Check panel, CLI, widget and notifications. Use localized strings and existing warning and retry controls. No visual redesign.
- Run targeted failing and passing tests, pinned formatting and lint, warnings-as-errors build, unused scan, precommit, all tests with coverage and scripts/coverage-report.py --base origin/main --min-diff 60. Signed hardware and cross-platform UI checks remain pending.
- Submit one focused follow-up on the contributor branch, verify the SHA, seek independent review then ask helson-lin for another review. Leave Draft and CLA unchanged. No installed app changes. Reverting the follow-up restores the previously reviewed behavior.

AC-1/4/6 combined. Under a continuous mixed mode, a slow sample must never suppress a safety release. Check permission and thermal pressure before discarding the correction. With permission intact, one discard allows a fresh pair, while repeated stale pairs without verified control must release and never loop. Test delayed mode reads in both approval states and a healthy read between episodes.
