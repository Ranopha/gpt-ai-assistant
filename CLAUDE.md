# CLAUDE.md — GPT AI Assistant Codebase Guide

This file documents the codebase structure, development conventions, and workflows for AI assistants working on this repository.

---

## Project Overview

**GPT AI Assistant** is a LINE Messaging Platform chatbot powered by the OpenAI API (GPT-3). Users interact via LINE messages; the bot handles natural language conversation, image generation, web search, translation, analysis, and system management commands.

- **Version:** 3.5.0
- **Runtime:** Node.js 18, ES Modules (`"type": "module"`)
- **Platform:** LINE Messaging API + OpenAI API
- **Deployment:** Vercel (primary), Docker (alternative)

---

## Directory Structure

```
gpt-ai-assistant/
├── api/
│   └── index.js              # Express server entry point (3 routes)
├── app/
│   ├── index.js              # handleEvents() — main event dispatcher
│   ├── app.js                # Core request pipeline logic
│   ├── actions/              # Action helpers (e.g., reply formatting)
│   ├── commands/             # Command definitions (text, aliases, labels, types)
│   ├── handlers/             # One file per feature (talk, draw, search, ...)
│   ├── history/              # In-memory conversation log per user/group
│   ├── messages/             # LINE message builders (text, image, template)
│   ├── models/               # Data models: Event, Bot, Source
│   ├── prompt/               # Prompt builder with token counting
│   └── repository/           # Storage abstraction over Vercel env vars
├── config/                   # Config loader (reads .env, provides defaults)
├── constants/                # Shared constants (command lists, mock data)
├── locales/                  # i18n files: zh.js, en.js, ja.js
├── middleware/               # validateLineSignature middleware
├── services/                 # External API clients (OpenAI, LINE, SerpAPI, Vercel)
├── storage/                  # Vercel env var read/write abstraction
├── tests/                    # Jest test suite
├── utils/                    # Utility helpers
├── Dockerfile                # node:18-alpine image
├── docker-compose.yaml       # docker-compose with APP_PORT
├── vercel.json               # Vercel route rewrite (all → /api)
├── .env.example              # All required environment variables documented
├── babel.config.cjs          # Babel (for Jest ES Module support)
└── .eslintrc.cjs             # ESLint with Airbnb config
```

---

## Architecture: Request Pipeline

```
LINE Webhook POST /webhook
        │
        ▼
validateLineSignature (middleware)
        │
        ▼
handleEvents(events)           ← app/index.js
        │
        ▼
   for each event:
     Event model (parses raw LINE data)
        │
        ▼
     Context (enriches event: user/group info, source state, limits)
        │
        ▼
     Handler chain (ordered, first match wins):
       activate → command → continue → deactivate → deploy
       → doc → draw → forget → enquire → report → retry
       → search → version → talk  (fallback)
        │
        ▼
     reply() → LINE Messaging API
```

Each handler follows the pattern:
```javascript
// check() — returns true if this handler should respond
// exec()  — performs the action and returns messages
```

---

## Key Modules

| Module | Path | Purpose |
|--------|------|---------|
| Express app | `api/index.js` | HTTP server, 3 routes, raw body middleware |
| Event dispatcher | `app/index.js` | `handleEvents()` — filters & dispatches |
| Pipeline | `app/app.js` | Creates Context, runs handler chain |
| Context | `app/models/` | Wraps Event; holds source state, validates limits |
| Handlers | `app/handlers/` | Feature logic (talk, draw, search, etc.) |
| Commands | `app/commands/` | Command registry (text, aliases, label, type) |
| Prompt | `app/prompt/` | Builds GPT prompt; tracks max 12 sentences / 1024 tokens |
| History | `app/history/` | In-memory per-user/group conversation log |
| Storage | `storage/` + `app/repository/` | Persists Source state to Vercel env vars |
| Services | `services/` | `openai.js`, `line.js`, `serpapi.js`, `vercel.js` |
| i18n | `locales/` | `zh` (default), `en`, `ja` — selected via `APP_LANG` |

---

## Commands Reference

Commands are defined in `app/commands/` and grouped by type:

| Category | Examples |
|----------|---------|
| Bot | `/talk`, `/draw`, `/activate`, `/deactivate`, `/forget`, `/continue`, `/retry`, `/search` |
| Sum | `/sum`, `/advise`, `/apologize`, `/blame`, `/comfort`, `/complain`, `/encourage`, `/laugh` |
| Analyze | `/analyze`, `/literarily`, `/mathematically`, `/numerologically`, `/philosophically`, `/psychologically` |
| Translate | `/to-en`, `/to-ja` |
| System | `/command`, `/deploy`, `/doc`, `/report`, `/version` |

---

## Environment Variables

Copy `.env.example` to `.env`. Required variables:

### Application
| Variable | Default | Description |
|----------|---------|-------------|
| `APP_DEBUG` | `false` | Enable debug logging |
| `APP_URL` | — | Redirect target for `GET /` |
| `APP_PORT` | `3000` | Server port |
| `APP_LANG` | `zh` | Language: `zh`, `en`, `ja` |
| `APP_WEBHOOK_PATH` | `/webhook` | Webhook endpoint path |
| `APP_MAX_GROUPS` | `1` | Max concurrent groups |
| `APP_MAX_USERS` | `5` | Max concurrent users |

### Bot Identity
| Variable | Default | Description |
|----------|---------|-------------|
| `BOT_NAME` | `AI` | Bot display name |
| `BOT_INIT_PROMPT` | — | System prompt injected at start |
| `BOT_TONE` | — | Personality tone modifier |
| `BOT_DEACTIVATED` | `false` | Start in deactivated state |
| `HUMAN_NAME` | — | Human user name |
| `HUMAN_INIT_PROMPT` | — | Human-side system prompt |

### OpenAI (required)
| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | — | **Required** |
| `OPENAI_COMPLETION_MODEL` | `text-davinci-003` | Completion model |
| `OPENAI_COMPLETION_TEMPERATURE` | `0.9` | Creativity (0–1) |
| `OPENAI_COMPLETION_MAX_TOKENS` | `160` | Max tokens per response |
| `OPENAI_COMPLETION_FREQUENCY_PENALTY` | `0` | Repetition penalty |
| `OPENAI_COMPLETION_PRESENCE_PENALTY` | `0.6` | Topic diversity |
| `OPENAI_IMAGE_GENERATION_SIZE` | `256x256` | DALL-E image size |
| `OPENAI_TIMEOUT` | `9000` | Timeout in ms |

### LINE (required)
| Variable | Default | Description |
|----------|---------|-------------|
| `LINE_CHANNEL_ACCESS_TOKEN` | — | **Required** |
| `LINE_CHANNEL_SECRET` | — | **Required** (for signature validation) |
| `LINE_TIMEOUT` | `9000` | Timeout in ms |

### SerpAPI (optional — enables `/search`)
| Variable | Default | Description |
|----------|---------|-------------|
| `SERPAPI_API_KEY` | — | Google search key |
| `SERPAPI_TIMEOUT` | `9000` | Timeout in ms |

### Vercel (optional — enables persistent storage & `/deploy`)
| Variable | Default | Description |
|----------|---------|-------------|
| `VERCEL_ACCESS_TOKEN` | — | Vercel API token |
| `VERCEL_PROJECT_NAME` | `gpt-ai-assistant` | Project name |
| `VERCEL_DEPLOY_HOOK_URL` | — | Webhook URL for `/deploy` command |
| `VERCEL_TIMEOUT` | `9000` | Timeout in ms |

---

## Development Workflow

### Setup
```bash
npm install
cp .env.example .env   # fill in required variables
npm run dev            # nodemon auto-reload on file changes
```

### Scripts
```bash
npm run dev    # Development server (nodemon)
npm start      # Production server
npm test       # Run Jest tests
```

### Running with Docker
```bash
docker-compose up --build
```

---

## Testing

- **Framework:** Jest 29 with Babel transpilation (needed for ES Modules)
- **Test files:** `tests/*.test.js`
- **Test utilities:** `tests/utils.js`

### Test Utility Helpers
```javascript
import { createEvents, MOCK_USER_01, MOCK_TEXT_OK, TIMEOUT } from './utils.js';
```
- `createEvents(texts)` — generates mock LINE event payloads
- `MOCK_USER_01`, `MOCK_USER_02` — fixed test user IDs
- `MOCK_TEXT_OK` — mock OpenAI response text
- `TIMEOUT` — 9000ms test timeout (matches API timeout)

### Writing Tests
```javascript
import { describe, test, expect } from '@jest/globals';
import { handleEvents } from '../app/index.js';
import { createEvents, TIMEOUT } from './utils.js';
import { COMMAND_BOT_TALK } from '../app/commands/index.js';

test('COMMAND_BOT_TALK', async () => {
  const events = createEvents([`${COMMAND_BOT_TALK.text}some text`]);
  const results = await handleEvents(events);
  expect(results[0]).toBeDefined();
}, TIMEOUT);
```

### Running Tests
```bash
npm test               # Run all tests
npm test -- --watch    # Watch mode
npm test -- tests/talk.test.js  # Single file
```

---

## Code Conventions

### ES Modules
This project uses ES Modules throughout. Always use `import`/`export`, never `require()`.

```javascript
// Correct
import { config } from '../config/index.js';
export const myFunction = () => {};

// Wrong — do NOT use CommonJS
const config = require('../config');
module.exports = myFunction;
```

### File extensions in imports
Always include `.js` extension in import paths (ES Module requirement):
```javascript
import { handleEvents } from '../app/index.js'; // correct
import { handleEvents } from '../app/index';    // wrong
```

### Linting
ESLint with Airbnb configuration. Run before committing:
```bash
npx eslint .
```
Key rules enforced: no `var`, arrow functions preferred, consistent imports.

### Handler Pattern
When adding a new command handler, follow this structure:
```javascript
// app/handlers/myfeature.js
import { ... } from '../actions/index.js';

const check = (context) => context.isCommand(COMMAND_MY_FEATURE);

const exec = async (context) => {
  // perform action
  const text = await someService.call(context.trimmedText);
  return context.messages.createText(text);
};

export { check, exec };
```

Then register it in `app/app.js` handler chain (order matters — more specific checks first).

### Adding Commands
Add to the appropriate file in `app/commands/`:
```javascript
export const COMMAND_MY_FEATURE = {
  text: '/my-feature',
  aliases: ['/mf'],
  label: 'My Feature',
  type: COMMAND_TYPE_BOT,
};
```

Export from `app/commands/index.js`.

### Internationalization
Add translations to all three locale files when adding user-facing strings:
- `locales/zh.js` — Chinese (default)
- `locales/en.js` — English
- `locales/ja.js` — Japanese

---

## Deployment

### Vercel (recommended)
1. Import repo to Vercel
2. Set all required environment variables in Vercel dashboard
3. Deploy — `vercel.json` rewrites all requests to `/api`
4. Set LINE webhook URL to `https://your-domain.vercel.app/webhook`

### Docker
```bash
docker-compose up -d
```
The container reads `.env` file. Map port via `APP_PORT`.

### State Persistence
Bot activation state is stored in Vercel environment variables via the `storage/` module. Without `VERCEL_ACCESS_TOKEN`, state resets on restart.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Health check — redirects to `APP_URL` or returns 200 |
| `GET` | `/info` | Returns current and latest package version |
| `POST` | `/webhook` | LINE Messaging API webhook receiver |

The webhook endpoint validates LINE signatures using `LINE_CHANNEL_SECRET` before processing events.

---

## Prompt Management

The `app/prompt/` module manages conversation context sent to OpenAI:

- **Max sentences:** 12 (configurable)
- **Max tokens:** 1024 (configurable)
- **Token counting:** Uses `gpt-3-encoder` to count tokens before sending
- Old sentences are dropped (FIFO) when limits are exceeded
- `BOT_INIT_PROMPT` and `HUMAN_INIT_PROMPT` are prepended to every prompt

---

## Common Pitfalls

1. **Signature validation failure** — Ensure `LINE_CHANNEL_SECRET` matches your LINE channel. The middleware reads the raw request body.
2. **ES Module imports** — Always include `.js` extension; missing it causes `ERR_MODULE_NOT_FOUND`.
3. **Token limits** — `OPENAI_COMPLETION_MAX_TOKENS` (response) + prompt tokens must not exceed model context limit.
4. **Vercel cold starts** — The free tier has 10s function timeout; API timeouts default to 9s to stay within limit.
5. **State loss** — Without `VERCEL_ACCESS_TOKEN`, bot activation state is in-memory only and resets on each deploy/restart.
6. **Max users/groups** — `APP_MAX_USERS` and `APP_MAX_GROUPS` limit concurrent sessions; adjust for your scale.
