# 🏗️ Architecture

A behavioral guide to tracing data flows through the GPT Home codebase. Each section follows a specific flow end-to-end, pointing to the exact files and functions involved.

---

## File Map

| File | Role |
|------|------|
| `src/app.py` | Main loop: listen → keyword check → action_router → speak |
| `src/wake_word.py` | `command_after_wake_word()`: whole-word keyword match, drops repeated-phrase transcripts |
| `src/common.py` | God module: `listen()`, `speak()`, `speak_with_display()`, I2C display helpers, audio utilities |
| `src/backend.py` | FastAPI server: all HTTP/SSE endpoints for the web UI |
| `src/routes.py` | `action_router()`: singleton agent, persistence init, memory processing |
| `src/agent/core.py` | `GPTHomeAgent`: LangGraph ReAct agent with tools and memory |
| `src/agent/config.py` | `AgentConfig`: model, temperature, max_tokens, loaded from settings |
| `src/tools/registry.py` | `ToolRegistry` + `get_all_tools()`: weather, spotify, lights, calendar, alarm |
| `src/tools/weather.py` | Weather tool (Open-Meteo API) |
| `src/tools/spotify.py` | Spotify tool (Spotipy) |
| `src/tools/lights.py` | Philips Hue tool |
| `src/tools/calendar.py` | CalDAV calendar/reminders tool |
| `src/tools/alarm.py` | Alarm/timer tool |
| `src/memory/manager.py` | `MemoryManager`: background memory extraction from conversations |
| `src/memory/store.py` | PostgreSQL/in-memory store factory |
| `src/audio_capture.py` | `AudioCapture`: real-time PyAudio capture for waveform visualization |
| `src/audio_activity.py` | `AudioActivityDetector`: VAD strategies (RMS, Peak, WebRTC VAD) |
| `src/waveform/mediator.py` | `WaveformMediator`: singleton source of truth for waveform data |
| `src/waveform/observers.py` | `FullDisplayWaveformObserver`, `I2CDisplayWaveformObserver` |
| `src/waveform/strategies.py` | `VoiceGatedStrategy`, `AlwaysOnStrategy`, `I2CDisplayStrategy` |
| `src/waveform/interfaces.py` | `WaveformData`, `WaveformState`, `WaveformSource`, `WaveformObserver` |
| `src/display/manager.py` | `DisplayManager`: singleton, mode loops, screensaver, Spotify overlay, tool animations |
| `src/display/factory.py` | `DisplayFactory.auto_detect_full_display()` |
| `src/display/detection.py` | `detect_displays()`: scans DRM/fbdev; `_detect_drm_displays()` returns all HDMI connectors |
| `src/display/drivers/kmsdrm.py` | KMS/DRM framebuffer driver, holds the virtual console in graphics mode while rendering |
| `src/display/console.py` | `Console`: switches the active virtual console between graphics and text mode |
| `src/display/drivers/fbdev.py` | Legacy fbdev driver |
| `src/display/drivers/i2c.py` | I2C display driver |
| `src/display/modes/clock.py` | `clock_loop()` render loop |
| `src/display/modes/weather.py` | `weather_loop()` render loop |
| `src/display/modes/gallery.py` | `gallery_loop()` render loop |
| `src/display/modes/waveform.py` | `waveform_loop()` render loop |
| `src/display/modes/screensaver.py` | `screensaver_loop()` render loop |
| `src/display/spotify.py` | `spotify_now_playing_loop()` |

---

## Docker Services

All containers use `network_mode: host` (share the host network).

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| `nginx` | `nginx:alpine` | 80 | Reverse proxy: `/api/*`, `/logs/*` → backend:8000; `/*` → frontend:3000 |
| `backend` | `compose/backend/Dockerfile` | 8000 | uvicorn: FastAPI + voice assistant main loop as background task |
| `frontend` (prod) | `compose/frontend/Dockerfile` | 3000 | nginx:alpine serving React build |
| `frontend-dev` (dev) | `compose/frontend/Dockerfile.dev` | 3000 | React dev server with hot reload, network alias "frontend" |
| `db` | `pgvector/pgvector` | 5432 | PostgreSQL + pgvector for checkpoints and memory |
| `spotify` | `compose/spotify/Dockerfile` | host | spotifyd v0.4.2 (Spotify Connect, MPRIS D-Bus primary, credential auth with zeroconf fallback) |

The backend container runs `uvicorn` which starts FastAPI (`src/backend.py`). On startup, a background task calls `src/app.py:startup()` → `main()`, which is the voice assistant's infinite listen/speak loop.

---

## Flow 1: Voice Command (end-to-end)

The main loop lives in `src/app.py:main()`.

```
app.py:main()
  │
  ├─ 1. Check silence count → idle_loop() if too many silent cycles
  │
  ├─ 2. display_state("Listening", ...) → shows "Listening..." on I2C + waveform on HDMI
  │
  ├─ 3. listen(display, state_task, stop_event)     ← common.py
  │     │
  │     ├─ Picks STT engine from settings: "litellm" or "google"
  │     │
  │     ├─ MicrophoneSource() as source              ← reads from AudioCapture's queue
  │     │    └─ _listen_with_streaming_waveform()    ← common.py
  │     │         ├─ r.listen() captures audio chunks
  │     │         ├─ Each chunk → _update_waveform_from_chunk() → WaveformMediator
  │     │         └─ Returns sr.AudioData
  │     │
  │     ├─ audio_has_speech(audio, threshold_db)     ← common.py (level, peak, then WebRTC voice check)
  │     │
  │     ├─ duck_volume()                             ← lowers Spotify if playing
  │     │
  │     ├─ STT transcription (in executor thread):
  │     │    ├─ LiteLLM: litellm.transcription(model="openai/whisper-1", file=wav)
  │     │    └─ Google:  r.recognize_google(audio)
  │     │
  │     ├─ restore_volume()
  │     └─ Returns transcribed text or None
  │
  ├─ 4. command_after_wake_word(clean_text, keyword)  ← wake_word.py
  │     ├─ A transcript that is one short phrase repeated is a transcriber hallucination and is dropped
  │     ├─ The keyword must match as a whole word
  │     └─ Returns the text after the keyword
  │
  ├─ 5. action_router(actual_text)                   ← routes.py
  │     │
  │     ├─ _get_agent() → singleton GPTHomeAgent
  │     │    └─ _initialize_persistence() if needed (PostgreSQL or in-memory)
  │     │
  │     ├─ agent.invoke(text, user_id, thread_id, service_status)
  │     │    └─ LangGraph ReAct loop: system prompt (with memories) → LLM → tool calls → response
  │     │
  │     ├─ asyncio.create_task(_background_memory_processing(...))
  │     │    └─ MemoryManager.process_conversation_background() → stores to pgvector
  │     │
  │     └─ Returns response string
  │
  ├─ 6. speak_with_display(heard_message, display)   ← "Heard: ..."
  │
  └─ 7. speak_with_display(response_message, display) ← agent's response
        │
        ├─ speak(text, stop_event, word_callback=on_word)   ← common.py
        │    ├─ Picks TTS engine from settings: "litellm", "gtts", "pyttsx3"
        │    ├─ Generates audio file (mp3/wav)
        │    ├─ Plays via: ffmpeg → aplay -D default
        │    └─ Fires word_callback(idx, word) at timed intervals during playback
        │
        └─ on_word(idx, word)                                ← common.py
             ├─ Updates I2C display: word-wrapped text, last 2 lines visible
             └─ Updates HDMI display: dm.stream_response_word(word)
```

### PyAudio Singleton Constraint

Only one PyAudio/PortAudio instance can exist. `AudioCapture` holds the singleton via `_get_pyaudio_instance()`. The `listen()` function uses `MicrophoneSource` — a queue-based reader that shares `AudioCapture`'s existing stream — instead of creating a competing `sr.Microphone()` instance. This eliminates the singleton conflict entirely; mic capture stays running throughout STT.

See: `src/common.py:MicrophoneSource`, `src/audio_capture.py:_get_pyaudio_instance()`

---

## Flow 2: Audio Capture → Waveform Visualization

```
startup() in app.py
  │
  ├─ mediator = get_waveform_mediator()          ← singleton WaveformMediator
  ├─ mediator.set_audio_detector(detector)       ← links VAD for has_voice detection
  ├─ set_mic_callback(_continuous_mic_callback)  ← routes AudioCapture output to mediator
  ├─ mediator.start(WaveformSource.MICROPHONE)
  └─ start_mic_capture()                         ← begins AudioCapture background thread

AudioCapture._capture_loop() [background thread]
  │
  ├─ Opens PyAudio stream on microphone device
  ├─ Reads CHUNK (1024 samples) in loop
  ├─ _calculate_bar_values(data) → 32 floats (scrolling RMS with adaptive gain)
  └─ callback(values) → _continuous_mic_callback(values)
                           └─ mediator.update_from_values(values)

WaveformMediator.update_from_values()       ← mediator.py
  │
  ├─ Stores values in _values (thread-safe via _data_lock)
  ├─ Sets _has_voice = max(values) > 0.02
  ├─ Throttles to ~30fps (_min_notify_interval = 0.033s)
  └─ _notify_observers(snapshot)
       │
       ├─ FullDisplayWaveformObserver.on_waveform_update(data)
       │    └─ strategy.should_render(data)? → strategy.apply_smoothing() → _smoothed_values
       │
       └─ I2CDisplayWaveformObserver.on_waveform_update(data)
            └─ strategy.should_render(data)? → strategy.apply_smoothing() → _smoothed_values

Display render loops read from observers:
  ├─ waveform_loop() reads observer.get_render_values() → draws bars on HDMI
  └─ _display_listening_waveform() reads I2C observer → draws bars on I2C
```

### Waveform Strategies

| Strategy | Mode | Behavior |
|----------|------|----------|
| `VoiceGatedStrategy` | SMART mode (HDMI) | Bars at 0 height when silent, animated when audio detected |
| `AlwaysOnStrategy` | WAVEFORM mode (HDMI) | Same as VoiceGated but dedicated full-screen waveform |
| `I2CDisplayStrategy` | I2C always | Minimum bar height 0.08 (always visible flat bars when silent) |

---

## Flow 3: Display System

### Display Detection & Initialization

```
app.py:startup()
  └─ initialize_system()                         ← common.py
       ├─ init_i2c_display()                     ← I2C display (SSD1306/SH1106)
       └─ DisplayManager.get_instance().initialize()
            │
            ├─ detect_displays()                 ← detection.py: _detect_drm_displays() returns ALL HDMI connectors
            │    └─ Each DisplayInfo has a `connector` field (e.g. "HDMI-A-1", "HDMI-A-2")
            ├─ MultiDisplayManager.detect_and_create_displays()
            │    └─ get_mirrored_display()       ← returns mirrored or single display
            ├─ DisplayFactory.auto_detect_full_display()  ← prefers connector matching cmdline.txt video= param
            │
            ├─ _load_saved_mode()                ← from settings.json: smart/clock/weather/gallery/waveform/off
            ├─ _load_screensaver_settings()
            └─ _start_mode_loop()                ← launches the render task for the current mode
```

### Display Modes

Each mode runs an async render loop at TARGET_FPS (120fps target with frame timing):

| Mode | Render loop | File |
|------|-------------|------|
| SMART | `clock_loop()` → `_render_smart_face()` (fusion: clock + waveform) at 60fps | `display/modes/clock.py` |
| CLOCK | `clock_loop()` → `_render_clock_face()` (full-screen clock) at 0.25s | `display/modes/clock.py` |
| WEATHER | `weather_loop()` | `display/modes/weather.py` |
| GALLERY | `gallery_loop()` | `display/modes/gallery.py` |
| WAVEFORM | `waveform_loop()` | `display/modes/waveform.py` |
| OFF | No render task, TTY restored | — |

SMART mode renders a fusion layout: compact clock (font 70) in the upper portion, a subtle divider, and voice-gated waveform bars in the lower portion — always visible together at 60fps. `render_waveform_bars()` in `renderers.py` accepts optional `cy` and `max_height` params for custom positioning. `show_tool_animation()` interrupts SMART mode with tool-specific animations (weather map, Spotify now-playing, timer countdown, etc.), then returns via `resume_idle()`.

### I2C Display

The I2C display (128x32 or 128x64 pixels) runs independently from the full display. It shows:
- **Header**: IP address + CPU temp (`draw_i2c_header()` in common.py)
- **Listening state**: "Listening..." text with waveform bars (`_display_listening_waveform()` in common.py)
- **TTS output**: Word-by-word text sync (`speak_with_display()` → `on_word()` callback)
- **Spotify**: Track/artist info (`i2c_display_show_spotify()` in common.py)
- **Screensaver**: Bouncing dot animation (`_i2c_display_screensaver_animation()` in common.py)

### Screensaver

Two independent screensaver systems:

**HDMI Screensaver** (`display/manager.py`):
- `_screensaver_monitor_loop()` checks every 10s
- Activates after `_screensaver_timeout` seconds of inactivity (default 300s)
- Styles: starfield, matrix, bounce, fade — rendered by `screensaver_loop()` in `display/modes/screensaver.py`
- Any `register_activity()` call deactivates it and resumes the current mode

**I2C Screensaver** (`common.py`):
- `i2c_display_check_screensaver()` called from idle loop and state display
- Separate timeout tracking via `_i2c_screensaver_last_activity`
- Simple bouncing dot animation
- `i2c_display_register_activity()` resets the timer

Both screensavers deactivate immediately when audio activity is detected (voice, keyword trigger, etc.).

---

## Flow 4: Agent System

```
routes.py:action_router(text)
  │
  ├─ _get_agent()                                ← singleton pattern
  │    ├─ _initialize_persistence()
  │    │    ├─ AsyncPostgresSaver (checkpointer) ← conversation state
  │    │    └─ AsyncPostgresStore (memory store)  ← semantic memories + pgvector embeddings
  │    │
  │    ├─ AgentConfig.from_settings()            ← model, temperature, max_tokens from settings.json
  │    └─ GPTHomeAgent(config, checkpointer, store).initialize()
  │
  ├─ agent.invoke(text, user_id, thread_id, service_status)
  │    │
  │    │  Inside GPTHomeAgent.invoke():          ← agent/core.py
  │    │
  │    ├─ _build_system_prompt(state)
  │    │    ├─ Searches memory store for relevant memories (top 5 by vector similarity)
  │    │    ├─ Builds integration status section from service_status dict
  │    │    └─ Returns system message + conversation messages
  │    │
  │    └─ self._agent.ainvoke(messages, config)
  │         │
  │         │  LangGraph ReAct loop (create_react_agent):
  │         ├─ LLM (ChatLiteLLM) decides: respond directly or call a tool
  │         ├─ If tool call → execute tool → observe result → LLM decides again
  │         ├─ Tools available: weather, spotify, lights, calendar, alarm,
  │         │   manage_memory, search_memory
  │         └─ recursion_limit=15
  │
  └─ _background_memory_processing(user_input, response, user_id)
       └─ MemoryManager.process_conversation_background()
            └─ Extracts and stores semantic/episodic memories in pgvector
```

### Tools

Each tool is a `@tool`-decorated function in `src/tools/`:

| Tool | File | External Service |
|------|------|------------------|
| `weather` | `tools/weather.py` | Open-Meteo API (no key needed) |
| `spotify` | `tools/spotify.py` | Spotify Web API via Spotipy (OAuth) |
| `lights` | `tools/lights.py` | Philips Hue Bridge (local network) |
| `calendar` | `tools/calendar.py` | CalDAV server |
| `alarm` | `tools/alarm.py` | Local (plays `contrib/alarm.wav`) |

Memory tools (`create_manage_memory_tool`, `create_search_memory_tool`) are provided by LangMem and operate on the pgvector-backed store.

---

## Flow 5: Web UI → Backend

The React frontend (`src/frontend/`) communicates with the FastAPI backend (`src/backend.py`) via the nginx reverse proxy.

### Settings Flow

```
Frontend (Settings.tsx)
  │
  ├─ Load:  POST /api/settings { action: "read" }  → returns settings.json contents
  ├─ Save:  POST /api/settings { action: "write", settings: {...} }  → writes settings.json
  └─ Hooks: useSettingsPageData() in hooks/useApi.ts (React Query)

Backend (backend.py)
  └─ @app.post("/api/settings") → reads/writes src/settings.json
```

### Event Logs (SSE)

```
Frontend (EventLogs.tsx)
  │
  ├─ Initial load: POST /logs → returns full log file contents
  └─ Live stream:  GET /logs/stream?last_line_number=N → SSE connection
       └─ Backend tails logs/events.log, sends new lines as SSE events
```

### Key API Endpoint Groups

| Group | Prefix | Examples |
|-------|--------|---------|
| Settings | `/api/settings` | Read/write settings.json |
| Audio | `/api/audio/*` | `/devices`, `/volume`, `/mic-gain`, `/input-device`, `/vad-threshold` |
| Display | `/api/display/*` | `/status`, `/mode`, `/hardware-mode`, `/rotation`, `/resolution`, `/screensaver/*` |
| Gallery | `/api/gallery/*` | `/images`, `/upload`, `/save`, `/{filename}` |
| Spotify | `/api/spotify/*` | `/auth-status`, `/auth-url`, `/auth-poll`, `/playback` |
| System | `/api/system/*` | `/stats`, `/processes`, `/info` |
| Integrations | `/connect-service`, `/disconnect-service` | Service credential management |
| Controls | `/gptRestart`, `/spotifyRestart`, `/reboot`, `/shutdown` | System control |

### Spotify Playback Control

The `POST /spotify-control` endpoint uses **MPRIS D-Bus first, Web API as fallback**:

```
spotify_control(command, query, search_type)
  │
  ├─ sp = get_spotify_user_client()           ← PKCE OAuth token from DB
  ├─ sp_search = get_client_credentials_token() ← for search API
  │
  ├─ Play with URIs:
  │    ├─ Search → get track URIs
  │    ├─ Try _mpris_open_uri(uris[0])        ← D-Bus direct to spotifyd (no device_id needed)
  │    │    └─ If success + multiple URIs: sp.start_playback(device_id, uris) to queue all
  │    └─ Fallback: _spotifyd_transfer_playback() → sp.start_playback() via Web API
  │
  ├─ Resume: _mpris_play() → fallback sp.start_playback()
  ├─ Pause:  _mpris_pause() → fallback sp.pause_playback()
  ├─ Next:   _mpris_next()  → fallback sp.next_track()
  ├─ Prev:   _mpris_previous() → fallback sp.previous_track()
  └─ Volume: _mpris_set_volume() → fallback sp.volume()
```

The MPRIS path talks directly to spotifyd over the host D-Bus system bus (both containers mount `/run/dbus`). This avoids the Spotify Web API device lookup (`sp.devices()`) which can fail if spotifyd isn't visible to the API.

---

## Flow 6: Idle Mode & Wake Detection

When no speech is detected for several consecutive cycles, the system enters idle mode to save resources.

```
app.py:main()
  │
  ├─ _consecutive_silence_count increments on each empty listen() cycle
  │
  ├─ When count >= _SILENCE_THRESHOLD_FOR_IDLE (4):
  │    └─ idle_loop(display)                     ← app.py
  │         │
  │         ├─ Stops continuous listening (saves CPU)
  │         ├─ Every _IDLE_CHECK_INTERVAL (2s):
  │         │    └─ check_audio_level_above_threshold()
  │         │         ├─ get_mic_audio(0.5)        ← reads from AudioCapture buffer
  │         │         ├─ WebRTC VAD: detect_voice() on the sample
  │         │         └─ Returns True if voice detected
  │         │
  │         ├─ If voice detected:
  │         │    ├─ register_all_display_activity() → wakes screensavers
  │         │    └─ Returns True → main loop resumes full listening
  │         │
  │         └─ i2c_display_check_screensaver()    ← may activate I2C screensaver
  │
  └─ After idle_loop returns, _consecutive_silence_count resets to 0
```

---

## Database Schema

PostgreSQL with pgvector extension. Three systems use the database:

**LangGraph Checkpoints** — conversation state persistence:
```sql
CREATE TABLE checkpoints (
    thread_id TEXT,
    checkpoint_ns TEXT,
    checkpoint_id TEXT,
    parent_checkpoint_id TEXT,
    type TEXT,
    checkpoint JSONB,
    metadata JSONB,
    PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id)
);
```

**LangMem Memory Store** — semantic memories with vector search:
```sql
CREATE TABLE store (
    prefix TEXT,       -- ("memories", user_id) namespace
    key TEXT,
    value JSONB,       -- { content: "...", summary: "..." }
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ,
    embedding VECTOR(1536),  -- text-embedding-3-small
    PRIMARY KEY (prefix, key)
);
CREATE INDEX store_embedding_idx ON store USING ivfflat (embedding vector_cosine_ops);
```

**Application Tables** — initialized in `app.py:_init_tables()`:
```sql
CREATE TABLE gallery_images (
    id SERIAL PRIMARY KEY,
    filename VARCHAR(255) UNIQUE NOT NULL,
    data BYTEA NOT NULL,
    mime_type VARCHAR(100) NOT NULL,
    size INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE app_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE integrations (
    id SERIAL PRIMARY KEY,
    name TEXT UNIQUE NOT NULL,
    fields JSONB NOT NULL DEFAULT '{}'::jsonb,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
