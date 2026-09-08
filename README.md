# 🎂 Happy Birthday Wish

A beautiful, interactive birthday greeting website. Tap the cake to celebrate!

## Features

- 🎂 CSS-art birthday cake with flickering candle animations
- 💥 Particle burst effect on tap
- 🎉 Full-screen confetti celebration
- ✨ Floating hearts & sparkle effects
- 🎵 Background birthday music
- 📱 Mobile-first, fully responsive design

## Quick Start

1. Open `index.html` in any browser — that's it!

## Adding Music

Place your birthday audio file at:

```
audio/birthday.mp3
```

The music will automatically play when the cake is tapped. Any `.mp3` file will work.

> **Tip:** You can find royalty-free birthday music on sites like [Pixabay](https://pixabay.com/music/search/happy%20birthday/) or [Free Music Archive](https://freemusicarchive.org/).

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings** → **Pages**
3. Under *Source*, select **Deploy from a branch**
4. Choose `main` branch and `/ (root)` folder
5. Click **Save**
6. Your site will be live at `https://<username>.github.io/<repo-name>/`

## Customization

| What | Where |
|------|-------|
| Birthday message | Edit the `<div class="message-container">` section in `index.html` |
| Colors | Modify CSS custom colors (search for hex codes like `#e8a87c`, `#f4a4b8`) |
| Confetti colors | Update the `palette` array in the `fireConfetti()` function |
| Number of candles | Add/remove `<div class="candle">...</div>` blocks |

## Tech Stack

- Vanilla HTML, CSS, JavaScript
- [canvas-confetti](https://github.com/catdad/canvas-confetti) (CDN, ~6KB)
- [Google Fonts](https://fonts.google.com/) (Playfair Display + Dancing Script)

## License

Made with 💖 — feel free to customize and share!
