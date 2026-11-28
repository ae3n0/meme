# 🎲 Random AI Meme Generator

A simple, frontend-only meme generator powered by Pollinations AI. Every time you click, it generates a random themed image and pairs it with an AI-written caption.

## ✨ What It Does

- **Random Theme**: Picks from a set of predefined visual themes (grumpy cat, alien with coffee, etc.)
- **AI Image Generation**: Uses Pollinations Image API to generate the visual
- **AI Caption Generation**: Uses Pollinations Text API to write a short, funny caption
- **Canvas Overlay**: Combines image and caption into a single meme directly in the browser
- **Free Trial Limit**: 3 free generations per session, then a friendly prompt to sign up and earn Pollen via quests

No backend. No database. Just open the page and it works.

## 🔌 Pollinations APIs Used

| API | Endpoint | Purpose |
|-----|----------|---------|
| Image Generation | `https://image.pollinations.ai/prompt/{prompt}` | Generate the meme background |
| Text Generation | `https://text.pollinations.ai/{prompt}` | Generate the caption |

Both are called directly from the browser. No API key is required for the basic free tier.

## 🎯 Free Trial & Upgrade Path

Users get **3 free meme generations** per session. After that, a modal appears inviting them to:

1. Visit the Pollinations quests page to complete tasks and earn free Pollen tokens
2. Sign up at [enter.pollinations.ai](https://enter.pollinations.ai) to continue generating

This keeps the demo lightweight while gently guiding users toward the Pollinations ecosystem.

## 🚀 How to Run Locally

1. Clone this repository
2. Open `index.html` in any modern browser
3. That's it — no build step, no dependencies

Or serve it with any static file server:

```bash
npx serve .
