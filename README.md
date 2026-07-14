# Tickline — Local Neural Text to Speech

A self-hosted, completely free Text-to-Speech web app. It turns text (typed,
pasted, or uploaded as `.txt` / `.docx` / `.pdf`) into natural-sounding
speech using Microsoft's free Edge neural voices, entirely on your own
machine — no API keys, no subscriptions, no usage limits.

This guide walks through everything needed to install, run, and deploy the
project, written for someone setting it up for the first time.

---

## 1. What's in this project

```
tts-app/
├── backend/          Node.js + Express API server
│   ├── src/
│   │   ├── routes/        HTTP route handlers (voices, upload, tts jobs)
│   │   ├── services/      Core logic: edge-tts wrapper, ffmpeg, job queue, file parsing
│   │   ├── middleware/     Upload validation, error handling
│   │   ├── utils/          Text chunking, sanitization, validation, file signatures
│   │   └── types/          Shared TypeScript types
│   ├── test/                Standalone correctness tests (chunking, audio, voice parsing)
│   ├── uploads/              Temporary storage for uploaded files (auto-cleaned)
│   ├── generated/            Final generated audio files served for download
│   ├── temp/                 Per-job scratch space for audio chunks (auto-cleaned)
│   └── .env.example          Configuration template
│
└── frontend/          React + TypeScript + Vite single-page app
    └── src/
        ├── components/       UI components (editor, voice panel, player, etc.)
        ├── hooks/            Reusable React hooks (polling, audio player, undo/redo, theme)
        ├── services/         API client
        ├── utils/            Text statistics helpers
        └── types/            Shared TypeScript types
```

The backend never calls any paid API. It shells out to the open-source
`edge-tts` command-line tool, which talks to the same free neural voice
service that powers Microsoft Edge's "Read Aloud" feature, and uses
`ffmpeg` to merge and convert audio.

---

## 2. Prerequisites

You need three things installed on your machine before the app will work:
**Node.js**, **Python** (for `edge-tts`), and **FFmpeg**.

### 2.1 Install Node.js (v18 or newer)

- **Windows / macOS:** download the LTS installer from
  [nodejs.org](https://nodejs.org) and run it.
- **macOS (Homebrew):** `brew install node`
- **Ubuntu / Debian:** 
  ```bash
  curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
  sudo apt-get install -y nodejs
  ```

Verify it installed correctly:
```bash
node --version   # should print v18.x.x or higher
npm --version
```

### 2.2 Install Python 3.8+ and `edge-tts`

`edge-tts` is a small, actively maintained, open-source Python package that
talks to Microsoft's free neural TTS service. It is **not** a Node.js
package, which is why the backend launches it as a subprocess.

**Check if Python is already installed:**
```bash
python3 --version   # macOS/Linux
python --version    # Windows
```
If it's missing, install it from [python.org](https://www.python.org/downloads/)
(Windows/macOS) or via your package manager (`sudo apt-get install python3
python3-pip` on Ubuntu/Debian).

**Install edge-tts:**
```bash
pip install edge-tts
```
On some Linux distributions `pip` is locked down for system-wide installs.
If you see an "externally-managed-environment" error, either use:
```bash
pip install --user edge-tts
```
or install [pipx](https://pipx.pypa.io/) and run `pipx install edge-tts`.

**Verify it works:**
```bash
edge-tts --list-voices
```
This should print a list of dozens of voices. If the command is "not
found," the Python scripts directory likely isn't on your `PATH` — see
section 6 (Troubleshooting) below.

### 2.3 Install FFmpeg

FFmpeg merges the audio chunks for long documents into a single file and
converts between MP3 and WAV.

- **Windows:** Download a build from
  [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) or
  [ffmpeg.org](https://ffmpeg.org/download.html), unzip it, and add the
  `bin` folder to your system `PATH`.
- **macOS (Homebrew):** `brew install ffmpeg`
- **Ubuntu / Debian:** `sudo apt-get install ffmpeg`

**Verify it works:**
```bash
ffmpeg -version
```

---

## 3. Installing the project

Clone or unzip the project, then install dependencies for both the backend
and frontend. They are independent Node projects, each with their own
`package.json`.

```bash
# From the project root
cd backend
npm install

cd ../frontend
npm install
```

This downloads all required packages: Express, Multer, Mammoth (DOCX
parsing), pdf-parse (PDF parsing), fluent-ffmpeg, Zod (validation), React,
Vite, Tailwind CSS, and so on. Everything else the app needs is already
written in the `src/` folders — nothing else to generate or scaffold.

---

## 4. Configuration

The backend reads its settings from a `.env` file. Copy the provided
template and adjust if needed:

```bash
cd backend
cp .env.example .env
```

Here is what each setting does:

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `4000` | Port the backend API listens on |
| `CLIENT_ORIGIN` | `http://localhost:5173` | Frontend origin allowed by CORS |
| `EDGE_TTS_BIN` | `edge-tts` | Path to the edge-tts executable. Change this only if `edge-tts` isn't on your PATH (see Troubleshooting) |
| `FFMPEG_BIN` | `ffmpeg` | Path to the ffmpeg executable |
| `FFPROBE_BIN` | `ffprobe` | Path to ffprobe (ships alongside ffmpeg) |
| `MAX_UPLOAD_BYTES` | `26214400` (25 MB) | Max size for uploaded `.txt`/`.docx`/`.pdf` files |
| `MAX_TEXT_CHARS` | `600000` | Max characters accepted per generation request (roughly 100,000 words) |
| `CHUNK_CHAR_LIMIT` | `1800` | How many characters of text are sent to edge-tts per request. Long documents are automatically split into chunks at sentence boundaries, generated in parallel, and merged into one file — you should not need to change this |
| `CONCURRENT_CHUNKS` | `3` | How many chunks are synthesized in parallel. Raise this on a fast connection/machine to speed up large documents; lower it if you see rate-limit errors |
| `CHUNK_RETRY_LIMIT` | `3` | How many times a single failed chunk is retried before the whole job is marked failed. Only the failed chunk is retried — completed chunks are never regenerated |

The frontend needs no `.env` file for local development; Vite's dev server
proxies `/api/*` requests straight to the backend on `localhost:4000`
(configured in `frontend/vite.config.ts`).

---

## 5. Running in development mode

Open two terminals.

**Terminal 1 — backend:**
```bash
cd backend
npm run dev
```
You should see:
```
✓ edge-tts detected
✓ ffmpeg detected

TTS Studio backend listening on http://localhost:4000
```
If either checkmark is missing, generation will fail until you fix the
underlying tool installation — see Troubleshooting below.

**Terminal 2 — frontend:**
```bash
cd frontend
npm run dev
```
Vite will print a local URL, typically `http://localhost:5173`. Open that
in your browser. The app talks to the backend automatically through the
dev proxy — no extra configuration needed.

---

## 6. Troubleshooting

**"edge-tts was not found on PATH"**
This means Node couldn't launch the `edge-tts` command. Find out exactly
where pip installed it:
```bash
pip show -f edge-tts | grep Location
```
or on Windows, check `pip show edge-tts` and look for the `Scripts` folder
under your Python installation (something like
`C:\Users\<you>\AppData\Roaming\Python\Python311\Scripts\edge-tts.exe`).
Then either add that folder to your system `PATH`, or set `EDGE_TTS_BIN` in
`backend/.env` to the full path of the executable.

**"ffmpeg was not found"**
Same idea — make sure the folder containing `ffmpeg` (and `ffprobe`) is on
your `PATH`, or set `FFMPEG_BIN` / `FFPROBE_BIN` in `backend/.env` to the
full paths.

**Generation fails immediately for every request**
Run `edge-tts --list-voices` directly in your terminal. If that fails with
a network or TLS error, your network (corporate proxy, firewall, or
restrictive DNS) may be blocking `speech.platform.bing.com`, which the
free Edge TTS service uses. This app has no control over that — try a
different network, or configure your system's proxy settings so Python's
`pip`-installed tools can reach it.

**Uploaded PDF says "Could not read this PDF"**
This usually means the PDF is a scanned image with no selectable text
layer (the parser can only extract text that already exists digitally in
the file — it does not perform OCR), or the file is corrupted/password
protected. Try opening the PDF and confirm you can select/copy text from
it in a normal PDF viewer first.

**Port already in use**
Change `PORT` in `backend/.env`, or stop whatever else is using port 4000
or 5173.

---

## 7. Building for production

### 7.1 Build both projects

```bash
cd backend
npm run build      # compiles TypeScript to backend/dist

cd ../frontend
npm run build       # bundles the SPA into frontend/dist
```

### 7.2 Run the production backend

```bash
cd backend
npm start           # runs the compiled server from dist/server.js
```

Make sure `backend/.env` exists in production with `NODE_ENV=production`
and `CLIENT_ORIGIN` set to wherever you'll be hosting the frontend (e.g.
`https://speech.yourdomain.com`).

### 7.3 Serve the production frontend

`frontend/dist` is a static site (HTML/CSS/JS) — it can be served by any
static file host or web server. Two common options:

**Option A — serve it with a simple Node static server:**
```bash
npm install -g serve
serve -s frontend/dist -l 5173
```

**Option B — serve it with nginx, and proxy `/api` to the backend:**
```nginx
server {
    listen 80;
    server_name speech.yourdomain.com;

    root /path/to/frontend/dist;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 7.4 Keeping the backend running

For a real deployment, run the backend under a process manager so it
restarts automatically and survives reboots. The simplest option is `pm2`:

```bash
npm install -g pm2
cd backend
pm2 start dist/server.js --name tts-backend
pm2 save
pm2 startup     # prints the command to enable boot-time startup
```

### 7.5 Deployment checklist

- [ ] Node.js, Python + edge-tts, and FFmpeg are all installed on the
      server (not just your local machine)
- [ ] `backend/.env` exists with production values, especially
      `CLIENT_ORIGIN` matching your real frontend domain
- [ ] The server's outbound network allows HTTPS access to Microsoft's
      Edge TTS endpoint (no corporate proxy blocking it)
- [ ] `backend/uploads`, `backend/generated`, and `backend/temp` exist and
      are writable by the process running the server
- [ ] You're serving the frontend over HTTPS if it's public-facing, since
      browsers restrict some audio/clipboard features on plain HTTP

---

## 8. How the long-document pipeline works

This matters if you ever need to debug or tune generation for very large
documents (the app is designed to handle up to roughly 100,000 words):

1. **Chunking** (`backend/src/utils/textChunker.ts`): the input text is
   split at sentence boundaries (not mid-word, not mid-sentence) into
   pieces no longer than `CHUNK_CHAR_LIMIT` characters. This is
   lossless — every word from the original text appears in the output in
   the same order, exactly once. It's covered by an automated test
   (`backend/test/textChunker.test.ts`) including a 100,000-word stress
   test.
2. **Parallel synthesis** (`backend/src/services/jobManager.ts`): chunks
   are sent to `edge-tts` with up to `CONCURRENT_CHUNKS` running at once.
   If a chunk fails, only that chunk is retried (up to
   `CHUNK_RETRY_LIMIT` times) — completed chunks are never thrown away or
   regenerated.
3. **Merging** (`backend/src/services/audioService.ts`): once every chunk
   has succeeded, FFmpeg's concat demuxer stitches them together in
   original order into a single MP3 or WAV file. This is a direct stream
   copy, not a re-encode, so there's no quality loss or re-encoding
   artifacts introduced by merging.
4. **Serving**: the same merged file is used for both the in-browser
   player (`/api/tts/jobs/:id/stream`) and the download link
   (`/api/tts/jobs/:id/download`), so what you hear is guaranteed to be
   byte-for-byte identical to what you download.

---

## 9. Running the test suite

The backend includes standalone correctness tests that don't require a
running server (they exercise the chunking, audio merging, and voice-list
parsing logic directly):

```bash
cd backend
npx tsx test/textChunker.test.ts
npx tsx test/audioService.test.ts
npx tsx test/voiceParser.test.ts
```

All three should print `PASS` for every check and end with
`All ... tests PASSED`.

---

## 10. Supported languages and voices

Out of the box, the app exposes Microsoft Edge's neural voices for:

- **English (United States)** — male and female voices
- **Vietnamese** — male and female voices

Voices are discovered live from `edge-tts --list-voices` each time the
backend starts (cached for an hour), so if Microsoft adds new English-US
or Vietnamese voices later, they'll show up automatically with no code
changes.

**To add another language:** open
`backend/src/services/edgeTtsService.ts` and add the new locale code
(e.g. `fr-FR` for French) to the `SUPPORTED_LOCALES` set in
`listSupportedVoices()`, and add a matching entry to the
`localeToLanguageLabel()` map so it has a friendly display name. No other
changes are required — the voice picker on the frontend renders whatever
the backend returns.

---

## 11. License and cost

This project uses only free, open-source tooling:

- **edge-tts** — open-source, MIT-licensed, uses Microsoft Edge's public
  read-aloud service
- **FFmpeg** — open-source, LGPL/GPL depending on build
- Everything else (React, Express, etc.) — open-source, MIT-licensed

There are no API keys, no per-character or per-minute billing, and no
usage caps beyond what you configure yourself in `.env`. Running this
application costs nothing beyond your own server/electricity.
