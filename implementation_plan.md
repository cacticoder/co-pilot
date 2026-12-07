# Implementation Plan: Taglish AI Interview Copilot

## 1. Goal & Constraints

Build a local-first, zero-billing Next.js web app that captures live audio from meeting tabs (Google Meet, Zoom Web, Microsoft Teams), transcribes Tagalog-English (Taglish) speech locally without API keys, grounds answers in uploaded documents or pasted URLs, and streams concise interview talking points in English, Tagalog, or natural Taglish.

### Hard Constraints

- **Zero Paid APIs / Quotas:** Must work 100% locally with zero API keys (Local Whisper + Ollama), plus a built-in **Mock / Local Dev Mode** so the full UI and tests run without external services.
- **Bilingual Taglish Support:** No `.en` English-only models. Whisper must run with `task: "transcribe"` and automatic language detection so mixed Tagalog/English sentences transcribe accurately.
- **Privacy & Security:** All document parsing, URL fetching, and LLM/search calls happen in Next.js server route handlers (except client-side WebGPU Whisper). Never leak env keys to the client bundle.
- **Chromium Tab Audio:** Use `navigator.mediaDevices.getDisplayMedia({ video: true, audio: true })`, immediately stop the unused video track, and surface a clear UI prompt reminding the user to enable **"Share tab audio"**.

---

## 2. Tech Stack & Packages

- **Framework:** Next.js (App Router), TypeScript, Tailwind CSS.
- **Client Audio & STT:** `@huggingface/transformers` (Web Worker, WebGPU `q4f16` / WASM `q8` fallback), `@ricky0123/vad-web` (or Web Audio API energy/Silero VAD) for 16 kHz mono speech chunking.
- **Document & Web Extraction (Server):** `pdf-parse`, `mammoth` (DOCX), `cheerio` (strip readable text from user-pasted URLs).
- **Testing:** `vitest` for unit testing parsers, BM25 ranking, and route handlers.

---

## 3. Proposed Directory Structure

```text
src/
├── app/
│   ├── page.tsx                       # Split-pane dark UI shell
│   ├── api/
│   │   ├── parse-doc/route.ts         # PDF/DOCX/TXT/MD text extraction
│   │   ├── fetch-url/route.ts         # Zero-key URL text extractor
│   │   ├── transcribe/route.ts        # Optional proxy to local whisper.cpp server
│   │   └── answer/route.ts            # Streaming answer endpoint (Mock / Ollama / Optional Cloud)
├── components/
│   ├── AudioConnector.tsx             # Tab capture, mic toggle, live level meter
│   ├── TranscriptPane.tsx             # Live Taglish transcript + manual question input
│   ├── AnswerPane.tsx                 # Streaming bullets, STAR toggle, language selector, source badges
│   └── KnowledgeDrawer.tsx            # Drag-and-drop docs, URL paste, token counter, provider settings
├── lib/
│   ├── providers/
│   │   ├── types.ts                   # Interfaces: TranscriptionProvider, LLMProvider, SearchProvider
│   │   ├── llm-ollama.ts              # Local Ollama streaming adapter (http://localhost:11434)
│   │   ├── llm-mock.ts                # Zero-dependency mock streaming responder
│   │   ├── stt-whisper-cpp.ts         # Local whisper.cpp HTTP adapter (http://localhost:8080/inference)
│   │   └── search-optional.ts         # Optional Tavily/Exa adapter + URL text fallback
│   ├── retrieval/
│   │   └── bm25.ts                    # Lightweight local chunker & BM25 ranker for uploaded docs
│   ├── parsers/
│   │   └── document-parser.ts         # Unified parser for PDF, DOCX, TXT, MD
│   └── prompts/
│       └── interview-system.ts        # Bilingual (Auto / EN / TL / Taglish) & STAR prompt builder
└── workers/
    └── whisper.worker.ts              # Off-main-thread Transformers.js Whisper worker
```

---

## 4. Phased Build Plan

### Phase 1: Project Scaffold, Interfaces & Mock Mode

1. Initialize Next.js (App Router, TypeScript, Tailwind CSS) and configure Vitest.
2. Define provider interfaces in `src/lib/providers/types.ts` (`LLMProvider`, `TranscriptionProvider`, `SearchProvider`).
3. Implement `llm-mock.ts` and `/api/answer` streaming route (`ReadableStream` / SSE) returning realistic Taglish and English bulleted mock answers with source citations.
4. Add a global **Mock / Local Dev Mode** toggle in app state so every downstream feature can be tested without running Ollama or downloading Whisper weights.

### Phase 2: Meeting Tab Audio Capture + VAD + Groq Taglish STT

1. **Client Audio Capture & Quota Protection (`AudioConnector.tsx`, `useMeetingAudio.ts`, `vad-segmenter.ts`):**
   - Call `navigator.mediaDevices.getDisplayMedia({ video: true, audio: true })`, immediately stop all video tracks, and validate `stream.getAudioTracks().length > 0` with an inline warning if "Share tab audio" was unchecked.
   - Optional local microphone toggle (`getUserMedia`) kept on a separate visual channel/tag (`Interviewer` vs `You`), with live audio level meters via `AudioContext` + `AnalyserNode`.
   - Client-side VAD downsamples audio to **16 kHz mono Float32Array**, never sends dead air, buffers speech until a `1.3s–1.5s` silence pause (or `12s` max chunk), ignores short noise bursts under `0.8s` of active voiced speech, and encodes lightweight 16 kHz mono WAV for `multipart/form-data` upload.
2. **Primary Fast Online STT — Groq `whisper-large-v3-turbo` (`src/app/api/transcribe/route.ts`, `src/lib/providers/stt-groq.ts`):**
   - Read `process.env.GROQ_API_KEY` strictly on the server (never expose to client); keep Gemini strictly reserved for answer generation.
   - Forward uploaded `multipart/form-data` audio blobs to `https://api.groq.com/openai/v1/audio/transcriptions` with `model: "whisper-large-v3-turbo"`, `response_format: "verbose_json"`, `temperature: "0"`, `prompt: "Natural Tagalog and English (Taglish) technical and behavioral job interview conversation."`, and omit `language` so Whisper auto-detects Taglish code-switching.
   - Filter out common Whisper silence hallucinations (`"Thank you."`, `"Thanks for watching."`, empty strings) and `verbose_json` segments with `no_speech_prob > 0.7`.
3. **Seamless 429, Missing-Key & Optional Local Fallbacks:**
   - On HTTP `429`, read `Retry-After` (default `5s`), automatically fail over to `"whisper-large-v3"` on Groq, and if both Groq models are rate-limited, throttle/queue the next chunk or fall back seamlessly to optional in-browser Whisper (`whisper.worker.ts`) without crashing the live transcript.
   - Retain optional zero-key local fallbacks (**Browser Whisper** `onnx-community/whisper-large-v3-turbo` / `whisper-small` with download progress bar, and **Local `whisper.cpp`** server adapter).
   - When Mock Mode is active or `GROQ_API_KEY` is missing, display a clear status badge and keep manual question input working.


### Phase 3: Knowledge Feed (Document Parsing, URL Fetch & BM25)

1. Build `src/lib/parsers/document-parser.ts` and `/api/parse-doc` to accept `multipart/form-data` (PDF, DOCX, TXT, MD) and return extracted text + character/token estimate.
2. Build `/api/fetch-url` using `fetch` + `cheerio` to extract clean main text from pasted company/job URLs (with timeout and safe URL validation against SSRF/private IPs).
3. Implement `src/lib/retrieval/bm25.ts`:
   - Split active documents and fetched URLs into ~300-word overlapping chunks tagged with their source filename/URL.
   - Score and return the top 4–6 relevant chunks per question so local Ollama models stay fast and focused.
4. Keep session documents in client state (`sessionStorage` / memory only; no database or auth required for v1).

### Phase 4: Google-First Online Answer Engine (Auto-Failover + Hotkey)

1. Build a resilient per-model fallback router in `src/lib/providers/router.ts` using `@google/genai` and `process.env.GEMINI_API_KEY`:
   - **Priority Cascade (Google Online Models First):**
     1. `gemini-4-hydrogen`
     2. `gemini-3.8-flash`
     3. `gemini-3.6-flash`
     4. `gemini-3.5-flash-lite`
     5. `gemini-3.1-flash-lite`
     6. `gemma-4-31b-it`
   - **Optional Last-Resort Fallbacks (only if all Google models fail/rate-limit):** Groq (`GROQ_API_KEY`) -> OpenRouter (`OPENROUTER_API_KEY`) -> Local Ollama (`OLLAMA_BASE_URL`, disabled by default in UI settings).
   - **Per-Model 429 Circuit Breaker:** Track cooldowns per model ID (`Map<string, number>`). On HTTP `429`, `503`, or a `3500ms` first-token timeout, put only that model ID on a 60-second cooldown (or `Retry-After` duration) and immediately fail over to the next Google model before opening the client stream.
   - Return `X-Model-Used` and `X-Failover-Reason` headers so `AnswerPane.tsx` displays a small badge showing which model answered.
2. Build `src/lib/prompts/interview-system.ts`:
   - Enforce **Answer Language Mode**: `Auto-Match` (mirrors interviewer's English/Tagalog/Taglish), `English`, `Tagalog`, or `Taglish (Natural Workplace)`.
   - Instruct the model to read English resumes/docs seamlessly even when answering in Tagalog or Taglish.
   - Enforce scannable output: **3–4 punchy talking-point bullets** first, followed by an optional collapsible **STAR / Deep-Dive** breakdown, citing sources like `[Resume.pdf]` or `[Company URL]`.
3. Add **Hybrid Triggering**:
   - Global shortcut **`Ctrl/Cmd + Space`** ("Answer Now") uses the latest transcript window to stream an immediate response.
   - Optional toggle for auto-triggering after a 2.5s post-question silence.
   - Manual text input box in `TranscriptPane` to type or paste questions anytime.
n
4. Implement `llm-ollama.ts` targeting `process.env.OLLAMA_BASE_URL || "http://localhost:11434"` with configurable model name (default: `qwen3:8b`, quick preset option for `gemma4`).
5. Build `src/lib/prompts/interview-system.ts`:
   - Enforce **Answer Language Mode**: `Auto-Match` (mirrors interviewer's English/Tagalog/Taglish), `English`, `Tagalog`, or `Taglish (Natural Workplace)`.
   - Instruct the model to read English resumes/docs seamlessly even when answering in Tagalog or Taglish.
   - Enforce scannable output: **3–4 punchy talking-point bullets** first, followed by an optional collapsible **STAR / Deep-Dive** breakdown, citing sources like `[Resume.pdf]` or `[Company URL]`.
6. Add **Hybrid Triggering**:
   - Global shortcut **`Ctrl/Cmd + Space`** ("Answer Now") uses the latest transcript window to stream an immediate response.
   - Optional toggle for auto-triggering when a question mark or 2.5s post-question silence is detected.
   - Manual text input box in `TranscriptPane` to type or paste questions anytime.

### Phase 5: Split-Pane Dark UI

- **Top Status Bar:** Connection pills (`Tab Audio`, `Mic`, `STT Engine`, `LLM: Mock/Ollama`, `Docs Loaded`) + `Answer Now (Ctrl+Space)` button.
- **Left Pane (30%):** Audio controls, audio level meter, live timestamped transcript feed, manual question input.
- **Center Pane (45%):** Streaming AI talking points, Language toggle (`Auto` / `EN` / `TL` / `Taglish`), Format toggle (`Bullets` / `STAR`), source badges, and copy/clear controls.
- **Right Collapsible Drawer (25%):** Drag-and-drop doc uploader, URL paste input, loaded source list with delete toggles, and Settings (STT backend, Whisper model size, Ollama URL/model, optional free Tavily/Exa key).

---

## 5. Verification & Testing Plan

1. **Unit Tests (Vitest):**
   - `document-parser.test.ts`: Verify TXT, MD, and mocked PDF/DOCX extraction and empty/corrupt file error handling.
   - `bm25.test.ts`: Verify top chunks retrieve matching resume entries even for mixed Taglish queries (e.g., _"Ano experience mo sa Next.js at backend?"_).
   - `answer-route.test.ts`: Verify Mock Mode streaming response format and graceful fallback error message if Ollama is unreachable.
2. **Build & Type Safety:**
   - Run `npm run lint`, `npx tsc --noEmit`, and `npm run build` with zero errors.
3. **Browser Verification (Mock Mode):**
   - Launch dev server (`npm run dev`), open the app in Browser Agent with **Mock Mode** enabled.
   - Upload a sample `.txt` or `.md` resume, type a Taglish question in the manual input, verify streaming bulleted output and `[Source]` badge render cleanly across the 3-pane layout with zero console errors.
