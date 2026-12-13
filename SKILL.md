---
name: blocky-3d-story-video
description: Streamlined 4-step Antigravity pipeline for narrated, captioned 9:16 Full HD (1080x1920) story shorts with blocky toy avatars in a lit 3D world, rendered entirely in code (Three.js + Remotion, no AI image or video generators). Produces titles, script, aligned voice-over, cast + storyboard + mixed audio preview, then renders the 1080x1920 MP4 with automated QA review and self-improving lessons. Use whenever the user wants title ideas, a script, a storyboard, or a finished MP4 for a blocky-avatar or Roblox-style story short, says "make a video", "next video", "new titles", "run this skill", or uploads a voice-over or skill archive.
---

# Blocky 3D Story Video — Antigravity Pipeline (9:16 Full HD)

Makes a **9:16 Full HD (`1080x1920`, 30 fps)** portrait story short in a measured style: rigid block characters with flat drawn faces, a textured hazy 3D town, one white outlined word on screen at a time, a new shot on nearly every sentence, and a story built on the measured shape of the 10 sample scripts. A Three.js + Remotion code engine renders everything; you author **data files**, not engine code.

Make **original** stories, characters and worlds in this style. Never re-create the target video's or the samples' story, characters or designs.
**Always render in 9:16 Full HD (`1080x1920`). Never ask the user to choose between 3:4 and 9:16.**

## 0. Studio & Environment Setup (automatic, once per workspace)
1. **Locate or create the studio:**
   - If the workspace already has a studio (`lab/lessons.md` and `projects/`), use it. **Never copy `template/` over an existing studio.**
   - Otherwise copy `template/` to `blocky-studio/` in the workspace. All 28 sound effects (18 edit punctuation sounds + 10 CC0 world sounds) are already bundled in `template/sfx/`.
2. **Read `lab/lessons.md`** at the start of every session. Its open lessons override defaults here.
3. **First-time dependency setup (if `node_modules/` or `.venv/` is missing):**
   - On Windows PowerShell, invoke `npm.cmd` and `npx.cmd` if `.ps1` script execution is blocked.
   - Check for real Python 3.10+ (ignore the empty Windows Store `WindowsApps\python.exe` stub). If missing, ask the user whether to install it themselves from `python.org` or have you run `winget install Python.Python.3.12 --accept-package-agreements --accept-source-agreements`.
   - Run `npm.cmd install`, `python -m venv .venv`, and `.venv/Scripts/python -m pip install -r requirements.txt` inside `blocky-studio/` (run network-requiring installs outside the sandbox if needed; see `references/troubleshooting.md`).

## The 4-Step Pipeline
Stop only at the **3 gates marked ✋** and wait for the user's response. Do not ask redundant formatting questions.

| Step | What happens | Gate |
|---|---|---|
| **1. Title & Script** | Offer 10 original titles → write `script.txt` & check it | ✋ pick title, approve script |
| **2. Voice-over** | Align & check user's narration (auto-tighten pauses if needed) | ✋ approve audio |
| **3. Visuals & Sound Preview** | Generate cast + 9:16 Full HD storyboard + check stills + mix SFX/music | ✋ user says `"render"` |
| **4. Render & Auto-QA** | Render `1080x1920` MP4 → run `verify_final.py`, `qa_score.py`, subagent visual QA, update `lessons.md` | — |

---

### Step 1 — Title & Script ✋
1. Read `references/title-script-style.md` and `references/titles-and-scripts.md`. If the user hasn't picked a premise yet, offer **10 numbered original titles** (spread across the measured shapes) with one-line world, narrator trait, and sets. **Wait for their pick.**
2. Copy `projects/example/` to `projects/<name>/`. Plan the 12 story parts and every plant/pay-off, then write `projects/<name>/script.txt` (**default 175–205 words, ~1 minute at 188 wpm, 35–42 shots**; never write 2 minutes unless the user explicitly asks for longer; always keep all 12 parts and the coda).
3. Run `.venv/Scripts/python scripts/script_check.py projects/<name>/script.txt` and fix every `CHECK` line (or note expected length differences if a short demo was requested). Show the script, the checker table, and one line on what makes the story new. **Wait for approval.**

### Step 2 — Voice-over ✋
1. Ask the user to record/provide their voice-over (and optionally a music track). Convert/save as 48 kHz mono `projects/<name>/audio/narration.wav`. **Never substitute a synthetic voice unless the user explicitly asks for a test.**
2. Run:
   ```
   .venv/Scripts/python scripts/align.py projects/<name>/audio/narration.wav projects/<name>/script.txt projects/<name>/words.json
   .venv/Scripts/python scripts/voice_check.py projects/<name>/audio/narration.wav projects/<name>/words.json
   ```
   (On Windows, the first `align.py` run downloads the Whisper `small` model; subsequent runs work offline with `HF_HUB_OFFLINE=1`.)
3. If median pause > `0.45 s`, keep `narration_orig.wav`, run `scripts/tighten_pauses.py` to remove only silence, re-run `align.py` and `voice_check.py`, and send the tightened `.wav` alongside the plain-English report (pace vs 188 wpm target, pauses, missed words, clipping/noise). **Wait for approval.**

### Step 3 — Visuals & Sound Preview ✋
Run the full cast, 9:16 storyboard, and sound mix together before showing the user one unified preview:

1. **Cast (`cast.json`):** List every character/crowd needed, write `projects/<name>/cast.json` (`references/catalogue.md`, avoiding the target hero's red-jacket/white-sleeves/brown-trousers outfit and night colour clashes), and render:
   ```
   npx.cmd tsx scripts/sheet-props.ts projects/<name> sheet.cast
   npx.cmd remotion still src/index.ts CastSheet out/<name>_cast.png --props=projects/<name>/sheet.json --gl=angle
   npx.cmd tsx scripts/sheet-props.ts projects/<name> sheet.faces
   npx.cmd remotion still src/index.ts FaceSheet out/<name>_faces.png --props=projects/<name>/sheet.json --gl=angle
   ```
   Inspect `out/<name>_cast.png` and `out/<name>_faces.png` with `read_file` (`references/qa-and-learning.md` section 1) and fix any clash immediately. Note any missing engine features (`references/extending.md`) before proceeding.

2. **Beats & 9:16 Storyboard (`make_story.py` / `story.json`):** Apply every open rule in `lab/lessons.md`, `references/story-format.md`, and `references/catalogue.md`:
   - **Always `1080x1920` (9:16 Full HD):** Set `"width": 1080, "height": 1920` (also the studio default) and widen camera vertical FOV for 9:16 (`fov: 57` for medium/wide/tracking shots, `fov: 50` for close-ups, `fov: 48` for interiors) so two-character shots never clip on the edges.
   - **Faces alive:** Speaker uses `talk`, everyone blinks automatically, expressions swap on meaningful words (add a second expression on any shot > 0.7 s), `look` directs eyes, crowds carry a `mood`.
   - **Real movement:** Walkers/runners travel via `to`/`path` with `follow` on attached effects and a tracking camera; keep crowds out of the camera/walker lane.
   - **No flat side-on furniture blocking:** Use over-the-shoulder, close-ups, or front two-shots with tables cleared/low.
   - **Close-ups & captions:** Baseline is at 71 % height — keep faces in the upper 45 % and close-up push-in `<= 8 %` (target `y: 4.7`, `dist: 8.2–8.4`).
   - **Environment polish:** Use two-sided house rows (`sides: ["left", "right"]`) on `fireStreet`/`waterStreet`, light aerial fog (`density <= 0.0008`), strong camera-side key light in `NIGHT_EMBER` (`intensity >= 3.2`), and fine `steam` mist wisps (`size <= 1.2`).
   - Build and render the storyboard:
     ```
     npx.cmd tsx scripts/build-video.ts projects/<name>
     npx.cmd tsx scripts/storyboard.ts projects/<name>
     npx.cmd remotion render src/index.ts Final out/<name>_board --props=projects/<name>/storyboard.json --sequence --image-format=jpeg --gl=angle --concurrency=1 --timeout=180000
     .venv/Scripts/python scripts/board_sheet.py projects/<name> out/<name>_board out/<name>_storyboard.jpg
     .venv/Scripts/python scripts/qa_score.py frames out/<name>_board lab/target/profile.json
     ```
     (For >30 shots, render storyboard frames in batches of ~17 and zero-pad filenames to 3 digits before `board_sheet.py`.)
   - Inspect `out/<name>_storyboard.jpg` with `read_file` AND render 15%/85% stills from `final.json` for travel/tracking shots + last frames of close-ups. Fix `make_story.py` and re-check until you would approve every frame yourself.

3. **Sound Mix (`mix_audio.py`):** Place both the user's 18 punctuation sounds (`sfx/usage.md`) and world sounds on shots (if a new CC0 sound is needed, ask before running `sfx_fetch.py`), re-run `build-video.ts`, and mix:
   ```
   .venv/Scripts/python scripts/mix_audio.py projects/<name>/audio/narration.wav projects/<name>/words.json public/audio/<name>.wav --sounds projects/<name>/sounds.json --sfx-dir sfx [--music music.wav]
   ```

4. **Unified Gate 3 Preview:** Show the user:
   - `out/<name>_cast.png` + `out/<name>_faces.png` (1 line per character)
   - `out/<name>_storyboard.jpg` + `projects/<name>/beats.md` + `qa_score.py frames` numbers
   - `public/audio/<name>.wav` + summary of where SFX are placed (ask them to listen)
   - Estimated render time and the exact manual render command, then **ask them to reply `"render"`**.

### Step 4 — Render & Auto-QA (runs automatically on `"render"`)
1. Render the **1080x1920 Full HD** MP4 (relative paths, always `--gl=angle`):
   ```
   npx.cmd remotion render src/index.ts Final out/<name>.mp4 --props=projects/<name>/final.json --gl=angle --crf=16 --concurrency=2 --timeout=180000
   ```
2. Run verification and measured QA (`references/qa-and-learning.md` section 3):
   ```
   .venv/Scripts/python scripts/verify_final.py out/<name>.mp4 projects/<name> out/<name>_check.jpg
   .venv/Scripts/python scripts/qa_score.py score out/<name>.mp4 lab/target/profile.json out/<name>_qa
   ```
3. Run a **fresh-eyes visual review** using `invoke_subagent` (`TypeName: "research"`) with `out/<name>_qa/video_sheet.jpg`, `out/<name>_storyboard.jpg`, `out/<name>_check.jpg`, `out/<name>_cast.png` (and `lab/target/target_sheet.jpg` if present), scoring all 10 rubric items.
4. Log the score:
   ```
   .venv/Scripts/python scripts/qa_score.py log out/<name>_qa/report.json lab --name <name> --visual <visual score>
   ```
5. While `lab/config.json` has `"self_improve": true`: write `lab/reports/<name>.md` and prepend up to 5 concrete lessons to `lab/lessons.md` (if score reaches **85+**, highlight **GOAL REACHED** first). Report the final MP4, score breakdown, weakest categories, and next-video improvements.

## Rules That Hold Everywhere
- Output is **always 9:16 Full HD (`1080x1920`)** — never ask the user about aspect ratio.
- Characters hold still between gestures; the camera supplies life with push-ins on nearly every shot.
- Faces swap on the word that motivates them; gestures start on a word.
- Only two transitions exist: hard cut and whip pan.
- Every quality claim comes from an inspected rendered file or printed script metric.
