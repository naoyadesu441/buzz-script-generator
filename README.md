# Buzz Script Generator

**[@mugiwara_naoya](https://x.com/mugiwara_naoya)**  
X: [mugiwara_marketer_naoya (@mugiwara_naoya)](https://x.com/mugiwara_naoya)

A static Next.js app that generates **25, 50, or 100** post ideas for **Threads** or **Instagram**. You paste your own Gemini API key from Google AI Studio; the key and history stay in the browser (`localStorage`). There is no server-side API of our own.

Live: [buzz-script-generator.pages.dev](https://buzz-script-generator.pages.dev/)

> 日本語の要約: 自分の Gemini API キーをブラウザに入れて、Threads / Instagram 向けの投稿アイデアを 25・50・100 本まとめて作る静的アプリです。キーはサーバーに送りません。

## What it does

- Choose an output platform (Threads or Instagram) and one or more reference styles (YouTube, Threads, TikTok, X, Instagram)
- Enter a theme yourself, or pick a genre and let Gemini suggest themes
- Generate ideas with a hook, body, and hashtags
- Save a short history locally, and export ideas as CSV
- Show a simple daily usage gauge aimed at Gemini’s free-tier style limits
- Includes privacy and terms pages

The model call is `gemini-2.5-flash` from the browser, with thinking disabled so responses can stay in JSON mode. The project started from a Cloudflare Pages starter template; this repository is the finished client app, deployed with `output: 'export'` and Wrangler Pages direct upload.

## Run locally

```bash
npm install
npm run dev
```

Build a static export to `out/`:

```bash
npm run build
```
