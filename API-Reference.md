# 🌐 API Reference

GPT Home exposes a REST API via FastAPI for the web interface and external integrations. This page documents all available endpoints, their parameters, and responses.

## Overview

The FastAPI application is defined in `src/backend.py` and serves:
- React frontend (SPA)
- Settings management
- Event log streaming
- Integration management (Spotify, Hue, CalDAV, etc.)
- System control endpoints

```
┌────────────────────────────────────────────────────────────────────────┐
│                         FastAPI Backend                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐ │
│  │   Static Files  │  │   API Routes    │  │   SSE Streaming         │ │
│  │                 │  │                 │  │                         │ │
│  │ /static/*       │  │ /api/settings   │  │ /logs/stream            │ │
│  │ /favicon.ico    │  │ /logs           │  │                         │ │
│  │ /robot.gif      │  │ /connect-*      │  │ Server-Sent Events      │ │
│  │ /* (React SPA)  │  │ /spotify-*      │  │ Real-time log updates   │ │
│  └─────────────────┘  │ /hue-*          │  └─────────────────────────┘ │
│                       │ /calendar-*     │                              │
│                       └─────────────────┘                              │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

## Base URL

- **Local network:** `http://gpt-home.local` or `http://<ip-address>`
- **Default port:** 80 (handled by uvicorn via supervisor)

---

## Settings Endpoints

### POST /api/settings

Read or update application settings.

**Read Settings:**
```json
// Request
{
  "action": "read"
}

// Response
{
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 1024,
  "keyword": "hey gpt",
  "sayHeard": "true",
  "custom_instructions": "",
  "dark_mode": "false",
  "litellm_api_key": "sk-..."
}
```

**Update Settings:**
```json
// Request
{
  "action": "update",
  "data": {
    "model": "claude-3-haiku-20240307",
    "temperature": 0.5,
    "litellm_api_key": "sk-ant-..."
  }
}

// Response - Same as read, with updated values
```

### POST /api/settings/dark-mode

Toggle dark mode for the web interface.

```json
// Request (optional - toggle)
{
  "darkMode": true
}

// Response
{
  "success": true,
  "darkMode": "true"
}
```

### POST /availableModels

Get list of all models supported by LiteLLM.

```json
// Response
{
  "models": [
    "gpt-4o-mini",
    "gpt-4o",
    "claude-3-haiku-20240307",
    "gemini/gemini-1.5-flash",
    ...
  ]
}
```

### POST /updateModel

Change the active AI model.

```json
// Request
{
  "model_id": "claude-3-haiku-20240307"
}

// Response
{
  "model": "claude-3-haiku-20240307"
}
```

---

## Event Logs Endpoints

### POST /logs

Get complete event logs.

```json
// Response
{
  "log_data": "INFO: Application started...\nSUCCESS: Processed query...\n..."
}
```

### POST /new-logs

Get new log entries since last check.

```json
// Request query parameter
?last_line_number=150

// Response
{
  "last_logs": ["INFO: New log entry 1", "SUCCESS: New log entry 2"],
  "new_last_line_number": 152
}
```

### GET /logs/stream

Server-Sent Events (SSE) stream for real-time log updates.

```
Event: message
Data: {"content": "INFO: Log entry", "type": "info"}

Event: ping
Data: ""  (heartbeat every 15 seconds)
```

**JavaScript Client:**
```javascript
const eventSource = new EventSource('/logs/stream?last_line_number=0');

eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(`[${data.type}] ${data.content}`);
};

eventSource.addEventListener('ping', () => {
  console.log('Heartbeat received');
});
```

### POST /clear-logs

Clear all event logs.

```json
// Response
"Logs cleared"
```

---

## Memory Management

### POST /clearMemory

Clear all conversation history and stored memories. This is irreversible.

```json
// Response (success)
{
  "success": true,
  "message": "Memory cleared successfully"
}

// Response (error)
{
  "success": false,
  "message": "Error description"
}
```

**What gets cleared:**
- `checkpoints` - Conversation state history
- `checkpoint_blobs` - Checkpoint binary data
- `checkpoint_writes` - Checkpoint write records
- `store` - All semantic and episodic memories

### GET /speechCapabilities

Get current TTS/STT capabilities based on API key provider.

```json
// Response
{
  "provider": "openai",      // Detected provider or null
  "tts_available": true,     // LiteLLM TTS support
  "stt_available": true      // LiteLLM STT support
}
```

---

## Integration Management

### POST /connect-service

Connect a third-party service by providing credentials.

**Spotify:**
```json
// Request
{
  "name": "spotify",
  "fields": {
    "CLIENT ID": "your-client-id",
    "CLIENT SECRET": "your-client-secret",
    "USERNAME": "spotify-username",
    "PASSWORD": "spotify-password"
  }
}

// Response
{
  "success": true,
  "redirect_url": "https://accounts.spotify.com/authorize?..."
}
```

**OpenWeather:**
```json
// Request
{
  "name": "openweather",
  "fields": {
    "API KEY": "your-api-key"
  }
}

// Response
{
  "success": true
}
```

**Philips Hue:**
```json
// Request
{
  "name": "philipshue",
  "fields": {
    "BRIDGE IP ADDRESS": "192.168.1.100"
  }
}

// Response
{
  "success": true
}
// Note: Requires pressing bridge button within 30 seconds
```

**CalDAV:**
```json
// Request
{
  "name": "caldav",
  "fields": {
    "URL": "https://caldav.server.com/dav/",
    "USERNAME": "user",
    "PASSWORD": "password"
  }
}

// Response
{
  "success": true
}
```

### POST /disconnect-service

Disconnect a third-party service.

```json
// Request
{
  "name": "spotify"  // or "openweather", "philipshue", "caldav"
}

// Response
{
  "success": true
}
```

### POST /get-service-statuses

Check connection status of all services.

```json
// Response
{
  "statuses": {
    "Spotify": true,
    "OpenWeather": true,
    "PhilipsHue": false,
    "CalDAV": true
  }
}
```

---

## Spotify Endpoints

### GET /api/callback

OAuth callback for Spotify authorization (redirects to home after success).

### POST /spotify-token-exists

Check if Spotify token is stored.

```json
// Response
{
  "token_exists": true
}
```

### POST /reauthorize-spotify

Get new authorization URL for Spotify.

```json
// Response
{
  "redirect_url": "https://accounts.spotify.com/authorize?..."
}
```

### POST /spotify-control

Control Spotify playback.

```json
// Request - Play/Pause
{
  "text": "pause"
}

// Request - Search and play
{
  "text": "play bohemian rhapsody"
}

// Request - Skip
{
  "text": "next song"
}

// Response
{
  "message": "Paused music.",
  "data": { /* current playback info */ }
}
```

### POST /spotify-queue

Get current playback queue.

```json
// Response
{
  "queue": [
    {"name": "Song 1", "artist": "Artist 1"},
    {"name": "Song 2", "artist": "Artist 2"}
  ]
}
```

---

## Philips Hue Endpoints

### POST /hue-lights

Get list of all lights.

```json
// Response
{
  "lights": {
    "1": {"name": "Living Room", "on": true, "bri": 254},
    "2": {"name": "Bedroom", "on": false, "bri": 100}
  }
}
```

### POST /hue-control

Control Hue lights.

```json
// Request - Turn on
{
  "action": "on",
  "group": 0  // 0 = all lights
}

// Request - Set color
{
  "action": "color",
  "color": "blue",
  "group": 0
}

// Request - Set brightness
{
  "action": "brightness",
  "value": 75,  // 0-100
  "group": 0
}

// Response
{
  "success": true
}
```

---

## Calendar Endpoints

### POST /calendar-events

Get upcoming calendar events.

```json
// Request
{
  "days": 30  // optional, default 30
}

// Response
{
  "events": [
    {
      "summary": "Meeting",
      "start": "2024-01-15T14:00:00",
      "end": "2024-01-15T15:00:00"
    }
  ]
}
```

### POST /calendar-add-event

Create a new calendar event.

```json
// Request
{
  "summary": "Team Meeting",
  "start": "2024-01-15T14:00:00",
  "end": "2024-01-15T15:00:00"
}

// Response
{
  "success": true
}
```

### POST /calendar-tasks

Get tasks/todos.

```json
// Response
{
  "tasks": [
    {"summary": "Buy groceries", "status": "NEEDS-ACTION"},
    {"summary": "Call mom", "status": "COMPLETED"}
  ]
}
```

---

## Weather Endpoints

### POST /weather

Get current weather for a location.

```json
// Request
{
  "location": "New York"  // optional - auto-detects if not provided
}

// Response
{
  "temperature": 72,
  "condition": "Sunny",
  "humidity": 45,
  "location": "New York, NY"
}
```

---

## Display Endpoints

GPT Home supports TFT LCD and OLED displays with multiple display modes.

### GET /api/display/status

Get current display status and capabilities.

```json
// Response
{
  "available": true,
  "displays": [
    {
      "type": "tft_lcd",
      "width": 320,
      "height": 240,
      "interface": "spi"
    }
  ],
  "active": true,
  "current_mode": "smart"
}
```

### POST /api/display/mode

Set the display mode.

```json
// Request
{
  "mode": "smart"  // smart, clock, weather, gallery, waveform, or off
}

// Response
{
  "success": true,
  "mode": "smart"
}
```

**Available Modes:**

| Mode | Description |
|------|-------------|
| `smart` | Context-aware display (shows relevant info based on activity) |
| `clock` | Digital clock display |
| `weather` | Current weather conditions |
| `gallery` | Rotating image slideshow |
| `waveform` | Audio waveform visualization |
| `off` | Display off (blank screen) |

### POST /api/display/test

Display a test message on the screen.

```json
// Response
{
  "success": true,
  "message": "Test message displayed"
}
```

### POST /api/display/gallery/upload

Upload an image to the gallery. Accepts multipart form data.

```
Content-Type: multipart/form-data
Field: file (image file)
```

```json
// Response
{
  "success": true,
  "name": "image.jpg",
  "path": "/path/to/gallery/image.jpg",
  "size": 102400
}
```

### DELETE /api/display/gallery/{filename}

Delete an image from the gallery.

```json
// Response
{
  "success": true,
  "message": "Image deleted"
}
```

### POST /api/display/refresh

Re-detect displays and reinitialize the display manager.

```json
// Response
{
  "success": true,
  "message": "Display manager reinitialized"
}
```

### POST /api/display/power-on

Attempt to power on the display (useful for HDMI standby recovery).

```json
// Response
{
  "success": true,
  "message": "Power-on signal sent"
}
```

### GET /api/display/debug

Get detailed display debug information for troubleshooting.

```json
// Response
{
  "framebuffers": ["/dev/fb0"],
  "drm_connectors": [
    {"name": "HDMI-A-1", "status": "connected"}
  ],
  "dri_devices": ["/dev/dri/card0", "/dev/dri/card1"],
  "hdmi_config": {
    "hdmi_force_hotplug": "1",
    "hdmi_drive": "2"
  }
}
```

---

## Audio Endpoints

### GET /api/audio/devices

Get list of available audio output devices.

```json
// Response
{
  "success": true,
  "devices": [
    {
      "id": "hw:0,0",
      "name": "bcm2835 Headphones",
      "type": "alsa"
    },
    {
      "id": "hw:1,0",
      "name": "USB Audio Device",
      "type": "alsa"
    }
  ],
  "current": "hw:0,0"
}
```

### POST /api/audio/device

Set the audio output device.

```json
// Request
{
  "device": "hw:1,0"
}

// Response
{
  "success": true,
  "current": "hw:1,0"
}
```

### GET /api/audio/volume

Get current audio volume level.

```json
// Response
{
  "success": true,
  "volume": 75
}
```

### POST /api/audio/volume

Set audio volume level.

```json
// Request
{
  "volume": 80
}

// Response
{
  "success": true,
  "volume": 80
}
```

---

## System Control Endpoints

### POST /get-local-ip

Get the device's local IP address.

```json
// Response
{
  "ip": "192.168.1.50"
}
```

### POST /gptRestart

Restart the GPT Home application container. Triggers a graceful shutdown of the app process, and Docker's `restart: unless-stopped` policy automatically restarts the container.

```json
// Response
{
  "success": true
}
```

### POST /spotifyRestart

Restart the Spotifyd container via Docker.

```json
// Response
{
  "success": true
}
```

### POST /reboot

Reboot the Raspberry Pi host system (requires privileged container).

```json
// Response
{
  "success": true
}
```

### POST /shutdown

Shutdown the Raspberry Pi host system (requires privileged container).

```json
// Response
{
  "success": true
}
```

---

## Password Protection

### POST /hashPassword

Hash a password for storage.

```json
// Request
{
  "password": "mypassword"
}

// Response
{
  "success": true,
  "hashedPassword": "sha256-hash-here"
}
```

### POST /getHashedPassword

Get the stored password hash.

```json
// Response
{
  "success": true,
  "hashedPassword": "sha256-hash-here"
}
```

### POST /setHashedPassword

Set a new password hash directly.

```json
// Request
{
  "hashedPassword": "sha256-hash-here"
}

// Response
{
  "success": true
}
```

### POST /changePassword

Change password with old password verification.

```json
// Request
{
  "oldPassword": "current-password",
  "newPassword": "new-password"
}

// Response (success)
{
  "success": true
}

// Response (error)
HTTP 401: "Incorrect password"
```

---

## Error Handling

All endpoints return errors in a consistent format:

```json
{
  "error": "Error description",
  "traceback": "Full traceback (in debug mode)"
}
```

HTTP Status Codes:
- `200` - Success
- `400` - Bad Request (invalid input)
- `401` - Unauthorized (password required)
- `404` - Not Found
- `500` - Internal Server Error

---

## CORS and Headers

The FastAPI app is configured for local network access:

```python
app = FastAPI()

# Static files served from React build
app.mount("/static", StaticFiles(directory="frontend/build/static"))

# SSE streaming headers
headers={
    "Cache-Control": "no-cache, no-store, must-revalidate",
    "Connection": "keep-alive",
    "X-Accel-Buffering": "no",  # Disable nginx buffering
}
```

---

## Action Router Interface

The main entry point for voice commands (internal):

```python
# src/routes.py
async def action_router(
    text: str,
    user_id: str = "default",
    thread_id: Optional[str] = None
) -> str:
    """
    Main entry point for processing user requests.
    
    Routes the text through the LangGraph agent which will:
    1. Search relevant memories for context
    2. Determine the appropriate tool(s) to use
    3. Execute the action
    4. Optionally save new memories
    5. Return the response
    """
```

This is called internally by `app.py` after voice recognition, not exposed as an HTTP endpoint.

---

## Next Steps

- See [Hardware Setup](Hardware-Setup) for Raspberry Pi configuration
- Check [Configuration](Configuration) for environment variables
- Explore [Development Guide](Development-Guide) for local development
