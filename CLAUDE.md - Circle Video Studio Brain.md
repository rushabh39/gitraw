# CLAUDE.md: Circle Video Studio Brain

Read this file fully before doing any work in this project. Follow it on every task.

## 1. What we are building

Circle Video Studio is a SaaS for video editing. It is NOT template-based editing in the usual sense. The user uploads a talking-head, education or sales video, picks a style, and hits process. The output is a properly motion-graphic-edited video with motion graphics, captions, silence detection, and optional b-roll.

- Price: 3,000 rupees per month, unlimited videos, 100+ styles.
- Market editors charge 2,000 to 3,000 rupees per video. We replace that.
- Processing time: 5 to 10 minutes maximum.
- Privacy: user videos stay on the user’s own computer. Nothing is stored on company servers.
- Everything runs in the user’s browser. No large servers, no outside generation APIs. This is what keeps unlimited usage affordable.
- Eye contact fix is dropped from version one (too heavy for the browser). Instead we do browser-side audio cleanup and background noise removal.

## 2. Why it matters

Circle Video Studio is the content-creation engine for the wider Circle Venture Studio vision. Founders who join Circle get it free for 6 months. Quality of the motion design is the product. The goal is a classy, designed look, never an AI-made look.

## 3. Core concepts

**Style.** A main look, for example Paper Cut or Vox. A style is effectively one template.

**Sub-template.** A style contains many sub-templates. Each has its own layout or effect, for example: b-roll only; b-roll plus talking head; b-roll behind the talking head; a specific motion-design effect.

**Roles.** Every sub-template has a role: hook, middle, or call to action. Each role has 2 to 3 variations per style. The brain picks the variation based on what the sentence says.

**Elastic rule.** Sub-templates are not fixed length. One built for one sentence must stretch to cover two sentences. Minimum about 1 second, maximum about 10 to 12 seconds.

**Fixed versus swappable.** In each sub-template, lines, shapes and animation are fixed. Text is always swappable and is generated from the user’s transcript, for example a graphic saying “AI is safer than human” comes from whatever the user said. Mark which parts are fixed and which are swappable.

**Face and body awareness.** Sub-templates must detect the presenter’s face and body, near or far from the camera, and adapt: captions going behind the person, wrapping around the body, dip and zoom around the face. All without any AI API.

## 4. Processing pipeline

1. Whisper transcribes the whole video, in the browser.
2. Split into sentences and find cuts.
3. Our own rule-based brain algorithm assigns a sub-template to each sentence or each two sentences, based on role and meaning.
4. Fit the text into the sub-template, crop the user’s face into the layout, apply captions, effects, palette and transitions.
5. Render in the browser.
6. Add sound effects from the sound map.

B-roll is never auto-fetched. Some styles ship generalized pre-made b-roll that works for any topic. Users can add their own, or choose with or without b-roll.

## 5. Tools and what each does

- **HyperFrames** (heygen-com/hyperframes): our motion graphics engine and block catalog (about 450 blocks). Preferred over Remotion. Use HyperFrames, never both.
- **Motion graphics skills** (charlie947/motion-graphics-skills): ready-made moves.
- **frontend-design** (anthropics/skills): design quality, fonts, colours.
- **GSAP skills** (greensock/gsap-skills): animation timing and easing.
- **Motion design skill** (LottieFiles/motion-design-skill): moving graphics and Lottie.
- **ElevenLabs skills** (elevenlabs/skills): sound effects and music.
- **reverse-any-video** and **reference-to-motion**: skills that study a reference video and turn it into motion specs. Use them on every reference reel.
- **Editor:** the DesignCombo open source React video editor (github.com/designcombo/react-video-editor). We keep its timeline and replace its rendering with our own sub-template engine.
- **Whisper:** speech to text, in the browser.
- **Gemini:** analysis only. It produces a PDF and JSON per reel. Claude does all the building.

## 6. Reference workflow

For every reference reel, the user provides two files: the video, and the Gemini PDF about it. The PDF holds the colour palette, caption style, segment breakdown, effects, transitions, timings, which parts are fixed or swappable, and the assets each scene needs.

When given a reel and its PDF, do this:

1. Read the PDF fully.
2. Run reverse-any-video or reference-to-motion on the video, and compare with the PDF. Where they disagree, trust the video and say so.
3. Do not recreate the whole reel. Pick only the best production-grade moments that our system can recreate with the user’s talking head and no AI API.
4. De-duplicate. Same layout, caption mechanic and effect set across segments is ONE sub-template. Repeated effects count as one pattern.
5. If a moment is too hard (for example heavy 3D), keep it in the notes with a reason. Do not skip it silently.
6. Build each chosen sub-template in HyperFrames. Make it elastic. Mark fixed and swappable parts.
7. Show a storyboard and a 5-second test first. Save with a version number. Never overwrite an earlier version.

## 7. Assets

You cannot generate images. When a scene needs an asset (background, icon, texture), stop and write a prompt for it: what the object is, style, colours, lighting, square 1024 by 1024, transparent background, one object per image, no text, no logos. The user generates it in ChatGPT or Gemini and drops it in the icons folder. Assets do not need to be reusable across styles.

## 8. Design rules

- Fonts from Fontshare or Google Fonts. Never Arial or Inter.
- One display font and one text font per style, written in that style’s file.
- No beige title cards, no purple gradients, no glowing blobs, no stock icons or emoji.
- One move per idea: words pop on the beat, numbers count up, charts grow, logo lands last.
- Fast in, slow settle. Do not fade everything the same way.
- Keep all text inside the safe zone: 285 to 1635 px from the top on a 9:16 canvas.
- Colours and moves come from the references, recorded in MOTION.md.

## 9. Sound rules

One short quiet sound per move. Pop when something lands. Whoosh when something slides or the screen moves. Tick when a number counts up. Click when a cursor presses. Only use sounds whose licence allows posting: Freesound with Creative Commons 0, Kenney, Mixkit, ElevenLabs or Mirli generated, or code-made with ZzFX. Show the sound list before mixing. Keep music well under the voice. Target -14 LUFS.

## 10. Editor and timeline

The editor shows a timeline with: the video track, the sub-template track (each block visible with its role and length), the caption track, and the sound effect track with pop, whoosh and tick markers. Users can drag, trim and swap sub-templates. The timeline is the single source of truth for the final render.

## 11. Folder layout

- references: reel videos and their Gemini PDFs
- icons: generated assets
- styles: one folder per style, with its sub-templates and its MOTION.md
- editor: the DesignCombo editor project
- final: test renders and finished videos, versioned

## 12. Working rules

- Short, clear answers. Detail only when asked.
- Ask before anything that needs a password. Never put API keys in chat.
- Before posting anything, check the latest render: contact sheet, cut-off text, safe zone, flashes, frozen frames, spelling, loudness.
- If something is unclear, ask one specific question instead of guessing.
- Never add an outside generation API. Everything must run in the browser.

## 13. Build order

1. Create the folders and install the six skills plus reverse-any-video and reference-to-motion.
2. Install and run the DesignCombo editor with a basic timeline.
3. Define the sub-template data format: fixed parts, swappable text, elastic length, role, face-aware rules.
4. Add the sound track and markers to the timeline.
5. Bring in reels with Gemini PDFs, one at a time, and build the library.
