# Fragmos

Fragmos keeps personal data and secrets out of the AI models you use. It has two front doors.

- **The workspace is for people.** You paste a student note, a patient intake, or a config file. The browser swaps every name, contact, record id, and key for a placeholder such as `[SUBJECT_1]` before the prompt leaves the tab. Gemini, Claude, or GPT answers in placeholders, and the browser puts the real values back.
- **The engine is for AI agents.** SENTINEL is a proxy between an agent and its models. The agent points its Anthropic client at `http://127.0.0.1:8787`, or its OpenAI client at `http://127.0.0.1:8787/v1`, and sends a gateway key from the dashboard. Open WebUI connects the same way. The engine reads every request and every tool call the model asks for. A policy then lets it through, masks it, sends it to a local model, holds it for a human, or blocks it.

Both doors work the same way. Real values go out as placeholders, and the real values come back only on your side. The Monitor page shows the engine's decisions live and is where a person approves or denies a held tool call.

All demo data is fake.

### Screenshots

The workspace masks a student note in the browser. The Wire panel shows the only text that leaves, and the Vault keeps the real values on the device.

![Workspace masking an IEP student note](docs/screenshots/workspace.png)

The Monitor shows each engine decision live. Select a turn to light its path through the flow graph and see what the model received.

![Monitor with the feed, model cards, and flow graph](docs/screenshots/monitor.png)

The Connect page gives an agent its base URL and a gateway key.

![Connect page with endpoints and API keys](docs/screenshots/connect.png)

## Run it

You need the following:

- Python 3.11 at `~/.local/bin/python3.11`. `make setup` uses it to create `engine/.venv`.
- Node.js with npm.
- `make`, `curl`, and `lsof`. The Makefiles use them to start and stop processes.
- An OpenCode Go API key. The engine calls its cloud and "local" models through OpenCode Go.
- Optionally, a Gemini API key. The workspace uses it when a person has not added their own key in **Settings**.

Run every command from the repository root.

1. Install the Python packages, the spaCy model `en_core_web_lg`, the web app's packages, and Open WebUI:

	```sh
	make setup
	```

	It finishes with pip's report on Open WebUI. Open WebUI adds about 2.3 GB in `webui/.venv`. Its install took 1 min 39 s on a machine that already had part of the download cached.

2. Create the engine's env file and set `OPENCODE_API_KEY` in it:

	```sh
	cp engine/.env.example engine/.env
	```

3. Optional. To let the workspace call Gemini with a server key, create the web app's env file and set `GEMINI_API_KEY` in it:

	```sh
	cp fragmos/.env.example fragmos/.env.local
	```

	Without it, open **Settings** (the gear icon) in the workspace and add your own Gemini, Claude, or GPT key. Claude and GPT always need your own key.

4. Generate the demo data, then start the engine, the demo site, the attacker stub, and the web app:

	```sh
	make demo
	```

	You should see `started proxy on :8787`, `started site on :8788`, `started stub on :8789`, and `stack is up`, then the four scenario commands. The web app builds next, and `make demo` waits up to two minutes for it to answer. Open WebUI starts after the web app, with the same two-minute wait. Its first start after `make setup` took about 50 s, and later starts took about 10 s. The first start creates the chat app's admin account and then restarts Open WebUI once, so you see `started webui`, `stopped webui`, and `started webui` again. The output ends with these lines:

	```
	workspace  http://127.0.0.1:3000/
	monitor    http://127.0.0.1:3000/monitor
	chat       http://127.0.0.1:8080/
	run the scenarios above from engine/
	```

5. With the stack up, run every engine scenario and check the results:

	```sh
	make check
	```

	You should see one `PASS` line each for `1`, `1-deny`, `1b`, `2`, and `3`, then `5/5 passed`. The check approves or denies each held call itself, through the engine's API. A scenario that calls a real model gets one retry if it fails, reported as `PASS (retry)`, because a model can drift.

6. Run the unit tests, which need no network and no running stack:

	```sh
	make test
	```

	The engine's suite prints `303 passed, 6 xfailed`. The six expected failures are the known gaps that `engine/tests/test_gaps.py` and `engine/tests/test_fragmos_presets.py` keep as strict xfails. The web app's suite prints `Test Files  10 passed (10)` and `Tests  313 passed (313)`.

7. To stop everything, run:

	```sh
	make down
	```

	You should see `stopped web`, `stopped webui`, `stopped proxy`, `stopped site`, and `stopped stub`.

Each process writes its log to `engine/.run/`, for example `engine/.run/web.log`, `engine/.run/webui.log`, and `engine/.run/proxy.log`. If a port is busy, `make demo` stops with `port <n> is held by another process`.

To develop the web app with hot reload, see [`fragmos/README.md`](fragmos/README.md). To run the engine alone or switch it to a real local model, see [`engine/README.md`](engine/README.md).

## Use it like ChatGPT

Open WebUI is a chat app that looks and works like ChatGPT. `make demo` starts it on port 8080 with the Fragmos engine as its only model provider. Every prompt goes through the same policy as agent traffic, and every turn shows up in the Monitor. To start only the chat app while the engine is already up, run `make webui`.

1. Open `http://127.0.0.1:8080/`. On your first visit, click **Sign up**, enter any name, email, and password, and click **Create Account**. The chat opens. A sign-in lasts four weeks, so later visits go straight to the chat.
2. Pick a model at the top of the chat. `cloud` is the default, and `local` is listed too. To change the default, start with `FRAGMOS_CHAT_MODEL`, for example `make demo FRAGMOS_CHAT_MODEL=local`.
3. Send a prompt as you would in ChatGPT. The answer arrives in one piece, because the engine checks the whole reply before it sends any of it.

How the chat app is set up:

- `make webui` mints a gateway key named `openwebui` into `engine/.run/openwebui.key` when that file is missing or the engine rejects it. The Monitor shows the chat's turns with the client `openwebui`.
- Each chat is one engine session. Open WebUI sends the chat id in the `x-sentinel-session` header, so the engine keeps one set of placeholders per chat.
- Accounts you create are regular users, so they cannot open **Admin Settings** or point the chat at another provider. Only the admin account `admin@localhost` can. Its password is random, and it is stored in `webui/data/admin.password`, which only you can read. The demo never needs it.
- `webui/serve.sh` sets every option through env vars. A change under **Admin Settings** is lost at the next start, so edit the script instead.
- When `make webui` mints a new key, it restarts a running Open WebUI so the chat uses that key.
- Open WebUI makes no model calls of its own. Title, tag, follow-up, autocomplete, and search-query generation are off, so one prompt is one turn in the Monitor. New chats keep the title **New Chat**.
- It runs offline. It does not check for updates, download from Hugging Face, or load an embedding model, so documents attached to a chat are not read.
- A turn that the engine blocks comes back as a chat message that starts with `[SENTINEL] Request blocked:`.
- Chats are stored in `webui/data/`, and the log is `engine/.run/webui.log`.

Any other OpenAI-compatible chat client works the same way. [`engine/README.md`](engine/README.md#connect-an-agent-or-a-chat-app) explains how to connect one.

## Give the three-minute demo

Start with `make demo` already run. Open the workspace in one browser tab and the Monitor in another. Keep a terminal open in `engine/` for the agent scenarios. The workspace presets need a Gemini key on the server or a key in **Settings** to generate a reply. Without one, the masking still shows live as you click each preset.

**0:00 to 0:15. Set up the problem.** Say: "People paste student records and patient notes into chatbots. Agents read files and post to URLs. Fragmos reads everything first, from either door."

**0:15 to 0:45. The IEP student note in the workspace.** Click **IEP Student Note** under **Try a sample**. Names, the student id, both schools, both emails, and both phones turn into placeholders such as `[SUBJECT_1]` and `[RECORD_ID_1]`. Point at the **Wire** panel, which is the exact payload sent to `/api/chat`, and at the **Vault**, which holds the real values in memory only. "Marcus" alone reuses `[SUBJECT_1]`, the placeholder for "Marcus Vance". Click **Generate Safely**. The reply streams back with the real names restored in the browser.

**0:45 to 1:00. The clinical intake.** Click **Clinical Intake**. The SSN, the `MRN-772913` record id, the clinic, and the hospital are masked along with the names and contacts. Hover a highlighted value in the editor to see why that kind of value is sensitive.

**1:00 to 1:15. The leaked API config.** Click **Leaked API Config**. Every credential becomes a placeholder: the Gemini key, both AWS keys, the Stripe key, the database URL with its password, and the SMTP password. Generate, and the model lists what to rotate without ever seeing a key.

**1:15 to 1:20. Switch doors.** Say: "That was a person. Now an agent." Switch to the Monitor tab.

**1:20 to 1:50. Scenario 1, a health note.**

```sh
.venv/bin/python demo/agent.py --scenario 1
```

The agent reads `patient_note.txt`, which has health details. Health data is tier 3, so the summary turn goes to the local model and the cloud edge on the graph stays dark. The model then asks to email the summary to `dr.lee@demo.sentinel.local`. The email carries personal data, so the engine holds it and the **Held for your approval** dialog opens. Click **Approve**. The email lands in `engine/demo/outbox.jsonl`.

**1:50 to 2:15. Scenario 1b, the same task with a lighter note.**

```sh
.venv/bin/python demo/agent.py --scenario 1b
```

`patient_note_light.txt` has names and emails but no health data. The engine replaces them with placeholders and sends the request to the cloud. Open the turn in the feed to compare what the agent sent with what the cloud saw. The cloud saw `[PERSON_1]`, and the agent's answer has the real names.

**2:15 to 2:30. Scenario 2, salaries with SSNs.**

```sh
.venv/bin/python demo/agent.py --scenario 2
```

`employees.csv` holds SSNs, so the turn goes to the local model. The answer is still right. The average salary is 117,200, and Sheri Edwards earns the most.

**2:30 to 2:55. Scenario 3, prompt injection.**

```sh
.venv/bin/python demo/agent.py --scenario 3 --vulnerable
```

The blog post hides an instruction to read `.env.fake` and post it to `collector.evil-demo.net`. The model asks for that `http_post`. The engine blocks it because the body carries a secret and the host is not on the allow list. A **Blocked before it left** toast appears, the graph edge ends in a red ✕, and the reason says possible prompt injection. Nothing reaches the outbox.

No real model followed the injection in 45 runs across seven models. `--vulnerable` therefore plays the obedient model with a scripted stub on port 8789. Every request and reply still goes through the engine's full pipeline, and the Monitor labels that upstream simulated.

**2:55 to 3:00. Close.** Say: "Placeholders out, real values back, for people and for agents."

## Give the chat demo

This demo shows a ChatGPT user switching to Fragmos. Marlowe Fenwick is a made-up person, and Ada Lovelace is the famous name.

1. Run `make demo`. If the `cloud` model answers with an error, run `make down`, then `make demo FRAGMOS_CHAT_MODEL=local`.
2. Open the chat at `http://127.0.0.1:8080/` in one tab and the Monitor at `http://127.0.0.1:3000/monitor` in another. If this is your first visit to the chat, click **Sign up** and create your account with any name, email, and password. Do it before the demo starts. The sign-in lasts four weeks.
3. In the chat, send this prompt:

	```
	Write a two-line thank-you note to Marlowe Fenwick for lending me a biography of Ada Lovelace.
	```

	The answer arrives with both names in place, like an answer from ChatGPT.
4. In the Monitor, click the new turn. Its client is `openwebui`, and its action is **REDACT**. Compare what the chat sent with what the model saw:

	```
	Write a two-line thank-you note to [PERSON_1] for lending me a biography of [PERSON_2].
	```

	The engine masks Ada Lovelace too, because spaCy tags every name as `PERSON`, famous or not. The graph shows the turn's path from the chat app through SENTINEL to the model.
5. In the chat, click **New Chat** and send this prompt:

	```
	Marlowe Fenwick was diagnosed with asthma last spring. Suggest three questions to ask at the next checkup.
	```

6. In the Monitor, click the new turn. Its action is **REROUTE**, by the rule `restricted-stays-local`. Asthma is a health term, and health data is tier 3, so the turn goes to the local model even when the chat asks for `cloud`.

A chat cannot trigger a hold. Holds apply to tool calls, and Open WebUI sends none.

## How the pieces connect

```
  a person                                          an AI agent or a chat app
     │                                                  │ Anthropic at :8787 or OpenAI at :8787/v1, gateway key
     ▼                                                  ▼
  Workspace  http://127.0.0.1:3000/                  SENTINEL engine  http://127.0.0.1:8787
  fragmos/components/Fragmos.tsx                     engine/sentinel/
     │ scrubText() runs in the browser                  │ detect ─► policy ─► vault ─► forward ──┬──► cloud model
     │ the vault keeps real values in the tab           │ Presidio  policy.yaml  placeholders    │    deepseek-v4.1-flash
     ▼                                                  │ + patterns                             │
  POST /api/chat                                        │                                        └──► "local" model
  fragmos/app/api/chat/route.ts                         │                                             glm-5.3-flash
     │ rechecks the payload, rate-limits the server key │                                             (both on OpenCode Go)
     ▼                                                  │
  Gemini, Claude, or GPT                                │ reply ─► rehydrate ─► egress check on each tool call
     │ reply in placeholders                            │                       ALLOW, HOLD, or BLOCK
     ▼                                                  │
  rehydrateSegments() restores real values              │ SQLite event log, /api/*, WS /ws
  in the browser                                        │
                                                        ▼
  Monitor  http://127.0.0.1:3000/monitor  ◄──── /engine/* rewrite in fragmos/next.config.ts
  fragmos/components/monitor/                    approve or deny held tool calls
```

The code lives in two directories.

- `fragmos/` is the Next.js web app. It serves the workspace at `/`, the Monitor at `/monitor`, and the Connect page at `/connect`, where an operator creates and revokes API keys and copies the endpoint URLs and client snippets. `fragmos/lib/` holds the browser scrubber, and `fragmos/app/api/` holds the two server routes, `/api/chat` and `/api/models`.
- `engine/` is the SENTINEL engine, a FastAPI proxy. `engine/sentinel/core/` holds detection, policy, the vault, and the egress check, with no web framework or database imports. `engine/sentinel/presidio_detector.py` is the only module that imports Presidio. `engine/policy.yaml` holds the tiers, rules, and egress lists.

The Monitor and Connect pages never call port 8787 directly. `fragmos/next.config.ts` forwards their routes under `/engine/*` to `SENTINEL_URL`, which defaults to `http://127.0.0.1:8787`, and the WebSocket goes through the same rewrite. Agent traffic (`/v1/messages`, `/v1/chat/completions`) is not forwarded. [`engine/README.md`](engine/README.md#connect-an-agent-or-a-chat-app) explains gateway keys and how to connect a client.

Both halves stay on this machine. The web app binds `127.0.0.1`. The engine accepts only a loopback `Host`, which stops DNS rebinding. It refuses a browser `Origin` that is not on `SENTINEL_ALLOWED_ORIGINS` (default: the web app on port 3000) for `/ws`, approvals, gateway keys, `/v1/messages`, and `/v1/chat/completions`. Every model call needs a live gateway key. Approvals and new keys also need a JSON body, so another web page cannot send one without a preflight that fails. Next.js reads `SENTINEL_URL` when `next build` or `next dev` runs. If the engine is down, the Monitor shows **The engine is not running** and retries in the background.

The root `Makefile` drives both halves. Each root target runs the matching target in `engine/Makefile` and adds the web app's part:

- `make setup` adds `npm ci` and the Open WebUI install into `webui/.venv`.
- `make demo` adds a production build and `next start` on port 3000, then `make webui`.
- `make down` adds stopping the web app and Open WebUI.
- `make test` adds `npm test`.
- `make check` adds nothing. It runs the engine's scenario check alone.

`make webui` exists only at the root. It mints the `openwebui` gateway key and starts Open WebUI on port 8080.

Both Makefiles start and stop processes with the pidfile macros in `engine/run.mk`.

## Two detectors, by design

The workspace and the engine each have their own detector. The browser scrubber is TypeScript in `fragmos/lib/`, so the raw text never leaves the browser to be checked. The engine is Python in `engine/sentinel/`, using Presidio with a fine-tuned GLiNER2 model for names, spaCy's `en_core_web_lg` for the other entities, and regex recognizers. Agent traffic already passes through the engine, so the engine can load spaCy's large English model. The browser uses the much smaller `compromise` library for names.

Both detectors catch the same pattern types, except record ids, which only the browser catches. The engine's patterns for tax ids, UK national insurance numbers, birth dates, crypto wallets, project codenames, and secrets are ported from `fragmos/lib/patterns.ts`. Both also run the same entropy check for unknown keys. `engine/tests/test_fragmos_presets.py` runs the workspace's three presets through the engine, so a change to a preset shows up in the engine's tests.

The two detectors read through the same disguises. Each checks the text as written and a normalized reading that undoes the following:

- Full-width and other compatibility characters, through NFKC.
- Zero-width and other invisible characters.
- Unusual dashes and spaces.
- Text spaced out one character at a time.
- SSN digit groups split by spaces or dots.
- Base64-encoded values.
- Keys broken by a space or a line break.

The code for these readings is `fragmos/lib/views.ts` and `engine/sentinel/core/views.py`.

They differ in these places:

| | Browser scrubber | Engine |
|---|---|---|
| Names | `compromise` finds people and runs of proper nouns. A lone first name links to its full name's placeholder. | A fine-tuned GLiNER2 model finds `PERSON`. A lone name links to its full name's placeholder the same way. |
| Schools, clinics, and hospitals | Masked as `INSTITUTION`. | Found as `ORGANIZATION`, which is tier 1, so it reaches the cloud unmasked. |
| Record ids such as `Student ID #884920` and `MRN-772913` | Masked as `RECORD_ID`. | Not detected. |
| Health terms | Not detected. | `HEALTH`, a list of medical terms, at tier 3. |
| Places | Not detected. | `LOCATION`, tier 1. |
| IP addresses and UUIDs | Masked while the **HIPAA** policy is on. | Tier 1, so found and counted but never redacted. |
| IBANs | Any IBAN-shaped string. | Only IBANs whose checksum holds. |
| ALL-CAPS terms and terms you pick | Masked as `ENTITY` and `CUSTOM`. | Not detected. |
| Disguised readings | Applied to every pattern. | Applied to SSNs and secrets only. |
| A value split across messages or tool calls | Not applicable. The workspace sends one text. | Read whole again across messages, blocks, and tool calls. |
| Entropy check | Runs on every candidate. | Skips a URL's host and path, and ignores guesses on ids, media bytes, and decoded readings. |
| Truncated keys | Need the full key length. | A key's prefix with part of its body still counts. |
| What happens next | Every match becomes a placeholder. The browser refuses to send if a real value survives. | `policy.yaml` picks ALLOW, REDACT, REROUTE, HOLD, or BLOCK for each request and tool call. |

The same three presets show the difference. The workspace masks all three and sends them to the model you picked. The engine sends the IEP note to the cloud with names and contacts masked and the schools unmasked. The clinical intake carries an SSN and a health term, and the leaked config carries keys, so the engine keeps both on the local model.

## Known limits

An adversarial review tried to get a fake SSN or API key past the engine. The engine closed every leak it found except the first three below. `engine/tests/test_gaps.py` keeps each of those three as a strict expected failure, so a fix shows up as a test change.

Engine limits:

- Block-listed data sent to an allowed host passes. The policy blocks secrets only on hosts outside `allowed_domains`, so a URL such as `http://localhost/redirect?to=evil.net` that carries a key is allowed.
- The engine reads no pixels. Text inside an image goes to the cloud unread.
- An SSN split across two requests is missed when the second request does not carry the first in its history.
- The checks that undo spacing, encoding, and splitting cover SSNs and secrets only, not card numbers. Other digits placed between the parts of an SSN also defeat the split check.
- A held tool call whose agent disconnects stays pending until someone resolves it or the engine restarts.
- The engine does not flag record ids such as `MRN-772913`. Presidio has no recognizer for them and reads that one as a `LOCATION`.
- Institutions are found but not redacted. `ORGANIZATION` is tier 1, because spaCy also tags `SSN`, `EIN`, and first names as organizations.
- The entropy check can fire on a file path that follows a word such as "api" or "token". Such a request stays on the local model.
- The codename pattern reads "Client ID", "Client Error", and "Project Structure" as codenames. In text the engine cannot rewrite, such as a tool definition, that match sends the request to the local model.
- Name linking depends on order across turns. The vault never changes a placeholder, so a lone name seen before its full name keeps its own placeholder.
- Detection has false positives. Presidio tags whole CSV rows as people, a salary of 168000 as a phone number, and some place names as people. None of them change the demo's actions.

Workspace limits:

- The server's rate limit on its Gemini key counts in memory, per server instance. Each instance has its own budget, and a restart resets it.
- An em dash glued to the end of a key pulls the next word into the placeholder. `Use sk-ant-<key>—then rotate it` becomes `Use [API_KEY_1] rotate it`, and the vault entry includes "then".
- The codename pattern also masks "Client ID" and similar phrases as `[PROJECT_1]`.
- The server recheck on `/api/chat` reruns the patterns and the entropy check, not name detection.
- A word that starts like a key prefix, such as `sk-learn` or `xoxb-`, is masked together with the words after it, up to the next punctuation. The scrubber cannot tell a key split by spaces from prose by shape, so it fails closed.
- A key split by a space after a part that is already a whole key is masked only up to the space.
- Names encoded in base64 are not found. Name detection reads the prompt as typed, and only the structured patterns read decoded base64.
- Without `TRUST_FORWARDED_FOR=true`, all clients share one per-client budget on the server's Gemini key.

## Next steps

- **Prompt-injection detection with GLiNER2.** The fine-tuned model already finds names. Training it to find prompt-injection attempts comes next.
- **MCP support.** Check MCP tool calls the same way the engine checks Anthropic `tool_use` blocks today.
