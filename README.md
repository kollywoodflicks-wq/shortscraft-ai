🎬 ShortsCraft AI Studio
​A Claude-style conversational YouTube Shorts (9:16) creative & technical production studio built as a zero-dependency, single-file web application (index.html).
​Communicate naturally in Tanglish (or English), unpack multi-skill .zip repositories with /skill-creator, inspect all file formats in the browser, and render Three.js .html animations to exact-duration 1080×1920 MP4 videos.
​✨ Key Features
​Claude-Style Distraction-Free Chat UI: Clean single-column dark workspace (#191918) with live typewriter response reveal, Auto Fast vs MAX Effort mode toggle, and mobile-first responsive layout.
​/skill-creator & Slash Command Palette (/):
​Type / in the chat box to trigger /skill-creator or any of your saved custom skills.
​Attach a .zip skill repository, SKILL.md, or workflow description—the studio unpacks and analyzes it and presents interactive Save Skill / Save All Skills cards right in the chat stream.
​All-Files Deep Client-Side Inspector (+, Drag & Drop, Ctrl+V):
​ZIP Archives (.zip): Unpacks directory trees, detects SKILL.md / skill.json definitions, filters out lockfiles/binaries, and feeds full extracted text to the AI.
​Images (.png, .jpg, .webp, .gif): Checks dimensions and 9:16 aspect ratio and sends multimodal image data directly to Gemini Vision.
​PDF Documents (.pdf): Extracts text page-by-page client-side using pdf.js.
​3D Models (.glb): Parses binary glTF 2.0 headers for mesh counts, materials, nodes, and animations.
​Video & Audio (.mp4, .webm, .mov, .mp3, .wav): Extracts duration and resolution metadata.
​Code & Text (.html, .py, .json, .md, .txt, .yaml, .csv): Reads full file contents with line counts.
​Exact-Duration Headless 1080×1920 MP4 Renderer:
​Automatically detects the animation duration from Three.js .html code (or uses a custom duration requested in chat).
​Renders deterministic 30 FPS frames off-screen in 1080×1920 (9:16) and muxes an H.264 .mp4 file in the browser via WebCodecs + mp4-muxer (with MediaRecorder fallback).
​Unlimited BYOK & Local LLM Support:
​Connect your own Google Gemini API Key, Anthropic Claude API Key, OpenRouter API Key, or local Ollama endpoint (http://localhost:11434/api/chat).
​🚀 Quick Start (GitHub Pages)
​1. Upload index.html and this README.md to your GitHub repository.
​2. Go to Settings → Pages.
​3. Under Build and deployment → Branch, select main (/ (root)) and click Save.
​4. Open your live site URL (https://<your-username>.github.io/<repo-name>/).
​5. Click Model & Unlimited API in the sidebar, paste your free API key from Google AI Studio, and click Save.
​6. (Optional) In Chrome on Android/Desktop, select Add to Home screen / Install app to run it as a standalone app.
​🛠️ Tech Stack
​UI & Styling: HTML5, Tailwind CSS (CDN), Inter & JetBrains Mono
​Parsing & Inspection: JSZip, PDF.js, Marked.js, custom binary glTF .glb parser
​Video Encoding: Browser VideoEncoder (WebCodecs API) + mp4-muxer
