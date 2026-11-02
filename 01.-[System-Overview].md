# 1. System overview

<img width="955" height="500" alt="image" src="https://github.com/user-attachments/assets/8d9699bc-b284-4313-a8ad-e2b9f765c0ac" />

You type a message in your browser. Our Next.js app checks who you are, runs a safety check, and passes your message to an AI model running on the school's AI machine. The answer streams back to your screen. The chat is saved in a database unless you are using local incognito.

## The big picture

```
Browser (chat, voice, file upload)
        ↓
Next.js app (hosted on Vercel)
        ↓
   ┌────────────────┬──────────────────┬───────────────┬──────────────────┐
   ↓                ↓                  ↓               ↓                  ↓
LM Studio        Neon Postgres      Serper          OpenAI             Vercel AI Gateway
(school AI       (users and         (web search)    (moderation        (optional cloud
machine)          saved chats)                       check)             models)
```

## What each piece does

* **Browser:** the chat screen. Handles typing, voice input and file uploads.
* **Next.js app:** the brain of the project. Written in TypeScript. Uses the Vercel AI SDK to talk to models and Auth.js for login.
* **LM Studio:** runs the AI models on the school's AI machine. Our app talks to it through an OpenAI compatible API. It is only reachable from the school network.
* **Neon Postgres:** the database for users and saved chats.
* **Serper:** the service that does web search (news, stocks, weather) when search is turned on.
* **OpenAI:** used for the moderation (safety) check, separately from chat.
* **Vercel:** hosts the app and builds a preview for every pull request.

## Models available

* Qwen3 VL 4B
* GPT-OSS 20B
* Qwen2.5 VL 7B

## What happens when someone sends a message

1. The browser sends the message to the chat API route.
2. The app checks the user is signed in (or a guest).
3. The message goes through moderation.
4. If web search is on, the app looks things up through Serper.
5. If a PDF is attached, its extracted text is added to the request.
6. The request goes to the selected model through the provider setup.
7. The reply streams back to the browser.
8. The chat is saved to the database (unless local incognito is on).

## Where to find things in the code

All paths are inside the `chatbot` folder.

* Chat API route: `api/chat/route.ts` (**TODO:** add the full path)
* PDF upload route: `api/files/upload/route.ts` (**TODO:** add the full path)
* Model providers (LM Studio setup): `providers.ts` (**TODO:** add the full path)
* Moderation: `moderation.ts` (**TODO:** add the full path)
* Login and guest users: `auth.ts` (**TODO:** add the full path)
* Database schema and queries: **TODO:** add the paths