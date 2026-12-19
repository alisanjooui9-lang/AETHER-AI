# AETHER AI

**Beyond Intelligence. Beyond Limits.**

AETHER AI is a mobile-friendly Persian/English AI assistant interface.

## Current implementation

- Three-second cinematic intro.
- Landing page with AETHER branding.
- Responsive chat interface.
- Chat requests sent to the Cloudflare Worker at `/chat`.
- Uses the GPT-6.2 Sol model through the Worker.
- API key is not stored in this repository or frontend.

## Cloudflare Worker

The frontend expects:

`POST https://aetherai.alisanjooui9.workers.dev/chat`

JSON body:

```json
{
  "messages": [
    { "role": "user", "content": "سلام، خودت را معرفی کن." }
  ]
}
```

The Worker must have the `GAPGPT_API_KEY` secret configured.

## Publish with GitHub Pages

1. Open repository **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Save. GitHub will show the published URL when deployment finishes.

## Not connected yet

Image generation/editing, PDF processing, voice, web search, persistent chat history, and user accounts require additional services and backend implementation. The current landing page marks unfinished tools as being prepared rather than pretending they work.
