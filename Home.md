# LlamaSolutions wiki

Last updated: 2 November 2026

## What is LlamaSolutions?

LlamaSolutions is a chatbot web app built for use within Otago Polytechnic. People can chat by typing or by voice, search the web, upload files and PDFs, and keep chats on their own device with local incognito.

The AI runs on small models on the school's own AI machine (using LM Studio). The app itself is a Next.js project.

Anything marked **TODO** is something we were not sure about. Please check it against the code, fill it in, then delete the TODO.

## Pages

1. [[System overview](https://claude.ai/chat/01_System_Overview)](01_System_Overview): how the pieces fit together
2. [[Environment setup and service ownership](https://claude.ai/chat/02_Environment_Setup_and_Service_Ownership)](02_Environment_Setup_and_Service_Ownership): settings, keys, and who owns which account
3. [[Deployment and recovery runbook](https://claude.ai/chat/03_Deployment_and_Recovery_Runbook)](03_Deployment_and_Recovery_Runbook): how to deploy, check things, and fix problems
4. [[Chat, storage and privacy](https://claude.ai/chat/04_Chat_Storage_and_Privacy)](04_Chat_Storage_and_Privacy): what is saved and what leaves the app
5. [[PDF ingestion and model context](https://claude.ai/chat/05_PDF_Ingestion_and_Model_Context)](05_PDF_Ingestion_and_Model_Context): how uploaded PDFs reach the model
6. [[Moderation behavior and failure policy](https://claude.ai/chat/06_Moderation_Behavior_and_Failure_Policy)](06_Moderation_Behavior_and_Failure_Policy): the safety check and what happens when it breaks
7. [[Testing and release checklist](https://claude.ai/chat/07_Testing_and_Release_Checklist)](07_Testing_and_Release_Checklist): commands and a quick smoke test

## Three things to know before you touch anything

1. **The app lives in the `chatbot` folder, not the repo root.** When we forgot this, Vercel showed a 404. The Vercel Root Directory must be set to `chatbot`.
2. **Moderation calls OpenAI separately from chat.** Chat uses LM Studio, but the moderation code calls OpenAI, so message text may leave the polytechnic and an OpenAI key may be needed. See page 4 and page 6.
3. **The README and the code may not match.** The README talks about Gateway and cloud models, but the current model list and provider files look centered on LM Studio. **TODO:** make the README match the code before handing over.

## Who to ask

* Original team: Hazel, Hugo, Siqi
* Academic supervisor: David Rozado
* Person who looks after the school AI machine: Rob Broadley