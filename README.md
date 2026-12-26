# Kling Studio starter (Android-first PWA)

This is the first-stage app shell, designed to be edited and tested from an Android phone.

## Included
- Responsive mobile interface
- Prompt enhancer (local prompt formatting; not an AI model)
- Saved prompts (browser local storage)
- Local video library (IndexedDB)
- Image selection placeholder for a later image-to-video module
- PWA manifest and service worker

## Important limitations
- No video-generation engine is connected yet. The Generate button intentionally explains this instead of pretending to create a video.
- The prompt enhancer is a simple local helper, not a remote language model.
- This prototype has no secure login or server-side privacy controls.
- Videos stored in browser storage may be removed if browser data is cleared. Keep original copies in your phone's Downloads/Gallery.
- Do not upload sensitive footage until secure access and storage are implemented.

## Easiest phone-only next step
1. Download and extract the ZIP on your Android phone.
2. Open `index.html` in a browser to inspect the interface. Some browser features such as offline installation need HTTPS hosting.
3. For a proper installable PWA, publish the files to an HTTPS host. Do not use a public link for private footage until authentication is added.
4. Next, connect a real GPU inference backend through a server-side API. Never put private API keys in `index.html`.

## Why generation is not included
High-quality video models need powerful NVIDIA GPUs. The HunyuanVideo 1.5 project lists a 14 GB GPU-memory minimum with model offloading. A phone cannot run that model locally. Free GPU availability is limited and cannot be assumed.
