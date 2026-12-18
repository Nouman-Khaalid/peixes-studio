# Peixes Studio

A web app that turns a script into a finished 1080p video. Live at [birchfieldco.com/peixes-studio](https://birchfieldco.com/peixes-studio).

![Peixes Studio](assets/peixes-studio.png)

## What it does
1. **Script:** you paste a script for a video.
2. **Voice:** an AI voice reads it, and Whisper times every word.
3. **Visuals:** AI image and video models make a visual for each part of the script, timed to the narration.
4. **Captions:** word-timed captions in one consistent style.
5. **Edit:** FFmpeg puts the voice, visuals, captions and music together into one 1080p video.

## Parts of the Studio
- **Studio:** script to finished video.
- **Assemble:** builds full videos from archive footage and photos.
- **Motion:** renders animated documentary clips that Claude directs shot by shot.

## How it's built
```mermaid
flowchart LR
  A[React app] --> B[FastAPI]
  B --> C[(PostgreSQL)]
  B --> D[Redis queue]
  D --> E[Workers]
  E --> F[Claude, Whisper, image, video and voice models]
  E --> G[FFmpeg and Remotion]
  G --> H[Finished video]
```

- **Backend:** Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, Dramatiq
- **Frontend:** React, TypeScript, Vite, Tailwind
- **Media:** FFmpeg, Remotion
- **Running it:** a cloud server with Docker, Google sign-in, credit billing, nightly backups and 3,400+ automated tests

## Code
The source code is private. I'm happy to walk through it on a call: [LinkedIn](https://www.linkedin.com/in/muhammadnouman-mn028) or noumanmuhammad833@gmail.com.
