# n8n Quest

[![Validate content](https://github.com/malakabdelkhalek/n8n-quest/actions/workflows/validate-content.yml/badge.svg)](https://github.com/malakabdelkhalek/n8n-quest/actions/workflows/validate-content.yml)

A gamified study app for the four free courses in the official [n8n Academy](https://learn.n8n.io):

- **QS101** Quickstart
- **N8N101** Essentials
- **N8N102** Integrations
- **N8N103** In Practice

It uses the same structure as PCAP Quest.

## What's inside

- **Today**: a 27-mission study plan leading up to a target date you choose
- **Learn**: 52 lessons that follow each course's sections, plus 8 whiteboard "teacher mode" lessons
- **Hands-on builds**: 12 step-by-step workflows to build in your own n8n
- **Practice**: 175 quiz questions, 95 flashcards, redo-your-mistakes and a weak-spots map
- **Exam practice**: 20 questions in 30 minutes for each course, with 70% needed to pass
- **Lab**: practice for n8n expressions and the Code node
- **Pass it for real**: links to each course on learn.n8n.io so you can mark it passed once you get the badge

## Run it

The app is two static files, `index.html` and `content.json`. Serve them from any static host, such as GitHub Pages, or run them locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

It doesn't work if you open `index.html` straight from disk, because the browser blocks `fetch` from loading `content.json` over `file://`.

## Notes

- Syncing progress between devices and the read-aloud voice only work when the app runs as a Claude artifact. Outside Claude, those two features turn off and everything else still works.
- N8N103 needs an API key for an AI provider. The course itself uses Groq, which has a free tier.
