CLIPFORGE AI 4.0 — FREE BROWSER CREATOR STUDIO
================================================

WHAT THIS VERSION DOES
- Upload a video file and preview it locally in your browser.
- Preview public YouTube embeds (preview only; it does not download YouTube videos).
- Suggest candidate moments using local audio loudness and visual-change signals.
- Optional local Whisper tiny speech transcription in the browser (first run downloads model files).
- Export timed SRT subtitles from Whisper transcript chunks.
- Add transcript speech chunks to the clip range editor.
- Edit up to 10 clip ranges and batch-export MP4 clips in a ZIP with FFmpeg WebAssembly.
- Make vertical 9:16, square 1:1 or landscape 16:9 clips using centre crop.
- Build scene-by-scene text-to-video prompts and manual SRT captions.

WHAT IS NOT INCLUDED
- This is a static website, not a hosted SaaS product with accounts, cloud projects or a job queue.
- Whisper tiny is speech-to-text, not a semantic highlight judge. Review all transcript text and suggested clips.
- No speaker diarisation, reliable word-by-word timing, face tracking or animated karaoke captions.
- The prompt studio creates a script/blueprint; it does not render AI video. No unlimited free text-to-video API is bundled.
- YouTube URLs are preview-only. Upload a source video you own or are authorised to edit. Do not bypass download restrictions.
- Browser-only processing can be slow or run out of memory on long videos/mobile devices. Desktop Chrome is recommended for exports and transcription.
- FFmpeg, JSZip and Transformers.js are loaded from public CDNs; internet access is required. Whisper model files are downloaded from Hugging Face and cached where the browser permits.
- No API keys are requested or stored. Do not add private API keys to this public HTML site.

HOW TO OPEN IT LOCALLY
1. Unzip ClipForge_AI_v4.zip.
2. Open the clipforge-ai folder.
3. For best compatibility, serve index.html through a local static server or publish it using the steps below. Some browsers restrict advanced features on file:// pages.

PUBLISH FREE WITH NETLIFY DROP (EASIEST)
1. On a computer, unzip ClipForge_AI_v4.zip.
2. Open https://app.netlify.com/drop in Chrome.
3. Drag the clipforge-ai folder (not the ZIP file) onto the Netlify Drop page.
4. Wait for deployment. Netlify gives you a public URL ending in netlify.app.
5. Open that URL on your phone. Bookmark it or add it to your home screen.
6. Keep the site public; do not upload private source videos or credentials to the hosting folder. Video editing runs locally in each visitor's browser.

PUBLISH FREE WITH GITHUB PAGES
1. Sign in/create a free account at https://github.com.
2. Create a new public repository named clipforge-ai.
3. Upload index.html from the clipforge-ai folder to the repository root.
4. Open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
6. Wait for GitHub Pages to publish. Your URL will look like https://YOUR-USERNAME.github.io/clipforge-ai/.

CUSTOM DOMAIN
A custom .com domain usually costs money. Start with the free netlify.app or github.io address. I cannot register or publish under your account without you completing the account steps.

USAGE
1. Open your published site.
2. Upload an authorised MP4/MOV video.
3. Tick the rights confirmation.
4. Use Find candidate moments for signal-based suggestions.
5. Open Captions > Transcribe uploaded video for optional Whisper transcription.
6. Download timed SRT or add transcript chunks to the clip editor.
7. Review/edit start and end times, choose 9:16, and export clips ZIP.
8. If processing fails on a phone, retry with a shorter/lower-resolution video on desktop Chrome.

PRIVACY
The uploaded source video is processed in your browser and is not uploaded to a ClipForge server because this build has no backend. Third-party libraries and model files are fetched from public CDNs/model hosting. Do not use a shared/public device for private videos.

