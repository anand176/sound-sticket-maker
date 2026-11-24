# 🔊 Sound Sticker Maker

Make WhatsApp-ready stickers with sound, entirely in the browser (no backend, no uploads).

**No backend needed.** It's one static HTML file, and all processing (video, audio, encoding) runs in the user's browser.

**Features**
- Max length toggle: 10 s (WhatsApp sound-sticker limit) or 30 s (extended, for video sharing)
- Video: load MP4, MOV or WebM; trim start and length on a thumbnail timeline; use the video's own sound or replace it; crop, zoom, rotate and mirror; adjust brightness, contrast and saturation, or pick a preset filter
- Image: drop, paste or pick an image; drag, zoom, pinch and rotate it; remove a plain background; add a caption, white outline or rounded corners
- Sound: record from the mic or load any audio/video file; trim to 10 s or less with a waveform view; fade in/out and normalise volume
- Exports:
  - `sticker.webp`: 512×512, transparent, under 100 KB (WhatsApp's sticker spec)
  - `sticker-sound.m4a` / `.ogg` / `.wav`: the trimmed clip
  - `sound-sticker.mp4` (or `.webm`): a 512×512 video with the audio and an optional bounce animation
  - Share button: opens the native share sheet on phones so you can send straight to WhatsApp

## Deploy

It's a single static `index.html`.

**Vercel**
```bash
npm i -g vercel
cd sound-sticker-maker
vercel --prod
```
Or push the folder to GitHub, then go to vercel.com/new and import the repo. Leave Framework set to "Other" and accept the defaults.

**Other options:** Netlify Drop (drag the folder onto app.netlify.com/drop), GitHub Pages or Cloudflare Pages all work.

> The mic needs HTTPS. Vercel, Netlify and the other hosts above provide it automatically, and it also works on `localhost` (`npx serve .`).

## Browser notes
- Safari can't encode WebP, so the sticker falls back to PNG there.
- Video comes out as MP4 in Chrome and Safari, and as WebM in Firefox.
