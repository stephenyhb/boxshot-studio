# 📦 BoxShot Studio

> Studio-quality product photos of gift boxes with custom ribbons — free, instant, AI-powered.

BoxShot Studio is a tiny single-page web app that turns a short text description into a product-style mockup image using [Pollinations AI](https://pollinations.ai). Built for packaging designers, e-commerce sellers, and anyone who needs quick "what would this look like on a shelf" mockups without firing up Photoshop.

**Live demo:** https://stephenyhb.github.io/boxshot-studio

## ✨ Features

- 🎨 6 image models (Flux, NanoBanana, Kontext, GPT Image, Z-Image, Klein) — switch on the fly
- 🎀 4 built-in ribbon presets (red bow, gold vintage, red cross, pink pastel) — click to apply
- 📐 3 size options (square, portrait, landscape)
- 🔐 BYOP (Bring Your Own Pollen) — paste your own Pollinations `sk_` key to use your own balance; otherwise falls back to the shared free tier
- 💾 Browser-local key storage (never sent to any server)
- ⌨️ Cmd/Ctrl+Enter to generate
- 🆓 No signup, no ads, no tracking

## 🚀 Quick Start

### As a user
1. Open the [live demo](https://stephenyhb.github.io/boxshot-studio)
2. Type a description (or click a preset)
3. Click **Generate**
4. Download the result

For higher rate limits, paste your Pollinations API key in **⚙️ Use your own Pollinations API key** and click **Save key to this browser**.

### As a developer
```bash
git clone https://github.com/stephenyhb/boxshot-studio
cd boxshot-studio
# Just open index.html in a browser — no build step
```

To deploy to your own GitHub Pages:
1. Fork this repo
2. Settings → Pages → Source: `main` branch, root
3. Your app will be live at `https://<your-username>.github.io/boxshot-studio`

## 🧱 How it works

BoxShot Studio is a single `index.html` file (no framework, no build step, ~400 lines) that calls the Pollinations image-generation API:

```js
const url = `https://gen.pollinations.ai/image/${encodeURIComponent(prompt)}?model=flux&width=1024&height=1024`;
const resp = await fetch(url, { headers: { 'Authorization': `Bearer ${key}` } });
const blob = await resp.blob();
```

That's it. No backend, no proxy, no API key stored anywhere except the user's browser localStorage.

## 🤝 Why Pollinations?

- **Free tier available** — anyone can try it without a credit card
- **BYOP-friendly** — apps that pass the user's own key get the user to pay, the developer pays $0
- **Open-source ecosystem** — built by the community, for the community
- **Multiple models** — switch between Flux, Kontext, NanoBanana, etc. to find the right look

## 📜 License

MIT — see [LICENSE](LICENSE).

## 🙏 Credits

- Powered by [Pollinations AI](https://pollinations.ai)
- Inspired by every product photographer who has said "just mock it up in Photoshop real quick"
- Built by [@stephenyhb](https://github.com/stephenyhb)
