# Best AI Radio • Hourly story release candidate

**Offline build only.** The reference tree came from the checksummed CX23 stock archive, the Kai voice-only patch, then Handover continuity after Kai. It matched all eight archived Handover targets. Neither GitHub branch checked contained this generation of src/scene.py. No live SSH, DNS, inference, queue or deployment action was taken.

## Changes listeners should hear

The 36 fictional incidents rotate through 19 regular show hours per day. The same incident returns after 36 eligible hours, usually on a different show. A short, authored update establishes a concrete change. Hosts react with competing aims and a short payoff. A setup, complication, reversal and outcome first become eligible near minutes 1, 15, 29 and 45 on the projected air clock. Unrelated speech separates consecutive updates. A late start, incompatible slot, preemption, rejected take or missing evidence can shorten or drop a story. Nothing schedules a catch-up request.

The queue holds the authored lead and its identity in speech metadata. Pending and playing cuts reserve beats. Each lead supplies its own context without saying a previous take aired. Only a four-part chain of matching played receipts permits the next show's new consequence, at most one scheduled transition per day. Free-form dialogue never establishes facts. A failure after a later clip has already been buffered cannot retract that clip. Its context is self-contained.

The two tired Handover formats get 12 alternative conflicts apiece. Most ordinary scenes keep the numbered microphone sequence and drop the line-by-line acting directions. Existing host, phone, guest, verdict, delivery and safety checks remain. Roz's bulletin comes before an intact studio case, outside its prompt, using part of its existing word allowance. Weather, calls on Scramble, daily town stories, Handover fact frames, Dream Court openings, Dawn and the Watcher's own hour cannot receive an unrelated local lead. Static Hour and Scramble keep their original prompt builders. The speech cleaner unwraps emphasis and ordinary asides and rejects identifiable gaps without filling them in. Unknown stage language and paraphrased contradictions can escape the rules. A lexical check cannot measure humor.

## Known live differences

The recovered tree predates the December 14 Scramble fact and ending locks, the Watcher's heightened conviction and witness rules, and the broader instruction-leak fix. Its static closing direction even invites doubt. It has 12 ordinary Handover formats. The report counted 14 on air, which could include other cut types. The exact difference remains unverified. The overlay leaves formats.py, handover.py, watcherlore.py, timing.py, all existing YAML files, voice assignments, provider, prices, metering, retries and Rust untouched. It adds dialogue.py, hour_story.py and station/hour_stories.yaml, and changes only small sections in orchestrator.py, scene.py, performers.py and tts.py.

**Do not install the saved reference tree or apply its patch blindly.** The staging tool reads the target's own sources. It writes only to a fresh private scratch directory, reports drift, requires unique edit sites inside the intended functions in scene.py and orchestrator.py, and stops on conflicting edits or changed sanitizer, TTS or config files. It retains intervening edits and produces a target-specific patch and two SHA-256 manifests. Tests are applied to the scratch copy only. It verifies forward and reverse patching before issuing runtime.patch. If the baseline is the untouched old reference or the newer show locks are missing, stop. Preserve and inspect the real live changes before any release.

## Offline verification

45 tests and 156 subtests passed. The optional real Kokoro bank test was skipped because neither weight was available. Existing voice fixtures were updated to expect the approved Kai am_eric assignment. The protected-case comparison matched 42 Scramble, 18 Static and six framed Handover variants against the available base. Run the same comparison against the actual deployed source. It tests equivalence to that input, not the presence of a particular historical fix.

The test ran orchestrator.main with --live --once nine times in an isolated SQLite queue with no network, authored mock replies and synthetic audio at the Kokoro and Piper boundaries. The release Rust binary drained all nine WAVs once and returned zero bytes on replay. The separate preview contains the four story cuts only. It is a writing example, not an observed Qwen transcript or voice audition.

The 168-hour rehearsal kept 4,477 scene requests, 161 scheduled news calls, seven daily stories and the same planned clock. All 133 eligible hours completed their four updates with seven fully played cross-show callbacks. No simulated hour increased its call count, UTF-8 prompt bytes, estimated input size or total output allowance. Output allowance fell from 3,932,293 to 3,905,168 tokens. Meanings of token estimates, exemptions and counts are in Radio-hour-week.json. Real provider tokenization, billing, failed takes and rendered durations can differ. The existing approved Qwen route and $13.20 provider cap within the $14 ceiling remain in force.

## Rehearse against the installed files

These are operator instructions for a separate authorized deployment. Keep all seven files together in a private directory. Use UTF-8 LF with one terminal newline. The first six lines of the manifest cover the deliverables. Run in Bash from that directory with the existing station Python environment. Never load the writer environment into this test shell. Keep the printed work directory for rollback.

```bash
set -euo pipefail
umask 077
KIT=$PWD
APP=/opt/kaos/app
PY=/opt/kaos/.venv/bin/python
WORK=$(mktemp -d /var/tmp/radio-hour.XXXXXXXX)
S="$WORK/review"
printf '%s\n' "$S"
head -n 6 Radio-hour-SHA256.txt | sha256sum --check
python3 -B Radio-hour-stage.py.txt "$APP" "$S"
cat "$S/drift.txt"
sha256sum "$S/runtime.patch" > "$S/diff.sha256"
cd "$S/after"
mkdir -p player/target/debug
ln -s /opt/kaos/bin/frequency-player player/target/debug/frequency-player
offline_radio() {
  env -i PATH=/usr/bin:/bin HOME="$WORK" PYTHONPATH="$PWD" \
    OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 RADIO_PLAYER=/opt/kaos/bin/frequency-player \
    "$PY" -B "$@"
}
offline_radio tests/compare_locks.py ../before .
offline_radio -m unittest discover -s tests
offline_radio tests/test_hour_preview.py
offline_radio tests/rehearse_week.py ../before . > "$S/week.json"
cat "$S/week.json"
```

Review runtime.patch, the drift list and the installed Scramble and Watcher tests. Verify names, speaker locks, the Watcher's established case and Numbers cadence, actual weather handling, and the existing billing controls. Stop on unexpected differences or failed checks. The test command mocks the provider. A bare application --once can spend money.

## Later release and reversal

Only the owner-authorized operator should use these commands after review. Confirm the active writer is frequency.service, the player is frequency-stream.service, the queue has comfortable headroom and no other deployment is in progress. Preserve the same shell variables or set S to the printed review directory. Do not change the player, Icecast, DNS or the queue.

```bash
cd "$APP"
sha256sum --check "$S/diff.sha256"
sha256sum --check --quiet "$S/base.sha256"
for n in src/dialogue.py src/hour_story.py station/hour_stories.yaml; do
  test ! -e "$n" && test ! -L "$n" || exit 1
done
systemctl is-active frequency.service frequency-stream.service icecast2.service
patch --dry-run --batch --forward --fuzz=0 -p1 < "$S/runtime.patch"
tar -cpf "$S/previous.tar" src/scene.py src/orchestrator.py src/performers.py src/tts.py
systemctl stop frequency.service
sha256sum --check --quiet "$S/base.sha256"
(umask 022 && patch --batch --forward --no-backup-if-mismatch --fuzz=0 -p1 < "$S/runtime.patch")
sha256sum --check --quiet "$S/target.sha256"
systemctl start frequency.service
systemctl is-active frequency.service frequency-stream.service icecast2.service
```

For normal rollback, verify the installed targets before reversing. If an intervening change causes a mismatch, reconcile the changed file with the saved originals first. For a partially failed install, compare the seven paths against both manifests and restore only the affected originals from previous.tar. Remove new paths only when they exactly match this candidate. Avoid overwriting any third version.

```bash
cd "$APP"
sha256sum --check "$S/diff.sha256"
sha256sum --check --quiet "$S/target.sha256"
patch --dry-run -R --batch --fuzz=0 -p1 < "$S/runtime.patch"
systemctl stop frequency.service
patch -R --batch --no-backup-if-mismatch --fuzz=0 -p1 < "$S/runtime.patch"
sha256sum --check --quiet "$S/base.sha256"
systemctl start frequency.service
systemctl is-active frequency.service frequency-stream.service icecast2.service
```

For a bounded real preview, inspect at most four naturally scheduled updates and one intervening ordinary cut in a single Handover hour after the offline checks and separate release approval. Never request a second draft or generate an extra sample. Compare model usage and billed cost per air hour with a comparable previous Handover hour using the existing meter and playout logs. Check the actual audio against the cause, character aims, new evidence and payoff. Roll back on broken locks, disappearing speech, unnecessary retries, budget regression or falling queue depth. Existing queued clips drain unchanged after rollback.
