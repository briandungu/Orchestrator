# Orchestrator

**Chat, agents and automations across Claude, ChatGPT and Gemini, from your phone, on your own API keys.**

[![Download for Android](https://img.shields.io/badge/Download-Android%20APK-3DDC84?logo=android&logoColor=white)](https://github.com/briandungu/Orchestrator/releases/latest/download/Orchestrator.apk)
[![Latest release](https://img.shields.io/github/v/release/briandungu/Orchestrator?label=release)](https://github.com/briandungu/Orchestrator/releases/latest)
[![Case study](https://img.shields.io/badge/Case%20study-briandungu.github.io-0a58b8)](https://briandungu.github.io/work/orchestrator/)

Orchestrator brings the big AI providers into one Android app using the keys you already have. Chat and compare models side by side, bring in your ChatGPT and Claude history and search all of it, and set up agents that use tools from MCP servers, work in teams and run on a schedule or from a webhook. Important agent steps wait for your approval on the phone, and every agent stays inside a token budget you set.

| | |
|---|---|
| **Chat** | Claude, ChatGPT and Gemini on your own keys, with streaming, stop, regenerate, edit and version history |
| **Agents** | Tools from any MCP server, "ask first" approvals and monthly token budgets |
| **Teams** | A lead agent hands parts of a task to up to ten member agents |
| **Automations** | Weekday schedules in your timezone, or a secret webhook |

## Features

**Chat**
- Replies stream word by word and keep being written on the server if the phone loses its connection.
- Stop, regenerate or edit any message and move between versions. Compare sends one question to several providers at once.
- Chats too long for the chosen model, missing or rejected keys, rate limits and provider outages each get a clear message.

**Imports and search**
- ChatGPT and Claude exports are read straight from the downloaded zip, keeping every version ChatGPT stored. Importing the same file twice adds nothing.
- PostgreSQL full-text search finds any chat, imported or started in the app, with the matching words highlighted.

**Agents, teams and automations**
- Agents use tools from the MCP servers you add. Tools marked "ask first" pause the run until you approve or decline the exact call.
- Runs are checkpointed with LangGraph, so they carry on from their last step after a restart without repeating finished tool calls. Token budgets, step limits and time limits stop runaway work.
- Automations run on chosen weekdays or when another service calls a secret webhook. You can also describe one in your own words and get a complete draft to check.

**Security**
- Each API key is encrypted with its own AES-256-GCM data key, wrapped by a versioned master key that never touches the database.
- Short-lived access tokens with rotating refresh tokens; reusing an old refresh token ends the whole session.
- MCP servers must resolve to public addresses, webhook payloads reach agents as information rather than instructions, and logs redact keys, tokens and webhook secrets.
- Deleting an account needs a fresh Google sign-in and removes everything in one transaction.

## How it fits together

```mermaid
flowchart LR
  phone["Android app<br/>Kotlin · Jetpack Compose"] -- "HTTPS + streaming" --> api["API<br/>Python · FastAPI"]
  api --> db[("PostgreSQL<br/>chats · search · checkpoints")]
  api --> graph["Agent runtime<br/>LangGraph"]
  graph --> mcp["MCP servers<br/>your tools"]
  api --> llm["Claude · ChatGPT · Gemini<br/>your own keys"]
  hook["Other services"] -- "secret webhook" --> api
```

## Tech stack

| Part | Built with |
|---|---|
| Android app | Kotlin, Jetpack Compose, Credential Manager (Google sign-in) |
| API | Python 3.13, FastAPI, SQLAlchemy, Alembic, LangGraph, MCP |
| Data | PostgreSQL with full-text search |
| Delivery | Docker, GitHub Actions (signed release APK), Render, Neon |
| Tests | pytest for the API, JUnit for the Android app |

## Repository layout

```
app/        Android app (Kotlin, Jetpack Compose)
backend/    API, migrations and tests (Python, FastAPI)
docs/       Phase plans, capability analysis and hosting notes
.github/    Workflow that builds and signs the release APK
render.yaml Render blueprint for the API
```

## Running it

**Install the app:** download [Orchestrator.apk](https://github.com/briandungu/Orchestrator/releases/latest/download/Orchestrator.apk) on an Android phone (Android 7 or newer) and open it. The release build talks to the hosted API.

**Run the API locally:** see [backend/README.md](backend/README.md) for setup with uv and Docker, migrations and checks.

**Build the app:** open the project in Android Studio, or run `./gradlew assembleDebug`. To sign in from a debug build, add the debug key's SHA-1 to the Google sign-in setup described in [docs/hosting.md](docs/hosting.md).

## Hosting

The API runs on Render's free plan with a Neon Postgres database, so it sleeps after 15 minutes without requests and takes about a minute to wake. Scheduled automations that fall due while it sleeps run once when it wakes. Details are in [docs/hosting.md](docs/hosting.md).

## How it was built

Before each of the seven phases I studied how n8n, LangGraph and CrewAI handle the same problem and wrote the decisions down in [docs/](docs/), then built the API and the Compose screens together, with tests on both sides.

## License

See [LICENSE](LICENSE).

---

Built by [Brian Ndung'u](https://briandungu.github.io) · [LinkedIn](https://www.linkedin.com/in/brian-ndung-u-7a0a31345/)
