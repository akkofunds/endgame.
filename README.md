# endgame.

Unified AI chat with the original cinematic introduction. Deploy to Vercel (framework Other, no build command, default root/output). GitHub Pages cannot run the API.

## Setup
1. Create a Vercel project importing this repository.
2. Set ENDGAME_ACCESS_TOKEN to a long random private password in project Environment Variables.
3. Add OPENROUTER_API_KEY from https://openrouter.ai/settings/keys, optionally GROQ_API_KEY from https://console.groq.com/keys and GEMINI_API_KEY from https://aistudio.google.com/apikey. Keep provider accounts on free tiers; direct provider requests are not inherently free if billing is enabled. Never commit keys.
4. Redeploy, enter the intro, click API access, enter your private password. Models load automatically.

OpenRouter catalog filters zero-price :free models; auto can fall back to configured direct providers. Direct provider model IDs may change. Compare sends two requests and consumes both quotas. Local history is stored in this browser; do not use on shared devices for sensitive chats. Provider privacy policies apply. Responses are currently non-streaming; usage enforcement is at provider level. No public multi-user auth or cloud history. Intended for personal use. No live provider or browser testing performed.
