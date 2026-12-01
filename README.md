# Hi, I'm Mike Trainor

I lead AI and creative technology for production teams. I've spent 20+ years in film and TV post-production (Paramount, A+E Networks), and most recently I was Head of AI & Creative Technologies at Ackerley Creative, a documentary and YouTube studio. I'm working toward an MS in Artificial Intelligence at CU Boulder, and I teach generative AI to working creatives through Machine Cinema.

## At Ackerley Creative

- **Self-hosted Slack agent:** I built and deployed Hermes, a Slack agent running a local Qwen model on an M2 Ultra. It handled an estimated 1,000+ equipment check-ins and checkouts by chat across about 50 shoot days in four months.
- **Equipment tracking from scratch:** 419 tagged assets worth about $148K, with more than 2,800 check-outs and check-ins logged by 27 crew members in under six months.
- **AI rough cutting:** I moved Quickture from trial into paid production use on about 11 spots, saving roughly one editor shift per spot (about 100 editor hours).
- **Voice cloning:** consent-based cloned voiceover on 21 spots, removing a wait of a day or more for each pickup session.
- **Local AI platform:** Ollama and Open WebUI, giving the team multi-model access with no client data leaving the building.

## Projects

These are working prototypes built with an AI coding agent at my direction. I set the problem, the rules and the tests, and I check the results.

**[Gear Desk](https://github.com/Mikeman3k/gear-desk)**: a personal open-source rebuild of the Slack gear desk I designed and ran at Ackerley. Crews check gear out and in, reserve it for a future day ("I want a tripod on Friday"), and get reminders in Slack when it's overdue. It runs on a local model (Llama 3.1 8B via Ollama) with an optional AssetTiger backend.

**[Firm Memory](https://github.com/Mikeman3k/firm-memory)**: a grounded, permissioned memory for what a venture firm hears in calls. Every stored fact has to quote its source, access is checked before retrieval, and answers cite their facts. It runs locally on Ollama, and I wrote a [one-page memo](https://github.com/Mikeman3k/firm-memory/blob/main/memo/PrimaryOS-memo.pdf) to go with it.

## How I build

- **The model proposes, the code decides.** Rules (no double check-outs, no unsourced facts, no peeking at restricted data) are enforced in plain code, not in the prompt.
- **Measured, not assumed.** Each repo ships an eval set that scores what the agent actually *did*, with the real pass rate in the README.
- **Local and private by default.** Everything runs on a laptop with open models, so no data leaves the machine.

## Contact

[LinkedIn](https://www.linkedin.com/in/michaeljtrainor)
