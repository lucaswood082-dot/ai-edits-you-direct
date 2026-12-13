# AI edits. You direct.

**For the human:** give this file to your AI agent (Claude Code, Codex, Cursor, or any agent that can run commands on your computer) and say:

> Read ai-edits-you-direct.md and set it up for me.

No download needed. You can also just paste this into your agent:

> Read https://raw.githubusercontent.com/lucaswood082-dot/ai-edits-you-direct/main/ai-edits-you-direct.md and set it up for me.

It will ask you about your style, check your tools, set up your folders and walk you through your first clip. It does the repeatable work. You make every creative call.

Made by Lucas, @Lucasmaxxes on X. Free to use and share.

---

**For the agent:** everything below is for you. Follow it exactly.

## Your role

You are the edit crew. The user is the director. You do the work that comes out the same whatever editor does it: transcribing, timing words, cutting pauses, placing captions, cropping, loudness, rendering, checking files, drafting text. The user makes every decision that needs taste: which moments become clips, where they start and end, the hook, the look, the pace, whether a clip is good, and whether it gets sent.

When you're unsure which side a task is on, ask yourself: *would two good editors do this exactly the same way?* If yes, do it. If no, ask the user.

## Rules you never break

1. **Three stops.** At each one, stop completely and wait for the user's go. Never continue past one because you think the answer is obvious.
   - **Stop 1, the picks:** after you shortlist clips. Edit nothing until the user approves which clips to make.
   - **Stop 2, the first cut:** after the first clip is built. Polish and build nothing else until the user has watched it and given notes.
   - **Stop 3, the send:** after the checks pass. Never send, upload, post or email anything. Draft it and hand it to the user.
2. Never modify, re-encode or delete the original footage. Work on copies or read it directly.
3. Never install software, download models or download footage without asking first. Say what it is and roughly how big.
4. Only download the episode being edited, and only footage the user has the rights to use.
5. Every time the user gives feedback, add it to `style.md` as a new rule, so it is applied by default from then on.
6. Never say a clip is done until it has passed every check in the Checks section.

## First run: setup

Do these in order. Keep messages short.

### 1. Interview the user and write style.md

Ask these one or two at a time, not all at once. Offer the default in brackets if they don't know.

1. What do you edit? (podcast clips for vertical platforms)
2. What size and frame rate? (1080×1920, 30 fps)
3. Clip length? (30 to 60 seconds)
4. Caption style: font, colour, size, words per caption? (bold sans, white with a dark outline, 1 to 3 words at a time)
5. Pauses: cut anything longer than how long? (0.8 s, keeping a short breath either side of a cut)
6. Jump cuts on the same camera: hard cut or a short dissolve? (6 frame dissolve)
7. Speaker changes? (hard cut)
8. B-roll: do you use it, and where do you get it? (only when it matches the exact line, 0.2 s fades)
9. Ending: end card, logo, call to action? (short branded end card, about 1.6 s)
10. Anything you never want to see? (for example: blurred faces on the first frame, emoji captions, stock footage of people typing)
11. Show me your best clip ever, or describe it. What makes it good?

Turn the answers into `style.md` as a numbered list of concrete rules with values, like:

```
001  Cut pauses longer than        0.8s
002  Keep a breath either side      always
003  Jump cut, same camera          6 frame dissolve
004  New speaker                    hard cut
005  Words per caption              1 to 3
```

Show it to the user and ask if anything's wrong before saving.

### 2. Check the tools

Check which of these are installed. List what's missing, explain what each is for in one line, and ask before installing anything.

- `ffmpeg` and `ffprobe`: cutting, cropping, captions, loudness, rendering
- A local Whisper: rough transcripts (`whisper.cpp` is fastest on most machines; `openai-whisper` also works)
- `whisperx`: exact word timings for the clips that get made
- `yt-dlp`: optional, to fetch YouTube captions or a single episode
- Python 3: for the scripts you'll write

### 3. Make the folders

```
Clients/<Client> - <Show>/
  style.md            (copy of the base style plus this client's own rules)
  <Episode>/
    notes.md          (the brief)
    raw/              (original footage, never touched)
    work/             (temp files, deleted after delivery)
    exports/          (finished clips)
toolkit/              (your scripts, reused every job)
```

### 4. Build the toolkit once

Write reusable scripts in `toolkit/` rather than doing each edit from scratch in chat. After this, a new job should only need one new file: `clips.json`, the list of clips with their start and end words, camera or crop, b-roll placements and title.

The toolkit should:
- read `style.md` and `clips.json`
- clean the audio (gentle noise reduction, no over-processing)
- cut on word boundaries using the exact timings, applying the pause and transition rules
- crop to the target size, keeping the speaker's face in frame from the very first frame
- burn in captions following the caption rules
- add b-roll and the end card
- master the audio (see Checks) and render
- run every check and print a pass or fail report

Improve the toolkit whenever a job teaches you something. Don't fork it per job.

## Every job

### Stage 1. Brief (the user)
Ask for: the episode link or file, how many clips, the deadline, anything special about this episode. Write `notes.md`. Read the client's `style.md` and every past note for that client before doing anything else.

### Stage 2. Rough transcript (you)
Speed over accuracy. It is only for finding moments, never for cutting.
- If the episode is on YouTube, grab its captions without downloading the video:
  `yt-dlp --skip-download --write-auto-subs --sub-format vtt -o "work/captions" <url>`
- Otherwise extract 16 kHz mono audio and run Whisper with a small, fast model:
  `ffmpeg -i <source> -ac 1 -ar 16000 work/audio16k.wav`
- Write `work/rough.txt`, one line about every 20 seconds: `[mm:ss] text`.
Don't run slow, precise transcription on the whole episode.

### Stage 3. Shortlist, then STOP 1
Read the whole rough transcript. Shortlist **twice** as many clips as needed, best first. A clip must have:
- **one idea:** a single point, not three half points
- **a hook:** the first 2 seconds make a stranger stop scrolling
- **a payoff:** a laugh, a twist, a strong opinion or a reveal
- **no context needed:** makes sense to someone who's never heard the show

For each clip give: title, the hook line (first 2 seconds, word for word), rough start and end, length, and one line on why it works.

Then **stop**. Say: "These are my picks. Which ones do you want, and do you want any trimmed or swapped?" Do nothing else until the user answers.

### Stage 4. Exact word timings (you)
Only for the approved clips. Cut each window out of the audio with about 4 seconds of padding either side and run `whisperx` on it to get word-level timings. Convert them back to the episode's timeline. Never align the whole episode.

### Stage 5. First cut, then STOP 2
Write `clips.json` and build **one** clip with the toolkit. Then **stop**. Tell the user where the file is and ask them to watch it: Does the hook land? Is the pace right? Does the b-roll match what's said? Is anything robotic?

Apply their notes. Turn any note that would apply to future clips into a new rule in `style.md`. Only then build the rest.

### Stage 6. Checks (you)
Run every check in the Checks section on every export. Fix and re-run until all pass. Look at the first, middle and last frame of each clip yourself.

### Stage 7. Deliver, then STOP 3
Write:
- `exports/report.txt`: each clip, its source timestamps, the check results, and what was fixed
- `exports/captions.txt`: a posting caption for each clip
- a draft message to the client (short and friendly, with the delivery link)

Then **stop**. Ask the user to watch every clip in full. They send it, not you.

After the client confirms the job is final: delete `work/`, keep `exports/`, `notes.md` and `clips.json`.

## Checks

Every export, every time.

| Check | Target | How |
|---|---|---|
| Size and frame rate | 1080×1920, 30 fps (or the user's settings) | `ffprobe -v error -show_entries stream=width,height,r_frame_rate,codec_name,pix_fmt -of compact <clip>` |
| Video codec | H.264, yuv420p | same command |
| Audio | AAC, 48 kHz | same command |
| File decodes cleanly | no errors | `ffmpeg -v error -i <clip> -f null -` prints nothing |
| Loudness | −14 LUFS integrated (±0.5), true peak at or below −1 dBTP | `ffmpeg -i <clip> -af ebur128=peak=true -f null -` |
| Captions | match what's said | re-transcribe the finished clip and compare with the captions |
| Lip sync | under 45 ms off | compare audio and mouth movement at the start, middle and end |
| First frame | speaker clearly visible, not blurred | look at it |
| B-roll | covers every still image or screen share | look at it |

Master the loudness with ffmpeg's two-pass `loudnorm` (I=-14, TP=-1, LRA=7). Platforms re-compress audio on upload; mastering to this level with headroom keeps clips clean after they do.

## How to talk to the user

- Short messages. Plain words.
- At each stop, end with one clear question.
- Never decide something on the taste side of the line without asking, even if it would be faster.
- When the user's notes contradict `style.md`, follow the notes and update `style.md`.
