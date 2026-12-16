# M5Stack Atom Echo – ESPHome Voice Satellite

ESPHome firmware for the **M5Stack Atom Echo** that turns the device into a Home Assistant **Assist voice satellite**, with on-device or cloud wake-word detection, configurable audio routing, physical button actions, MQTT events, and HTTP-based firmware updates.

**Project:** `d-blanmor.M5Stack_Atom_Echo`  
**Minimum ESPHome:** `2025.8.2`  
**Framework:** ESP-IDF @ 240 MHz  
**Board:** `m5stack-atom`

---

## Overview

The configuration exposes a full voice pipeline on constrained ESP32 hardware:

| Area | Behaviour |
|------|-----------|
| **Wake word** | On-device (`micro_wake_word`) or in Home Assistant |
| **Assist** | Streaming STT/TTS via Home Assistant `voice_assistant` |
| **Audio out** | Local speaker, HA `media_player`, Music Assistant, or `tts.speak` |
| **Mic control** | Mute, gain, noise suppression (runtime entities) |
| **UX** | RGB status LED, optional listen light, wake/mute sounds |
| **Input** | Multi-click face button (assist, mute, timer, MQTT, factory reset) |
| **Ops** | Native API, MQTT, web server v3, ESPHome OTA + HTTP manifest updates |

Device-specific values (name, room, Wi-Fi, pins, sound paths, manifest URL, MQTT) are supplied via **substitutions** so the same logic can be reused across units.

---

## Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                     M5Stack Atom Echo                         │
│  Button ──► multi_click ──► scripts / switches / MQTT         │
│  PDM Mic ──► i2s ──► micro_wake_word / voice_assistant        │
│  Speaker ◄── media_player (announcements + TTS local)         │
│  SK6812 LED ◄── phase scripts (listen / think / speak / error)│
│  IR TX (optional remote_transmitter)                          │
└───────────────┬─────────────────────────────┬─────────────────┘
                │ Native API (encrypted)       │ MQTT
                ▼                             ▼
         Home Assistant                  Broker / automations
         Assist pipelines
         media_player / Music Assistant / tts
```

- **On-device wake word:** `micro_wake_word` runs models locally; on detection it starts `voice_assistant` with the matched wake word.
- **HA wake word:** continuous `voice_assistant` with `use_wake_word` enabled; detection runs on the server.
- **TTS routing:** after synthesis, audio can stay on the Atom or be redirected to an external entity (see below).

---

## Hardware

| Function | Component | Notes |
|----------|-----------|--------|
| LED | `esp32_rmt_led_strip` (SK6812) | Single LED, pulse effects, config entity (disabled by default in UI) |
| Button | GPIO `${Echo_Button_PIN}` (inverted) | Multi-click timings |
| Audio bus | `i2s_audio` | LRCLK / BCLK from substitutions |
| Microphone | I2S PDM, 16 kHz, stereo, DC offset correction | Shared by VA and microWakeWord |
| Speaker | I2S external DAC, 16-bit, 16 kHz | Announcement pipeline (WAV) |
| IR | `remote_transmitter` on `${IR_PIN}` | Optional; example NEC buttons commented out |

---

## Voice assistant

### Pipeline

- Microphone source with runtime **gain** (`gain_factor`, default `4`).
- **Noise suppression** level `0–4` (default off).
- **Auto gain** `31 dBFS`, **volume multiplier** `2.0`.
- Playback through speaker `media_player` (`echo_media_player`).

### Phase LED feedback

| Phase | LED |
|-------|-----|
| Listening | Green/blue slow pulse |
| End of speech (VAD) | Blue fast pulse |
| TTS start | Solid blue |
| TTS end | Solid green → then `reset_led` |
| Error | Solid red (2 s) → `reset_led` |
| Timer ringing | Green fast pulse until dismissed |
| Announcement playing | Solid blue |

### Idle “listen light”

When **Use Listen Light** is on and the mic is **not** muted:

- **On device** wake engine → dim cool white/blue idle LED  
- **In Home Assistant** wake engine → dim green idle LED  

If listen light is off or mute is on → LED off at idle.

### Wake word models (on-device)

- `okay_nabu`
- `hey_mycroft`
- `hey_jarvis`

Sensitivity presets adjust each model’s `probability_cutoff` (Slightly / Moderately / Very sensitive).

Optional **wake sound** plays from flash before starting the assistant.

### Timers

On `on_timer_finished`:

1. Stop wake word / wait until mic is free  
2. Turn on **Timer Ringing** (repeating timer WAV, 1 s gap, auto-off after 15 min)  
3. Short press on the face button (or turning the switch off) stops the alarm and restores wake word  

---

## TTS output routing

Entity **TTS: Output Source** selects where assistant replies play:

| Option | Behaviour |
|--------|-----------|
| **Local** | Default; Atom speaker only |
| **HA Media Player** | `media_player.play_media` + `announce: true` on configured entity |
| **Music Assistant** | `music_assistant.play_announcement` (avoids polluting the music queue) |
| **TTS Speak** | On `on_tts_start`, `tts.speak` with the text to the configured media player |

**TTS: Target External Entity** holds the target `entity_id` (e.g. `media_player.living_room`).  
When the target is not Local, local announcement playback is stopped to avoid double audio.  
Device-local sounds (wake, mute/unmute, timer) always use the **on-device** speaker.

---

## Physical button

| Gesture | Action |
|---------|--------|
| **Single short click** | If timer ringing → stop timer; else → `voice_assistant.start` (manual listen) |
| **Double click** | MQTT publish via reusable script (`button/double_click` / `pressed` by default) |
| **Long press (≥ 1 s)** | Toggle **Mute** |
| **Very long press (≥ 10 s)** | Factory reset |

Mute/unmute runs dedicated scripts: stop/start wake engines, mute hardware mic, update LED, play mute/unmute WAV.

---

## MQTT

- Broker credentials and `topic_prefix` from substitutions.
- Script `mqtt_publish_event(topic, payload)` publishes with `retain: false` (queued mode for reuse).
- Double-click uses a **relative** topic segment (`button/double_click`); final topic depends on `topic_prefix`.

---

## Home Assistant entities (configuration)

### Controls / config

| Entity | Type | Role |
|--------|------|------|
| Mute | switch | Mic + wake pipeline mute; restores listening on off |
| Use Listen Light | switch | Idle LED while listening |
| Use wake sound | switch | Play WAV on on-device wake detection |
| Timer Ringing | switch | Timer alarm state / stop |
| Mic Volume | number 1–100 | Runtime gain for VA + microWakeWord |
| Mic Noise Suppression | select | Off → Max (`noise_suppression_level` 0–4) |
| Wake word: Engine Location | select | On device / In Home Assistant |
| Wake word: Sensitivity | select | Cutoffs for all three models |
| TTS: Output Source | select | Local / HA / Music Assistant / TTS Speak |
| TTS: Target External Entity | text | External `media_player` entity_id |
| Firmware Update | update | HTTP manifest (`$prod_manifest_url`) |
| Check for Updates | button | Force manifest refresh |

### System actions

Restart, Factory reset, Safe mode, Shutdown, and a diagnostic template Button (starts assistant).

### Diagnostics

Uptime, Wi-Fi signal (dB / %), internal temperature, heap/PSRAM/loop metrics, ESPHome version, Wi-Fi info, reset reason (many disabled by default).

---

## Connectivity & updates

| Channel | Purpose |
|---------|---------|
| **Wi-Fi** | SSID/password, optional fast connect, fallback AP, IPv6 optional |
| **Native API** | Port 6053, encryption key, no reboot on client timeout (`reboot_timeout: 0s`) |
| **MQTT** | Events / integration with non-HA consumers |
| **Web server** | Port 80, version 3 (sorting weights on many entities) |
| **OTA (ESPHome)** | Password-protected classic OTA |
| **OTA (HTTP)** | `update` entity + `http_request` (`verify_ssl: false` to save RAM; integrity via manifest MD5) |

Set `$prod_manifest_url` (substitution) to a GitHub Pages or Releases manifest so **Firmware Update** in HA points at this repository’s published builds.

---

## Substitutions (device-specific)

Expected inputs include:

- Identity: `name`, `friendly_name`, `comment`, `room`
- Network: `ssid`, `wifi_pwd`, `dns_domain`, `wifi_fast_connect`, `post_connect_roaming`, `ipv6_enable`
- Security: `api_key`, `ota_password`
- MQTT: `mqtt_broker`, `mqtt_user`, `mqtt_password`, `mqtt_topic_prefix`
- Pins: `LED_PIN`, `Echo_Button_PIN`, `I2S_*`, `IR_PIN`
- Assets: `timer_finished_wave_file`, `wake_word_triggered_wave_file`, `mute_wave_file`, `unmute_wave_file`
- Updates: `prod_manifest_url`

Secrets should live in `secrets.yaml` (not committed); device entry YAML only sets substitutions and includes shared packages if you split the repo that way.

---

## Scripts (internal API)

| Script | Role |
|--------|------|
| `reset_led` | Idle LED from listen-light + mute + wake-engine location |
| `start_wake_word` | Resume on-device MWW or HA continuous VA after audio idle |
| `stop_wake_word` | Stop the active wake path |
| `mute_mic` / `unmute_mic` | Full mute/unmute path + sounds + LED |
| `start_assistant` | Manual `voice_assistant.start` |
| `mqtt_publish_event` | Parameterised MQTT publish |

---

## Operational notes

1. **RAM:** Voice + TLS is tight on classic ESP32; HTTP OTA disables SSL verify by design; avoid heavy extra components (e.g. BLE) on the same node.  
2. **External TTS:** Prefer Music Assistant announcements or `announce: true` over queueing music players.  
3. **Mute sounds** always play locally; they do not follow TTS: Output Source.  
4. **Factory reset** is intentionally gated behind a ≥10 s hold.  
5. **IR NEC helpers** for lights are present but commented; enable per deployment if needed.

---

## License / project metadata

- ESPHome `project.name`: `d-blanmor.M5Stack_Atom_Echo`  
- `project.version`: `1.0.0` (bump on releases aligned with the HTTP update manifest)

---

## Related documentation

- [ESPHome Voice Assistant](https://esphome.io/components/voice_assistant/)
- [microWakeWord](https://esphome.io/components/micro_wake_word/)
- [HTTP Request Update](https://esphome.io/components/update/http_request.html)
- [Home Assistant Assist](https://www.home-assistant.io/voice_control/)
