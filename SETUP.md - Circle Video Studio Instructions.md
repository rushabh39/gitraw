# SETUP.md: Circle Video Studio Setup Instructions

Paste this into the Code tab of the Claude desktop app, with your project folder selected. Put CLAUDE.md in the project folder first, so Claude reads it.

## Step 1. Read the brain

Read CLAUDE.md in this folder fully. It describes the product, the pipeline, the rules and the build order. Follow it for everything below. If anything is unclear, ask me one short question.

## Step 2. Check the tools

Check if Node.js, Python and ffmpeg are installed. Install whatever is missing and tell me in one line what each one does. Ask me before anything that needs my computer password.

## Step 3. Make the folders

Make these folders here: references, icons, styles, editor and final.

## Step 4. Install the skills

Install these skills and tell me in plain words what each one does:

1. github.com/heygen-com/hyperframes (the Core Skills). This is our motion graphics engine. Use it, not Remotion.
2. github.com/charlie947/motion-graphics-skills
3. frontend-design from github.com/anthropics/skills
4. github.com/greensock/gsap-skills
5. github.com/LottieFiles/motion-design-skill
6. github.com/elevenlabs/skills (sound-effects and music)
7. The reverse-any-video skill from github.com/heygen-com/hyperframes, in the skills/reverse-any-video folder. It may already come with HyperFrames. It takes a video apart and explains how it was made. Also the reference-to-motion skill from github.com/nicolleadduci/reference-to-motion. It measures a reference video frame by frame. It is built for Remotion, so use it only to study references and copy its measurements. We always build in HyperFrames.

Review each third-party skill before running anything from it. Tell me if something looks unsafe.

## Step 5. Install the editor

Clone github.com/designcombo/react-video-editor into the editor folder. Install its dependencies and run it locally. Tell me when I can open it in the browser. Do not change its rendering yet. First I want to see the timeline working with a normal video.

## Step 6. Sound keys

If I want generated sound, open the file for my ElevenLabs key and let me paste it there myself. Never ask me to paste a key into the chat. Mirli is the free option if I skip it.

## Step 7. Report

When done, list in plain words what you installed, what is running, and what is left. Then stop and wait for me.

## Step 8. First test, only after my go

I will put one reference reel and its Gemini PDF in the references folder. Then:

1. Read the PDF fully.
2. Run reverse-any-video or reference-to-motion on the reel and compare it with the PDF. If they disagree, trust the video and tell me.
3. Pick only the best moments our system can recreate with a talking head and no AI API. De-duplicate repeated effects into one sub-template.
4. For each chosen moment, show me a storyboard and a 5-second test. Mark which parts are fixed and which text is swappable. Make it elastic, about 1 to 12 seconds.
5. If you need an image asset, stop and give me a prompt for it: one object, transparent background, square 1024 by 1024, no text, no logos.
6. Save every version with a number. Never overwrite an earlier one.

## Rules that always apply

- Short, clear answers. Detail only when I ask.
- No outside generation APIs. Everything must run in the browser.
- Fonts from Fontshare or Google Fonts, never Arial or Inter.
- Keep text inside 285 to 1635 px from the top on a 9:16 canvas.
- One quiet sound per move: pop, whoosh, tick, click. Only sounds whose licence allows posting.
- Before I post anything, check the latest render for cut-off text, flashes, frozen frames, spelling and loudness at -14 LUFS.
