# Community Safety Wiki: Node.js API client

Local scam alerts and checks

A community wiki with a photo checking tool for local marketplace groups.

This is the Node.js API client version of that page. It shows the ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

## Get it running

- [ ] Node 18 or newer; no dependencies to install.
- [ ] Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## The snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Notes

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

---
Work in progress; see the roadmap. MIT licensed.
