# 🏗️ Architecture

This page provides a comprehensive overview of GPT Home's system architecture, including component interactions, data flow, and design patterns used.

## System Overview

GPT Home follows a modular, layered architecture designed for extensibility and maintainability.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PRESENTATION LAYER                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Voice I/O      │  │  Web Interface  │  │  Display Manager            │  │
│  │  ┌───────────┐  │  │  (React SPA)    │  │  (TFT LCD / HDMI / I2C)     │  │
│  │  │ Mic (STT) │  │  │                 │  │                             │  │
│  │  │ Speaker   │  │  │  Settings       │  │  Modes: Smart, Clock,       │  │
│  │  │ (TTS/gTTS)│  │  │  Event Logs     │  │  Weather, Gallery, Waveform │  │
│  │  └───────────┘  │  │  Integrations   │  │  Auto-detect + Factory      │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              APPLICATION LAYER                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                        FastAPI Backend (backend.py)                 │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │    │
│  │  │ /api/*      │  │ /logs       │  │ /spotify-*  │  │ /hue-*     │  │    │
│  │  │             │  │ /logs/stream│  │ /calendar-* │  │ /weather   │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│  ┌─────────────────────────────────▼──────────────────────────────────┐    │
│  │                     Action Router (routes.py)                       │    │
│  │                                                                     │    │
│  │   action_router(text, user_id, thread_id) -> str                    │    │
│  │                                                                     │    │
│  │   • Initializes persistence (PostgreSQL/InMemory)                   │    │
│  │   • Creates/retrieves singleton agent instance                      │    │
│  │   • Invokes agent with user input                                   │    │
│  │   • Triggers background memory processing                           │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                                AGENT LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    GPTHomeAgent (agent/core.py)                     │    │
│  │                                                                     │    │
│  │  ┌─────────────┐    ┌──────────────┐    ┌────────────────────────┐  │    │
│  │  │ AgentConfig │    │ LangGraph    │    │ LangMem Memory Tools   │  │    │
│  │  │             │───▶│ ReAct Agent │◀───│ create_manage_memory  │   │    │
│  │  │ • model     │    │              │    │ create_search_memory   │  │    │
│  │  │ • temp      │    │ ChatLiteLLM  │    └────────────────────────┘  │    │
│  │  │ • max_tok   │    └──────┬───────┘                                │    │
│  │  └─────────────┘           │                                        │    │
│  │                            ▼                                        │    │
│  │  ┌──────────────────────────────────────────────────────────────┐   │    │
│  │  │                      Tool Registry                           │   │    │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────┐ │   │    │
│  │  │  │ Weather  │ │ Spotify  │ │  Lights  │ │ Calendar │ │Alarm│ │   │    │
│  │  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └─────┘ │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PERSISTENCE LAYER                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌────────────────────────┐    ┌────────────────────────────────────────┐   │
│  │  AsyncPostgresSaver    │    │  AsyncPostgresStore                    │   │
│  │  (Checkpointer)        │    │  (Memory Store)                        │   │
│  │                        │    │                                        │   │
│  │  • Conversation state  │    │  • Semantic memories (user prefs)      │   │
│  │  • Thread continuity   │    │  • Episodic memories (interactions)    │   │
│  │  • Message history     │    │  • Vector embeddings (pgvector)        │   │
│  └───────────┬────────────┘    └───────────────────┬────────────────────┘   │
│              │                                      │                       │
│              └──────────────────┬───────────────────┘                       │
│                                 ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │              PostgreSQL + pgvector Extension                        │    │
│  │                                                                     │    │
│  │   • checkpoints table - LangGraph conversation state                │    │
│  │   • store table - LangMem semantic memory storage                   │    │
│  │   • Vector similarity search (cosine distance)                      │    │
│  │   • Embedding index (1536 dims for text-embedding-3-small)          │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Docker Services Architecture

GPT Home uses a **microservices architecture** with Docker Compose profiles:

### Production Profile (`COMPOSE_PROFILES=prod` - default)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        Docker Compose Network                                │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────┐       ┌─────────────────┐                            │
│  │   nginx            │       │   spotify       │  ◀── network_mode: host    │
│  │   (Reverse         │       │   + Avahi       │      (for mDNS discovery)  │
│  │    Proxy)          │       │                 │                            │
│  │   Port 80          │       │   Spotify       │                            │
│  │                    │       │   Connect +     │                            │
│  │   Routes:          │       │   gpt-home.local│                            │
│  │   /api/* → backend │       └─────────────────┘                            │
│  │   /logs/*→ backend │                                                      │
│  │   /* → frontend:80 │                                                      │
│  └────────┬───────────┘                                                      │
│           │                                                                  │
│           ├────────────────────────────────┐                                 │
│           ▼                                ▼                                │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐           │
│  │   db            │    │   backend       │    │   frontend      │           │
│  │   (PostgreSQL)  │    │   (Voice +      │    │   (Static       │           │
│  │                 │    │    Backend)     │    │    Frontend)    │           │
│  │   pgvector/     │◀──│                 │    │                 │            │
│  │   pgvector      │    │   app.py +      │    │   React build   │           │
│  │                 │    │   backend.py    │    │   served via    │           │
│  │   Volume:       │    │   Port 8000     │    │   nginx:alpine  │           │
│  │   postgres-data │    │                 │    │   Port 80       │           │
│  │                 │    │   compose/app/  │    │   compose/web/  │           │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘           │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Development Profile (`COMPOSE_PROFILES=dev`)

```
┌───────────────────────────────────────────────────────────────────────────┐
│                        Docker Compose Network                             │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌────────────────────┐       ┌─────────────────┐                         │
│  │   nginx            │       │   spotify       │ ◀── network_mode: host  │
│  │   (Reverse         │       │   + Avahi       │     (for mDNS discovery)│
│  │    Proxy)          │       │                 │                         │
│  │   Port 80          │       └─────────────────┘                         │
│  │                    │                                                   │
│  │   Routes:          │                                                   │
│  │   /api/* → backend │                                                   │
│  │   /logs/*→ backend │                                                   │
│  │   /* → frontend:80 │  ◀── frontend-dev has alias "frontend"            │
│  └────────┬───────────┘                        in Docker network          │
│           │                                                               │
│           ├────────────────────────────────┐                              │
│           ▼                                ▼                             │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐    │
│  │   db            │    │   backend       │    │   frontend-dev      │    │
│  │   (PostgreSQL)  │    │   (Voice +      │    │  (alias: "frontend")│    │
│  │                 │    │    Backend)     │    │                     │    │
│  │   pgvector      │ ◀──│                │     │   React Dev Server │     │
│  │                 │    │   app.py +      │    │   Port 80 (internal)│    │
│  │                 │    │   backend.py    │    │                     │    │
│  │                 │    │   Port 8000     │    │   Volume: ./src/    │    │
│  │                 │    │                 │    │   frontend mounted  │    │
│  │                 │    │                 │    │   for hot reload    │    │
│  └─────────────────┘    └─────────────────┘    └─────────────────────┘    │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

### Service Details

| Service | Image/Dockerfile | Port | Purpose | Profile |
|---------|------------------|------|---------|---------|
| `db` | `pgvector/pgvector:0.8.1-pg18-trixie` | 5432 (internal) | PostgreSQL + pgvector for memory storage | always |
| `nginx` | `nginx:alpine` | 80 (exposed) | Reverse proxy: routes API→backend:8000, static→frontend:80 | always |
| `backend` | `compose/app/Dockerfile` | 8000 (internal) | Single uvicorn process: FastAPI backend imports and runs voice assistant as background task | always |
| `frontend` | `compose/web/Dockerfile` | 80 (internal) | Pre-built React static files via nginx | `prod` only |
| `frontend-dev` | `compose/web/Dockerfile.dev` | 80 (internal) | React dev server with hot reload, network alias "frontend" | `dev` only |
| `spotifyd` | `compose/spotifyd/Dockerfile` | host network | Spotify Connect + Avahi mDNS (gpt-home.local) | always |

### Nginx Routing Rules

| Path Pattern | Destination | Purpose |
|--------------|-------------|---------|
| `/api/*` | `backend:8000` | API endpoints (display, audio, dark-mode) |
| `/logs/stream` | `backend:8000` | SSE event log streaming |
| `/logs`, `/chat` | `backend:8000` | Backend API endpoints |
| `/gptRestart`, `/spotifyRestart` | `backend:8000` | System control endpoints |
| `/spotify-control` | `backend:8000` | Spotify playback control |
| `/connect-service`, `/disconnect-service` | `backend:8000` | Service management |
| `/health` | Static 200 OK | Nginx healthcheck |
| `/*` (default) | `frontend:80` | React frontend (prod: nginx, dev: dev-server) |

---

## Component Interaction Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           Main Loop (app.py)                             │
│                                                                          │
│   while True:                                                            │
│       1. Display "Listening" on I2C display                              │
│       2. listen() → text via SpeechRecognition                           │
│       3. Check for keyword ("computer")                                  │
│       4. Extract actual query                                            │
│       5. action_router(query) → response                                 │
│       6. speak_with_display(response) → synchronized output              │
│                                                                          │
└────────────────────────────────────┬─────────────────────────────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
                    ▼               ▼                ▼
          ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐
          │   listen()  │  │   speak()   │  │  action_router  │
          │             │  │             │  │                 │
          │ Microphone  │  │ LiteLLM/    │  │  LangGraph      │
          │ → LiteLLM/  │  │ gTTS/pyttsx │  │  Agent          │
          │ Google STT  │  │ → Speaker   │  │                 │
          └─────────────┘  └─────────────┘  └────────┬────────┘
                                                     │
                              ┌──────────────────────┤
                              │                      │
                              ▼                     ▼
                    ┌─────────────────┐     ┌─────────────────┐
                    │  Tool Selection │     │ Memory Search   │
                    │                 │     │                 │
                    │  ReAct Loop:    │     │  Semantic query │
                    │  Think → Act →  │     │  on pgvector    │
                    │  Observe        │     │                 │
                    └────────┬────────┘     └─────────────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                ▼                 ▼
     ┌──────────┐     ┌──────────┐     ┌──────────┐
     │ Weather  │     │ Spotify  │     │ Calendar │
     │          │     │          │     │          │
     │ Open-    │     │ Spotipy  │     │ CalDAV   │
     │ Meteo    │     │ API      │     │ Client   │
     └──────────┘     └──────────┘     └──────────┘
```

---

## Design Patterns Used

GPT Home implements several software design patterns for maintainability:

### 1. Singleton Pattern
The agent instance is created once and reused:

```python
# routes.py
_agent_instance: Optional[GPTHomeAgent] = None

async def _get_agent() -> GPTHomeAgent:
    global _agent_instance
    if _agent_instance is None:
        # Create and initialize once
        _agent_instance = GPTHomeAgent(config, checkpointer, store)
    return _agent_instance
```

### 2. Factory Pattern
Agent and memory store creation via factory functions:

```python
# agent/core.py
async def create_agent(config: Optional[AgentConfig] = None) -> GPTHomeAgent:
    """Factory function to create and initialize an agent."""
    ...

# memory/store.py
async def create_memory_store(database_url: Optional[str] = None) -> BaseStore:
    """Factory to create PostgreSQL or in-memory store."""
    ...
```

### 3. Builder Pattern
Fluent configuration building:

```python
# agent/config.py
config = AgentConfig.builder() \
    .with_model("gpt-4o-mini") \
    .with_temperature(0.7) \
    .with_max_tokens(1024) \
    .with_database_url("postgresql://...") \
    .build()
```

### 4. Strategy Pattern
Tool selection based on user intent:

```python
# tools/registry.py
class ToolRegistry:
    """Registry pattern for managing tools."""
    
    def get_by_category(self, category: str) -> List[Tool]:
        """Get tools by category (strategy selection)."""
        ...
```

### 5. Facade Pattern
Simplified memory management interface:

```python
# memory/manager.py
class MemoryManager:
    """Facade for semantic and episodic memory operations."""
    
    async def add_semantic_memory(self, content: str, user_id: str):
        """Simple interface hiding LangMem complexity."""
        ...
```

### 6. Strategy Pattern (Audio Detection)
Centralized audio activity detection with pluggable strategies:

```python
# audio_activity.py
class AudioActivityDetector:
    """Singleton detector with configurable detection strategies."""
    
    def __init__(self):
        self._strategies = {
            DetectionStrategy.RMS: RMSDetectionStrategy(),
            DetectionStrategy.PEAK: PeakDetectionStrategy(),
            DetectionStrategy.WINDOWED_PEAK: WindowedPeakDetectionStrategy(),
            DetectionStrategy.WEBRTC_VAD: WebRTCVADStrategy(),  # Voice detection
        }
    
    def set_strategy(self, strategy: DetectionStrategy) -> None:
        self._active_strategy = strategy
    
    def analyze(self, audio_data: bytes, sample_width: int) -> AudioMetrics:
        return self._strategies[self._active_strategy].detect(...)
```

### 7. Template Method Pattern
Abstract base class for agents:

```python
# agent/core.py
class BaseAgent(ABC):
    @abstractmethod
    async def invoke(self, text: str, **kwargs) -> str:
        pass
    
    @abstractmethod
    async def stream(self, text: str, **kwargs):
        pass
```

---

## Data Flow: Voice Command Processing

```
┌─────────┐    ┌──────────┐    ┌────────────┐    ┌───────────┐
│  User   │──▶│ listen() │───▶│   Check    │──▶│ Extract   │
│ Speaks  │    │          │    │  Keyword   │    │  Query    │
└─────────┘    └──────────┘    └────────────┘    └─────┬─────┘
                                                       │
                                                       ▼
┌─────────┐    ┌──────────────────┐    ┌────────────┐    ┌───────────┐
│ Output  │◀──│ speak()           │◀──│ Background │◀──│  Agent    │
│ to User │    │update_i2c_display│    │  Memory    │    │  Invoke   │
└─────────┘    └──────────────────┘    │  Process   │    └───────────┘
                                       └────────────┘
```

### Step-by-Step Flow

1. **Voice Input** (`common.py`, `audio_activity.py`)
   - `listen()` captures audio via microphone with streaming waveform
   - `_listen_with_streaming_waveform()` handles real-time waveform updates
   - Activity registered on ALL displays (I2C + HDMI) when speech detected
   - Screensaver deactivates immediately when audio activity is detected
   - `AudioActivityDetector` analyzes audio for speech using configurable strategies
   - VAD (Voice Activity Detection) filters silence before STT
   - Uses LiteLLM (Whisper) or Google Speech Recognition for STT
   - Returns transcribed text

2. **Waveform Display Integration** (`waveform/`, `display/manager.py`)
   - `WaveformMediator` is the single source of truth for waveform data
   - `FullDisplayWaveformObserver` and `I2CDisplayWaveformObserver` subscribe to updates
   - Strategies control rendering behavior: `VoiceGatedStrategy` (SMART mode), `AlwaysOnStrategy` (WAVEFORM mode), `I2CDisplayStrategy`
   - SMART mode shows waveform only when voice detected; WAVEFORM mode always shows audio
   - I2C display always shows waveform with flat bars when silent (except during Spotify)

3. **Keyword Detection** (`app.py`)
   - Checks if "computer" (configurable) is in text
   - Extracts the actual query after keyword
   - Message immediately sent to agent via `action_router()` as async task

4. **Agent Processing** (`routes.py`, `agent/core.py`)
   - `action_router()` is the main entry point
   - Agent searches memory for relevant context
   - ReAct loop: Think → Select Tool → Execute → Observe
   - Returns response string

5. **Background Memory** (`routes.py`)
   - Non-blocking task extracts memories
   - Stores semantic/episodic memories in PostgreSQL

6. **Output** (`common.py`)
   - `speak_with_display()` handles synchronized speech + I2C display output
   - Words appear on I2C display as they are spoken (word-by-word sync)
   - Supports all TTS engines: LiteLLM, gTTS, pyttsx3
   - pyttsx3 uses native word callbacks for exact sync
   - LiteLLM/gTTS use audio duration-based timing via mutagen
   - Screensaver protection layer prevents display burn-in after inactivity

---

## Database Schema

PostgreSQL with pgvector stores both checkpoints and memories:

```sql
-- LangGraph Checkpoints (conversation state)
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

-- LangMem Memory Store (semantic search)
CREATE TABLE store (
    prefix TEXT,
    key TEXT,
    value JSONB,
    created_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ,
    embedding VECTOR(1536),  -- pgvector
    PRIMARY KEY (prefix, key)
);

-- Vector similarity index
CREATE INDEX store_embedding_idx 
ON store USING ivfflat (embedding vector_cosine_ops);
```

---

## Next Steps

- Learn about the [Agent System](Agent-System) in detail
- Explore the [Memory System](Memory-System)
- See all available [Tools](Tools-Reference)
