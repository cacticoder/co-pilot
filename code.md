# Project Rules: AI Interview Assistant

## Tech Stack
- Next.js (App Router), TypeScript, Tailwind CSS.
- Server-side API routes for all LLM calls, web search grounding, and document parsing (PDF/DOCX/TXT/MD).

## Architecture & Constraints
- Never expose API keys to the client bundle; validate all env vars on the server.
- Audio Capture: Use `navigator.mediaDevices.getDisplayMedia({ video: true, audio: true })` to grab tab audio from Google Meet/Zoom/Teams tabs. Extract only the audio track (`stream.getAudioTracks()[0]`) and stop the unused video track immediately to save CPU.
- Provide clear UI indicators showing whether Tab Audio, Mic, Document Context, and Web Search Grounding are active.
- Keep AI answers ultra-scannable during live calls: bulleted talking points first, expandable deep-dive below, streamed token-by-token.

## Verification
- After implementing or modifying features, run `npm run build` and `npm run lint` to verify zero TypeScript or build errors before finishing.
