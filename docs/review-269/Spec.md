## Spec — verify continued fan control after an accepted write

Requirement: https://github.com/helson-lin/FanBar/issues/269 . A held curve can remain selected while the SMC has returned both fans to macOS. Recover the user's requested session without overriding later choices or starting an endless fight over fan ownership.

### Acceptance criteria

* AC-1. While control is active, sample the actual manual/system mode for each fan on refresh. Support F0md, F0Md and the legacy FS! mask. Verify mode independently of RPM. Never treat a zero speed, an unknown mode, a missing fan, a read failure or a partial read as permission to write.
* AC-2. Ignore one transient mismatch. Two confirmed system-mode samples at least two seconds apart (including a single fan reverting) trigger one bounded reapplication through normal helper calls. For a curve, use the current thermal reading and bypass the unchanged-fraction deadband. Preserve timer deadlines and hardware bounds. Never force a zero target for recovery.
* AC-3. Verify again. If the controller still reports loss, hand back with a visible notice and an explicit retry. Rearm only after 60 seconds of stable verified manual operation or a new explicit session. Preserve unknown ownership on failed hand-back. No automatic reassertion under serious/critical thermal pressure.
* AC-4. Reset observation across mode changes, sleep, wake and automatic restore. Never compete with a busy switch, a pending write, wake recovery, expired timer or an unavailable helper. No extra privileged protocol, persisted data, or command-line changes.
* AC-5. Reproduce late loss with fakes on unchanged output, verify fresh temperature, one/two fan transitions, bounded recovery, explicit Automatic, failed reads, sleep and retry/fallback. A separately signed on-device check is required to confirm physical response.

### Impact
1. The app reads modes, existing helper methods apply recovery and restore Automatic. Authentication, sleep hand-back, RPM constraints and validation remain in place.
2. Uses current APIs with old helpers. No CLI, XPC, preference or compatibility format migration.
3. Keep macOS 11+, Apple Silicon and Intel, single/dual fans and no readable data in scope.
4. Existing panel, menu, widget and CLI reflect controller state. Reuse the control-notice and user retry surfaces.
5. Reuse existing localized copy for loss of control. No English-only UI.
6. No writes in test doubles, no modifications to installed software. Authoritative signed acceptance is pending. No claim to identify why firmware or macOS reassigned ownership.
Checks: pinned SwiftFormat and SwiftLint, warnings-as-errors build, unused-code scan, swift test --enable-code-coverage, diff coverage, independent review of the submitted SHA and signed testing before Ready.
