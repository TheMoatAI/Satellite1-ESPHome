# TheMoatAI Fork Notes — Satellite1-ESPHome

Status: living document. Update this file in the same commit as any `config/`
change — these notes are the household's reference for how our firmware
diverges from FutureProofHomes stock, so future sessions don't re-derive
behavior from vendor docs (which describe stock only).

Operational playbook (flashing, diagnostics, LED table) lives in
`.agents/skills/satellite1-speakers/SKILL.md`; this document carries the
why and the change log.

## Why this fork exists

The household runs a private voice assistant ("Jinx") on the HomeAutomation
stack: Satellite1 speakers → Home Assistant (voice-router) → Wyoming
whisper/piper + custom voice-tts (kokoro→RVC) → the Jinx attention gate
(`voice-gate`) → OpenClaw brain on the local vLLM fleet. Stock firmware
behaviors that fight that design get changed here. This fork is a household
gadget, not a product — no copyright concerns apply to personal-use
customizations.

## Fork divergences from stock

### 1. Free-speech capture switch (no-wake-word continuous capture)

- `config/common/voice_assistant.yaml`: a `free_speech_capture` switch
  (`RESTORE_DEFAULT_OFF`, HA entity per unit) opts the unit into
  `voice_assistant.start_continuous` at client-connect — no wake word, mic
  always feeding the pipeline.
- Rationale: the household wants natural conversation ("when we say Jinx she
  knows we're talking to her") without a mandatory "Hey Jarvis" prefix. The
  Jinx attention gate (in HomeAutomation) decides which utterances are
  addressed; capture should be dumb and continuous.
- The name-gate mishear tradeoff ("Jinx" → whisper variants) is handled
  server-side in the gate's name patterns, not in firmware.

### 2. Conversation-state lighting

- `config/common/led_ring.yaml`: while the HA switch `conversation_light` is
  on (flipped by the voice-gate for the duration of an active conversation),
  the ring shows solid blue = listening/waiting, solid green = thinking,
  solid orange = talking, and stays dark while waiting for speech otherwise
  (quiet free-speech mode). Idle-blue while `conversation_light` is on reads
  as "still in conversation".
- Pulsing was deliberately replaced with solid colors ("a little
  overwhelming").
- The three color scripts pass `effect: "none"` explicitly: `light.turn_on`
  without an `effect:` leaves any running effect (e.g. the white volume
  level display from a recent volume-button press) running forever — the
  volume indicator only cleared when a restore path ended in
  `light.turn_off`. Fixed 2026-11-10.

### 3. Error policy — `stt-no-text-recognized` is not an error

- `voice_assistant.yaml on_error` excludes `stt-no-text-recognized` (and
  `duplicate_wake_up_detected`) from taking the red error phase. The
  exclusion is global, not continuous-capture-only: in wake-word mode a
  false wake that yields no text also stays silent instead of flashing red.
  We consider that correct behavior for this household.
- Rationale: in continuous capture the mic hears fan noise / empty room all
  day and STT legitimately returns no text. Treating that as an error put the
  ring in a permanent blue→flashing-red error loop (observed 2026-11-10, the
  unit near the AI cluster's cooling fans). Household decision: noise with
  no words is normal operation; do NOT compensate with mic gain / noise
  suppression changes — keep those stock and fix server-side.
- Caveat: a dead or dirty mic manifests as exactly `stt-no-text-recognized`,
  so that hardware-fault class no longer lights red on its own. If a unit
  stops hearing people, check whisper's VAD/transcription output and the
  hearing-accuracy harness rather than trusting the ring.

### 4. Voice assistant samples mic channel per unit (`mic_channels` substitution)

- `voice_assistant.yaml` microphone blocks use `channels: ${mic_channels}`.
  Default is `"1"` (set in `satellite1.yaml`); per-unit yamls override.
  micro_wake_word has always used channel 1 and detects wake words on both
  units. Stock FPH v0.2.1 ships VA on ch0 / MWW on ch1.
- Rationale: side-by-side calibration (scripted phrases cross-played between
  units, transcription scored via the gate's utterance buffer) found the mic
  channels are NOT equivalent and differ per unit:
  - **c2f84c: ch0 near-dead, ch1 good** — ch0 transcribed nothing at any
    volume (even to a human yelling); ch1 passes scripted phrases at 0.40.
  - **c5a9ac: ch1 unusable, ch0 works** — ch0 passed capture at 0.65 (2/3
    phrases, 2026-11-11 00:01 run; two earlier 2026-11-10 ch0-arm runs died
    at every volume, likely the stale-config-cache pitfall below — treat
    0.60 as the working floor until re-laddered); flashed ch1 on 2026-11-11
    heard VAD-level noise but whisper returned "No text recognized" on every
    pipeline cycle (visible in encrypted device logs).
    `satellite1-livingroom.yaml` therefore pins `mic_channels: "0"`.
- The micro_wake_word microphone block stays on literal `channels: 1` — the
  only channel with verified wake-word detection on both units (stock
  behavior). Wake words are dormant in the Farr attention-gate mode; when
  they re-enable, verify MWW on c5a9ac before trusting ch0 there.
- Calibration data: `HomeAutomation/nocommit/hearing/` (ladder + validation
  JSON per arm; run via `just voice-hearing-test`).
- Reflash caveat: stale `config/.esphome/` build dirs can carry the old
  channel into a rebuilt image — clear `.esphome/` and verify the generated
  `main.cpp` shows `add_channel(<expected>)` before OTA. Also: esphome may
  serve a *validated config cache* (`config/.esphome/storage/*.json`) and
  skip re-reading edited yaml — delete `config/.esphome/storage/` after
  config edits if a run logs "skipping validation".

## Units, configs, and identity mapping

Two per-room configs exist, keyed to WiFi (not to current physical room):

| Config | WiFi | Current device | Host | Notes |
|---|---|---|---|---|
| `config/satellite1-kitchen.yaml` | PrettyFlyForAWifi | `Satellite1 c2f84c` | `192.168.86.25` | physically in living room (2026-11-10); HA entity prefix `living_room_*` |
| `config/satellite1-livingroom.yaml` | Hummingbird | `Satellite1 c5a9ac` | `192.168.86.246` | physically in kitchen (2026-11-10); HA entity prefix `kitchen_*` |

Host IPs corrected 2026-12-02 against the HA esphome config entries
(192.168.86.206/.207 are historical; the units moved to DHCP .25/.246).
The HA config-entry host mapping is authoritative — re-verify there when
flashing.

Diffs between the two configs: WiFi credentials, `node_name`,
`friendly_name`, and `mic_channels` (c2f84c=kitchen yaml→ch1,
c5a9ac=livingroom yaml→ch0, see §4). Everything else is shared via
`config/common/`.

Entity-ID prefixes in HA are permanent from first enrollment and do not track
physical location — the units have been swapped physically during bring-up.
Treat the HA config-entry host mapping as authoritative for unit identity.

## Known issues / open threads

- **c2f84c mic capture quality — RESOLVED as a channel issue** (updated
  2026-11-11): the earlier "suspect hardware / RMA" theory is superseded —
  the unit transcribes scripted phrases well on mic channel 1 (minimal
  passing volume 0.40 in calibration) and channel 0 is near-dead on this
  unit (c5a9ac's matrix is the opposite — see §4). Fixed by per-unit
  channel sampling (divergence §4); hardware reseat/RMA no longer
  indicated unless the good channel degrades too.
- Transcripts of pure room noise occasionally hallucinate sentences
  containing "Jinx" and open conversations server-side; the gate's echo/dup
  suppression catches exact replays, but noise-hallucination filtering is a
  server-side (gate/orchestrator) concern, not firmware.

## Change log

- 2026-12-02: Media duck re-scoped to gate conversations. The old VA-lifecycle
  ducking (on_start -20 dB / on_end restore behind `wait_until: not
  voice_assistant.is_running`) deadlocked in continuous free-speech capture:
  on_start re-applied the duck on every pipeline cycle and the VA is
  "running" between conversations, so music played permanently at -20 dB
  (whisper-quiet at 100%) while TTS stayed loud — on BOTH units, surviving
  reboots and a PSU swap. Confirmed empirically (capture off → ~+20 dB jump).
  Fix: ducking follows `conversation_light` (the gate's per-conversation
  switch) — turn_on ducks 20 dB (0.5s), turn_off restores 0 dB (0.5s);
  media_player `on_state` restore keyed on conversation_light instead of the
  VA state; VA `on_start` duck removed, `on_end` restore made conditional on
  conversation_light; new `duck_backstop_restore` script (mode: restart,
  30 s delay, then waits up to 120 s for an active gate conversation) re-armed
  on every duck so a missed restore can never wedge music again; timer ring
  stops a pending backstop and its restore is conversation-gated; `on_error`
  restore conversation-gated too (review pass, same day). Wake-word-mode ducking (on_wake_word_detected) intentionally not
  added — wake words are dormant; revisit if they re-enable. Joint diagnosis
  with the AgentSpace collab agent (thread `jinx-music`), who confirmed the
  upstream semantics (`is_running_or_continuous`, `start_trigger_` per cycle,
  mixer duck persists until changed).

- 2026-11-14: c5a9ac mic regression root-caused as BUILD DRIFT, not
  hardware — the unit still ran the pre-`mic_channels` ch1 build (the
  ch0-pinned livingroom build existed in `.esphome/build/satellite1/` but
  had never been OTA'd; the livingroom yaml deliberately shares node name
  `satellite1`, so its build dir is not `satellite1-livingroom`).
  Reflashed satellite1-livingroom.yaml over OTA; the previously-deaf
  direction (c2f84c talks → c5a9ac listens) now passes the hearing ladder
  at volume 0.60 with an exact transcript (was: nothing transcribed at any
  volume). Operational lesson added to the skill: check per-unit build
  parity when one unit's capture degrades. Related server-side: whisper
  VAD threshold lowered to 0.15 in HomeAutomation's docker-compose (at
  stock mic gain, 0.3 VAD-trimmed ALL cross-unit speech to empty;
  full test strategy in HomeAutomation voice_router/scripts/TESTING.md).

- 2026-11-14 (2): Far-field VAD fix + cross-unit echo hold. (a)
  `volume_multiplier: 1 → 4` in voice_assistant.yaml — at stock 1x, HA's
  microVAD never saw speech (start threshold 0.2): 1601 "VAD end of speech
  detection timed out after 15.0 seconds" in 6h on the router, so every
  turn waited out the full 15s window (latency, utterance fragmentation,
  late echo flushes). The multiplier is applied server-side BEFORE the VAD
  (assist_pipeline process_enhance_audio: audioop.mul → enhance_chunk), so
  4x (+12dB) feeds it. Live-verified: turns now arrive every ~5s, room-
  distance TV speech transcribes clean. (b) Cross-unit echo hold: a new
  `capture_hold` template switch per unit; the ANNOUNCING unit flips the
  sibling's hold ON via `homeassistant.service` in media_player
  `on_announcement`, and its on_state keeper (`resume_capture_after_playback`)
  reopens its own capture 400ms after playback ends and releases the
  sibling. Sibling entity ids are the `sibling_capture_hold` substitution
  in the per-room yamls. HA renames: c2f84c's hold registered as
  `switch.living_room_kitchen_...` (device name + area merge) — renamed in
  the HA entity registry to `switch.living_room_satellite1_c2f84c_capture_hold`
  to match the firmware. (c) **Critical lesson: do NOT call
  `voice_assistant.stop` from media_player `on_announcement`** — in the
  assist-satellite announce flow the VA itself streams the TTS response
  into the announcement; stopping it aborted playback in ~20ms
  (ANNOUNCING → IDLE, no audio — this was the "announce wedges silently"
  failure). Tried 2026-11-14, reverted same day; the announcing unit's
  self-echo stays on the gate's playing-window rule.

- 2026-11-11 (3): NS-level experiment — `noise_suppression_level: 2` showed
  no echo benefit (self-playback still transcribed at the 0.15 volume
  floor on the side-by-side rig) and capture degraded (1/3 phrases vs the
  2/3 baseline). Reverted to stock 0; the gate's playing-window rule owns
  echo suppression. Note: the XMOS AEC is the real echo mechanism and is
  not exposed over the SPI interface; ESP-level NS is not AEC.
- 2026-11-11 (2): Per-unit mic channel via `mic_channels` substitution —
  c5a9ac (livingroom yaml) pinned to ch0 after its flashed-ch1 build heard
  VAD but produced no intelligible transcription; c2f84c (kitchen yaml)
  explicitly pinned to ch1. MWW microphone stays literal ch1 on both.
- 2026-11-11: Voice assistant mic channel 0 → 1 (ch0 near-deaf on both
  units; calibration data in HomeAutomation nocommit/hearing). Mute checks
  hoisted above the conversation phase handlers in the LED dispatch (mute
  dots now win over conversation colors; side effect: a muted unit no
  longer shows the ticking-timer countdown — ringing timers still show).
- 2026-11-10 (2): Conversation lighting scripts now pass `effect: "none"` —
  the white volume-level display never cleared after adjusting volume
  because the restore path turned the light on with a color but kept the
  previous effect running.
- 2026-11-10: Added `stt-no-text-recognized` exclusion to `on_error` (stops
  blue→flashing-red error loop in noisy rooms). Added per-room configs
  (kitchen/livingroom), conversation lighting, free-speech capture switch
  (earlier same-day bring-up work).
