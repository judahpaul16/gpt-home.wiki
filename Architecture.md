# 🏗️ Architecture

This page provides a comprehensive overview of GPT Home's system architecture, including component interactions, data flow, and design patterns used.

## System Overview

GPT Home follows a modular, layered architecture designed for extensibility and maintainability.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PRESENTATION LAYER                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Voice I/O      │  │  Web Interface  │  │  OLED Display               │  │
│  │  ┌───────────┐  │  │  (React SPA)    │  │  (SSD1306 128x32)           │  │
│  │  │ Mic (STT) │  │  │                 │  │                             │  │
│  │  │ Speaker   │  │  │  Settings       │  │  - IP Address               │  │
│  │  │ (TTS/gTTS)│  │  │  Event Logs     │  │  - CPU Temp                 │  │
│  │  └───────────┘  │  │  Integrations   │  │  - Status Messages          │  │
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
│  │  │ /settings   │  │ /logs       │  │ /spotify-*  │  │ /hue-*     │  │    │
│  │  │ /api/*      │  │ /logs/stream│  │ /calendar-* │  │ /weather   │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│  ┌─────────────────────────────────▼───────────────────────────────────┐    │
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
┌───────────────────────────────────────────────────────────────────────────┐
│                        Docker Compose Network                             │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────┐       ┌─────────────────┐                            │
│  │   nginx         │       │   spotifyd      │  ◀── network_mode: host   │
│  │   (Reverse      │       │   + Avahi       │      (for mDNS discovery)  │
│  │    Proxy)       │       │                 │                            │
│  │   Port 80       │       │   Spotify       │                            │
│  │                 │       │   Connect +     │                            │
│  │   Routes:       │       │   gpt-home.local│                            │
│  │   /api/* → app  │       └─────────────────┘                            │
│  │   /logs/*→ app  │                                                      │
│  │   /settings→app │                                                      │
│  │   /* → web:80   │                                                      │
│  └────────┬────────┘                                                      │
│           │                                                               │
│           ├────────────────────────────────┐                              │
│           ▼                                ▼                              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐        │
│  │   db            │    │   app           │    │   web           │        │
│  │   (PostgreSQL)  │    │   (Voice +      │    │   (Static       │        │
│  │                 │    │    Backend)     │    │    Frontend)    │        │
│  │   pgvector/     │◀──│                 │    │                 │        │
│  │   pgvector      │    │   app.py +      │    │   React build   │        │
│  │                 │    │   backend.py    │    │   served via    │        │
│  │   Volume:       │    │   Port 8000     │    │   nginx:alpine  │        │
│  │   postgres-data │    │                 │    │   Port 80       │        │
│  │                 │    │   compose/app/  │    │   compose/web/  │        │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘        │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

### Development Profile (`COMPOSE_PROFILES=dev`)

```
┌───────────────────────────────────────────────────────────────────────────┐
│                        Docker Compose Network                             │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────┐       ┌─────────────────┐                            │
│  │   nginx         │       │   spotifyd      │  ◀── network_mode: host   │
│  │   (Reverse      │       │   + Avahi       │      (for mDNS discovery)  │
│  │    Proxy)       │       │                 │                            │
│  │   Port 80       │       └─────────────────┘                            │
│  │                 │                                                      │
│  │   Routes:       │                                                      │
│  │   /api/* → app  │                                                      │
│  │   /logs/*→ app  │                                                      │
│  │   /settings→app │                                                      │
│  │   /* → web:80   │  ◀── web-dev has alias "web" in Docker network      │
│  └────────┬────────┘                                                      │
│           │                                                               │
│           ├────────────────────────────────┐                              │
│           ▼                                ▼                              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐    │
│  │   db            │    │   app           │    │   web-dev           │    │
│  │   (PostgreSQL)  │    │   (Voice +      │    │   (alias: "web")    │    │
│  │                 │    │    Backend)     │    │                     │    │
│  │   pgvector      │◀──│                 │    │   React Dev Server  │    │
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
| `nginx` | `nginx:alpine` | 80 (exposed) | Reverse proxy: routes API→app:8000, static→web:80 | always |
| `app` | `compose/app/Dockerfile` | 8000 (internal) | Voice assistant (app.py) + FastAPI backend (backend.py) | always |
| `web` | `compose/web/Dockerfile` | 80 (internal) | Pre-built React static files via nginx | `prod` only |
| `web-dev` | `compose/web/Dockerfile.dev` | 80 (internal) | React dev server with hot reload, network alias "web" | `dev` only |
| `spotifyd` | `compose/spotifyd/Dockerfile` | host network | Spotify Connect + Avahi mDNS (gpt-home.local) | always |

### Nginx Routing Rules

| Path Pattern | Destination | Purpose |
|--------------|-------------|---------|
| `/api/*` | `app:8000` | API endpoints (callback, dark-mode) |
| `/logs/stream` | `app:8000` | SSE event log streaming |
| `/logs`, `/settings`, `/chat` | `app:8000` | Backend API endpoints |
| `/get-local-ip`, `/gptRestart`, `/spotifyRestart` | `app:8000` | System control endpoints |
| `/spotify-*`, `/reauthorize-spotify` | `app:8000` | Spotify integration |
| `/connect-service`, `/disconnect-service` | `app:8000` | Service management |
| `/health` | Static 200 OK | Nginx healthcheck |
| `/*` (default) | `web:80` | React frontend (prod: nginx, dev: dev-server) |

---

## Component Interaction Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           Main Loop (app.py)                             │
│                                                                          │
│   while True:                                                            │
│       1. Display "Listening" on OLED                                     │
│       2. listen() → text via SpeechRecognition                           │
│       3. Check for keyword ("hey gpt")                                   │
│       4. Extract actual query                                            │
│       5. action_router(query) → response                                 │
│       6. speak_with_display(response) → synchronized output              │
│                                                                          │
└────────────────────────────────────┬─────────────────────────────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                │
                    ▼                ▼                ▼
          ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐
          │   listen()  │  │   speak()   │  │  action_router  │
          │             │  │             │  │                 │
          │ Microphone  │  │ LiteLLM/    │  │  LangGraph      │
          │ → LiteLLM/  │  │ gTTS/pyttsx │  │  Agent          │
          │ Google STT  │  │ → Speaker   │  │                 │
          └─────────────┘  └─────────────┘  └────────┬────────┘
                                                     │
                              ┌───────────────────────┤
                              │                       │
                              ▼                       ▼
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
           ▼                 ▼                 ▼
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

### 6. Template Method Pattern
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
┌─────────┐    ┌──────────┐    ┌────────────┐    ┌───────────┐
│ Output  │◀──│ speak()   │◀──│ Background │◀──│  Agent    │
│ to User │    │ updateLCD│    │  Memory    │    │  Invoke   │
└─────────┘    └──────────┘    │  Process   │    └───────────┘
                               └────────────┘
```

### Step-by-Step Flow

1. **Voice Input** (`common.py`)
   - `listen()` captures audio via microphone
   - Uses Google Speech Recognition for STT
   - Returns transcribed text

2. **Keyword Detection** (`app.py`)
   - Checks if "hey gpt" (configurable) is in text
   - Extracts the actual query after keyword

3. **Agent Processing** (`routes.py`, `agent/core.py`)
   - `action_router()` is the main entry point
   - Agent searches memory for relevant context
   - ReAct loop: Think → Select Tool → Execute → Observe
   - Returns response string

4. **Background Memory** (`routes.py`)
   - Non-blocking task extracts memories
   - Stores semantic/episodic memories in PostgreSQL

5. **Output** (`common.py`)
   - `speak_with_display()` handles synchronized speech + OLED output
   - Words appear on OLED as they are spoken (word-by-word sync)
   - Supports all TTS engines: LiteLLM, gTTS, pyttsx3
   - pyttsx3 uses native word callbacks for exact sync
   - LiteLLM/gTTS use audio duration-based timing via mutagen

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
