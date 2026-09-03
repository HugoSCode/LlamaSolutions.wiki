# Chatbot Template Comparison

Ranked by fit for our project (LM Studio backend, client/server split, voice + file upload down the line).

## 1. Open WebUI
**Repo:** https://github.com/open-webui/open-webui

The most popular self-hosted frontend for local models right now.

**Advantages**
- Built specifically for exactly our setup — talks to LM Studio/Ollama-style local servers out of the box, so a huge chunk of the "get server running" objective is already solved
- RAG (file upload) and voice input/output are already built in, not something to bolt on later
- Actively maintained, large community, very polished for a free tool

**Disadvantages**
- It's a full app, not a lightweight component — customizing beyond theming means digging into its Svelte codebase
- Less suited if you want a widget embedded in an existing site rather than a standalone app

---

## 2. Chatbot UI
**Repo:** https://github.com/mckaywrigley/chatbot-ui

The most-starred open-source ChatGPT clone (33k+ stars), rebuilt on Next.js, Supabase, and shadcn/ui, with a model switcher covering 80+ models including local Ollama.

**Advantages**
- You control your own data via a Supabase Postgres backend rather than a black-box service
- shadcn/ui components mean genuinely easy restyling
- File attachments and prompt templates included

**Disadvantages**
- Supabase adds a moving part (auth, DB) you need to set up even for a solo/small-team project
- Model switching is built around hosted APIs primarily — local model support is there but secondary

---

## 3. Vercel AI Chatbot
**Repo:** https://github.com/vercel/ai-chatbot

**Advantages**
- Streaming, message history, and abort handling work out of the box via the Vercel AI SDK — the cleanest streaming implementation of the bunch
- Officially maintained by Vercel

**Disadvantages**
- The UI layer is minimal — basic message bubbles, no conversation sidebar, no citations — you build the rest yourself
- Next.js-specific, and no first-class local-model story (you're wiring LM Studio in yourself)

---

## 4. LibreChat
**Repo:** https://github.com/danny-avila/LibreChat

**Advantages**
- Supports multiple model providers behind one interface, letting you route between commercial APIs and local models
- Most feature-complete out of the box (RAG, voice, presets, multi-user)

**Disadvantages**
- Self-hosting requires real server/DevOps management, and high-volume use can get engineering-heavy
- Heaviest to customize visually — it's built as a finished product, not a starting skeleton
