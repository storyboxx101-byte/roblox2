BLOCKY 3D STORY VIDEO — Antigravity Edition (9:16 Full HD)
=============================================================

Makes narrated, word-captioned 9:16 Full HD (1080x1920) story shorts with blocky toy avatars in a lit 3D town,
rendered 100% in code on your computer using Three.js + Remotion (no AI image or video generators).

Streamlined 4-step workflow in Google Antigravity:
  1. Title & Script   -> Pick from 10 titles -> approve script
  2. Voice-over       -> Share your voice recording -> aligned & pause-checked
  3. Preview          -> Cast sheet + 9:16 storyboard + mixed audio in one step -> reply "render"
  4. Render & Auto-QA -> Full HD 1080x1920 MP4 + automated QA score & lessons


WHAT IS IN THIS ZIP
-------------------
  blocky-3d-story-video/   The Antigravity skill (all 28 sound effects are already bundled inside template/sfx/)
  README.txt               This guide


REQUIREMENTS
------------
  - Google Antigravity (IDE or CLI) on Windows, macOS, or Linux
  - Node.js 18 or newer            https://nodejs.org
  - Python 3.10 or newer           https://www.python.org
    (Windows note: Antigravity can help install Python via winget if not installed yet.)
  - ~2 GB free disk space + internet connection for first-time setup
    (downloads npm/Python libraries, Remotion headless browser ~131 MB, and Whisper speech alignment model)


HOW TO INSTALL & RUN IN ANTIGRAVITY
-----------------------------------
  Option A — Install in a project folder (recommended):
    1. Open an empty folder in Antigravity.
    2. Copy the  blocky-3d-story-video  folder into:
         <your-folder>\.agents\skills\blocky-3d-story-video
       (Or install globally for all projects at:
         C:\Users\<you>\.gemini\config\skills\blocky-3d-story-video  on Windows
         ~/.gemini/config/skills/blocky-3d-story-video              on macOS/Linux)
    3. Say:   make a blocky story video

  Option B — Run directly from the zip:
    1. Open an empty folder in Antigravity.
    2. Upload this zip in chat and say:   run this skill

  Antigravity will automatically create your  blocky-studio  workspace, install dependencies, and guide you through
  the 4 steps.


OUTPUT FORMAT & SOUND
---------------------
  - Every video renders in 9:16 Full HD (1080x1920, 30 fps) with a ~1-minute (175-205 word) script by default,
    ready for YouTube Shorts, Reels, and TikTok.
  - All 28 sound effects (18 edit punctuation sounds + 10 CC0 world sounds like rain, fire, splash, thunder,
    and crowds) are already built into  template/sfx/  — see  sfx/credits.json  for CC0 credits.
  - Background music: share any music track (or video to extract audio from) during Step 2 or Step 3, or let the
    studio generate a clean ambient pad automatically. Make sure you have rights to any music you supply.
