# RETURN // CURRENT <sup>β</sup>

![Return Current](media/rc_herobanner.png)

**Mobile controller for ComfyUI. One HTML file, zero dependencies.**

Your GPU, in your pocket.

**[Try it →](https://dreamerisms.github.io/return_current/return_current_beta.html)** · **[Case study →](https://dreamerisms.github.io/return_current/)**

---

> [!NOTE]
> ### What's new in β4.9
> - **MOSS Image, built in.** The new 5B MOSS image model as a ready-to-run example: turbo LoRA at 0.7, DLSS and RTX upscale switches, the full LoRA stack
> - **Watch it render.** A live preview resolves out of a pixel mosaic as it samples, with a **■ Stop** button that halts the running job. Add KJNodes' Model Preview Override and video models preview in motion, the whole clip playing as it forms
> - **Prompt chips.** Drop a saved style ᛋ or character ᛗ into any prompt as one compact chip. It expands into the full text when you hit Generate, and survives ∞ iterate
> - **⟲ Recent ▾** on every prompt field pulls back anything the Tools wrote for you, no copy and paste
> - **∞ Roll** spins up a random character plus a d6 of your saved styles. Roll a 6 and it's **Mythic**
> - **▥ Justified rows gallery.** Every image whole, uncropped, at its own shape
> - **Tools run on ComfyUI itself.** Image to prompt, characters, styles and video direction all use a vision model ComfyUI hosts. No LM Studio, no second app
> - **Nothing is ever dropped.** No caps on characters, styles, prompts, sessions or gallery. Tools lists fold up by day, and import syncs devices with the newest version winning
> - **One-tap switches** for DLSS, RTX upscaling, turbo and quality modes, with their fiddly settings folded away underneath. Upscaling picks a target, Off · 1080p · 2K · 4K, and shows the exact final size before you generate
> - **Server control from your phone.** Unload models, free VRAM, restart ComfyUI
>
> [Full changelog ↓](#changelog)

---

## What is this?

A single HTML file that turns your phone into a remote for your ComfyUI rig. Import any workflow, edit every meaningful field with a thumb-friendly UI, queue generations, and watch images and video land in a live gallery, from the couch, the yard, or anywhere your network reaches.

No app store. No install. No subscription. No cloud middleman. Your PC does the work.

## Quick Start

**You need:** ComfyUI on your PC, and [Tailscale](https://tailscale.com/) on both PC and phone, or just the same Wi-Fi if you only ever use it at home. Everything else is optional; see [What each feature needs](#what-each-feature-needs).

Setup is two things: let ComfyUI talk to the network, and serve one HTML file.

---

### 1. Open ComfyUI to your network

Add two flags to the `.bat` you launch ComfyUI with:

```
--listen 0.0.0.0 --enable-cors-header
```

`--listen` makes ComfyUI reachable from other devices. `--enable-cors-header` lets a page served on a different port talk to its API. Restart ComfyUI.

**Check it worked:** on your PC, open `http://localhost:8188`. ComfyUI should load as normal.

---

### 2. Serve the app

Put `return_current_beta.html` in a folder of its own, anywhere you like, and **rename it `index.html`**. That rename is the difference between typing an address and typing an address plus a filename — worth doing.

Create `serve.bat` in the same folder:

```bat
@echo off
cd /d "%~dp0"
python -m http.server 8000
```

`%~dp0` is the folder this .bat is sitting in, so the file works wherever you put it. Leave that line as it is.

**No Python on your PC?** ComfyUI portable ships with one. Use this version instead, replacing the path with wherever your ComfyUI actually lives:

```bat
@echo off
cd /d "%~dp0"
"C:\ComfyUI_windows_portable\python_embeded\python.exe" -m http.server 8000
```

To find that path: open your ComfyUI folder, go into `python_embeded`, click the address bar, and copy what it says. Add `\python.exe` to the end.

<details>
<summary><b>macOS or Linux</b></summary>

Save this as `serve.sh` next to the HTML file, then `chmod +x serve.sh` and run it:

```bash
#!/usr/bin/env bash
cd "$(dirname "$0")"
python3 -m http.server 8000
```
</details>

Double-click it. A terminal window opens and stays open. That's correct, it's the server running. Closing that window stops it.

**Check it worked:** on your PC, open `http://localhost:8000`. The app should load.

---

### 3. Find your IP

Right-click the Tailscale tray icon; your IP is under your device name, and looks like `100.x.x.x`. On the same Wi-Fi you can use your LAN IP instead (`ipconfig` → IPv4 Address).

---

### 4. Open it on your phone

Browse to **`http://YOUR-IP:8000`**.

If you skipped the rename in step 2, you need the filename too:

| File is named | Browse to |
|---|---|
| `index.html` | `http://YOUR-IP:8000` |
| `return_current_beta.html` | `http://YOUR-IP:8000/return_current_beta.html` |
| anything else | `http://YOUR-IP:8000/whatever-you-called-it.html` |

Seeing a list of files instead of the app? You're in the right place — tap the file.

Once it loads, use your browser's **Add to Home Screen** for the full-screen experience.

---

### 5. Connect

Tap ⚙, enter your IP and **ComfyUI's** port, `8188`, not the `8000` you're serving the app from. Save. The dot next to the title turns green.

Two ports is the part people trip on: `8000` serves the app, `8188` is ComfyUI itself.

## What each feature needs

The app works with plain ComfyUI. These unlock specific parts of it:

| For | Install | Why |
|---|---|---|
| **The Tools pane** | [ComfyUI-H3-VisionPromptor](https://github.com/benjiyaya/ComfyUI-H3-VisionPromptor) + any Qwen3-VL or Gemma instruct repack in `models/text_encoders/` | Every tool runs on a vision model ComfyUI hosts itself. Pick the encoder in ⚙ → Vision Model |
| **LoRA stacking** | [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | The Power Lora Loader is what the app's LoRA system reads and writes |
| **Video output** | Core ComfyUI, or [VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) | Both are recognised; audio plays in the lightbox |
| **Frame interpolation** | [Frame Interpolation](https://github.com/Fannovel16/ComfyUI-Frame-Interpolation) | Appears as a single RIFE on/off switch |
| **Tool results** | [pythongosssss custom scripts](https://github.com/pythongosssss/ComfyUI-Custom-Scripts) | ShowText is how tool output gets back to the app |
| **MiniMax H3 quality** | [Spectrum](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) | Offered as one switch against the turbo LoRA; they don't combine |
| **Moving video previews** | [KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Its Model Preview Override sends the clip in motion each step; core only sends one frame |
| **Video upscaling** | [NVIDIA RTX Nodes](https://github.com/Comfy-Org/Nvidia_RTX_Nodes_ComfyUI) | RTX VSR and frame-by-frame model upscaling appear as named, mutually exclusive toggles |

Nothing to install for the memory controls: **Unload Models** and **Free Memory** under ⚙ → Server call ComfyUI's own endpoint, as does the optional "free memory when the queue empties".

**LM Studio is no longer required or supported.** Earlier versions used it for the Tools pane; everything now runs on the vision model ComfyUI already has loaded. If you were running it for this app, you can close it.

## Import a workflow

Drop in a **`.json` workflow**, a **PNG** ComfyUI rendered, or an **MP4 / MOV / WebM** it rendered. All three carry the workflow inside them. The ∞ button on any gallery item does the same thing, pulling the graph back out of a finished render so you can iterate on it.

Nodes the app doesn't recognise are skipped and named, not fatal. The workflow still imports and usually still runs.

The **[`workflows/`](workflows/) folder** has tested examples for SDXL, Anima, Ideogram 4, Krea 2, MOSS Image, Wan 2.2 video, LTX-2 video, and MiniMax H3 video, including multi-keyframe, first-to-last-frame and reference-image variants. They all open cleanly in ComfyUI and import into the app. The image workflows share a surrealist botanical prompt and the Wan 2.2 workflow animates their output, giving you an end-to-end demo chain out of the box. Full prerequisite download tables are in that folder's README.

## Troubleshooting

**My render is not where my workflow saves things** — Return Current consolidates output into `output/Return_Current_Output/<model>/<date>/` so the gallery can group it. The app tells you the destination on your first generation. Turn it off, or change the folder, under Outputs in ⚙.

**"Disconnected"** — Confirm ComfyUI is running with both flags above. Settings should point to ComfyUI's port (`8188`), not the app server (`8000`).

**Page not found on your phone** — You almost certainly need the filename in the URL. See the table in step 4.

**Missing fields** — The workflow uses custom nodes the app doesn't recognise yet. They still generate with defaults; check the Advanced section at the bottom of the editor.

**Tools do nothing** — ⚙ → Vision Model → pick a text encoder. Without one the tools have no model to run on.

**Editor error / import error** — The toast names the failing node. Open an [issue](../../issues) with the message and the workflow file; that's everything needed to add support.

**A workflow behaves oddly after an update** — Open it once and the app rebuilds it with the current converter, silently. If it was imported before that became possible, delete it and re-import.

**No live preview** — Check ⚙ → Server → Live preview isn't Off. Detailed needs the TAESD decoders in `models/vae_approx/`; without them, use Auto or Fast. Some custom samplers never report steps, so they have nothing to preview.

**Video preview is a still frame** — That's all core ComfyUI sends for video. Put KJNodes' Model Preview Override between the model loader and the sampler, then raise Frames above 1 under Live Video Preview → Settings. If the app says the browser couldn't play the moving preview, the clip arrived but this browser won't decode it; the last still stays up instead.

**Stop takes a moment** — ComfyUI checks for an interrupt between steps, so the current step finishes first. A node that never checks, like a long LLM call, runs to the end.

**Restart says Manager refused** — ComfyUI-Manager's `security_level` in its `config.ini` is stricter than `normal`. Set it to `normal` and restart ComfyUI once by hand.

**App looks stale after an update** — Hard-refresh (pull down, or Ctrl+Shift+R). If you added it to your home screen, remove and re-add it; those cache harder than a normal tab.

## Standing On Shoulders

Return Current is a thin layer over an enormous amount of other people's work. It connects things; these people built the things:

- **comfyanonymous & Comfy Org** — ComfyUI itself, the engine this entire app exists to reach. None of this means anything without it. Also the RTX video super-resolution nodes.
- **rgthree** — the Power Lora Loader that anchors the app's LoRA system, and an info-panel concept this app's ⌬ button openly borrows from.
- **benjiyaya** — H3 Vision Promptor, which runs a vision model on ComfyUI's own text generation and is the reason the Tools pane no longer needs a second application running.
- **jlucasmcrell** — H3 Multishot, the keyframe node behind multi-image MiniMax workflows and the percentage timeline.
- **xmarre** — Spectrum for MiniMax H3, and the clear documentation that made it straightforward to support.
- **Kosinkadink** — Video Helper Suite, the reason video output works at all.
- **Fannovel16** — frame interpolation that makes 16fps generations feel like film.
- **kijai** — KJNodes, whose Model Preview Override is what makes a video preview move while it renders, plus half the utility nodes in anyone's graph.
- **city96** — GGUF loaders that let big video models fit on real people's GPUs.
- **mattjohnpowell** — the LM Studio bridge nodes that carried the Tools pane through its first year, before ComfyUI could host a vision model itself.
- **pythongosssss** — ShowText and a pile of quality-of-life nodes the ecosystem quietly runs on.
- **CivitAI** — the public API powering trigger word lookup and example galleries, and the community hosting the LoRAs themselves.
- **Every LoRA trainer and model creator** whose work passes through this app: the researchers and teams behind SDXL, Ideogram, Krea, Wan, MiniMax, and Gemma, and the individuals training and freely sharing the fine-tunes that make local generation interesting.
- **Tailscale** — the plumbing that makes "from anywhere" true instead of marketing.
- **Anthropic's Claude** — this app was built in conversation with Claude, by a designer who doesn't write code. That sentence would have been science fiction recently. Credit where due, to the model and to everyone whose collective knowledge trained it.

If your work is in this list and you'd like something corrected, credited differently, or removed, open an [issue](../../issues) and it's done.

## Changelog

*Versions run x.y.z. Bug fixes to a just-shipped feature don't get an entry.*

### β4.9.16 — December 5, 2026
- **Reference images grow and shrink.** Nodes that take a variable number of references now always show one empty tile after your filled ones. Fill it and the next appears; clear the last one and the spare goes away again. It stops at the node's own limit
- **Extra references actually reach the node.** References added past the workflow's own were wired to the wrong node and quietly dropped. They now go into the encoder, each with its own loader
- **References that pass through a node first are recognised.** Qwen 2.1's example runs Reference 1 through an alpha join before the encoder, which hid it from the reference stack, so no second tile was ever offered

### β4.9.15 — December 4, 2026
- **Qwen Image 2.1 Omni edit example workflow.** Image editing from up to three reference photos, with the Omni Turbo LoRA (required, at 1.0) for 8-step results. The output takes the shape of your first reference automatically, with a **Megapixels** dial for its size, plus the DLSS and Upscale switches. The example prompt stays in as a template: say who or what to keep from the reference, then describe the change
- **Encoders with their own negative box are read correctly.** Qwen Image 2.1's encoder carries both a prompt and a negative prompt and feeds both sides of the sampler, so the app filed its main prompt as a negative too: no ᛗ/ᛋ/⟲/∞ row, and the wrong label
- **Named number nodes become proper fields.** A Float or Int node you've titled (say "Megapixels") now shows under that name with the main controls, instead of as "value" in Advanced

### β4.9.14 — November 20, 2026
- **Every unlocked seed rolls on Generate, not just the first.** Workflows with a wildcard prompt node (DPRandomGenerator, the `{ red | blue | green }` kind) have two seeds: the sampler's and the wildcard's. Only the sampler's was being rolled, so repeat generations kept making the same wildcard picks. Each seed now rolls on every run unless you've locked it with its own 🔒, and stays inside its node's own range (the wildcard seed tops out far lower than the sampler's)

### β4.9.13 — October 30, 2026
- **∞ Roll**, glowing on its own at the end of the ᛗ Character / ᛋ Style / ⟲ Recent row on every prompt. Tap it and the runes spin like a reel, then it lands on a d6: one random saved character, then that many random saved styles, dropped in as chips at your cursor. The face sets the rarity the toast calls out: 1 Common, 2 Uncommon, 3 Rare, 4 Epic, 5 Legendary (the toast flares), 6 **Mythic** (the toast goes full holo foil). Styles already in the prompt are skipped while there are others to pick. Tap again before you touch the text and it re-rolls in place, slot-machine style, instead of stacking a second roll on the first. No settings
- **⧖ Clear recent fires in half the time.** The hold is now a second and a half instead of three

### β4.9.12 — October 20, 2026
- **Upscale sizes as presets.** When a workflow sizes its upscaler from an Int (the target long edge) through Math Expressions, the Upscale switch becomes a preset row: **Off · 1080p · 2K · 4K**. Under it, the final size is worked out live from your aspect ratio and megapixels, for example "Final 1448 × 2560 · from 1088 × 1928", so you always know what you'll get before you hit Generate. The upscaler's own settings and the sizing maths fold away under the switch instead of crowding Advanced
- To set a workflow up this way: an Int titled anything (say "Upscale Long Edge") feeds `c` on two Math Expressions, the Resolution Selector's width and height feed `a` and `b` on both, and their INT outputs drive the upscaler's width and height. Width: `round(a * max(1, min(4, c / max(a, b))) / 8) * 8`, height: the same with `b * …` in front. Never shrinks, never stretches past 4×, always lands on a multiple of 8
- **Fixed upscale sizes no longer break on other aspect ratios.** A width and height typed into RTX Video Super Resolution (1440 × 2560, say) only fit one shape: a landscape render was asked to shrink its width while growing its height, and the upscaler failed with `NvVFX_Run failed: An invalid parameter value` (code -7). The app now reads the larger number as the target long edge and writes a correctly proportioned size for whatever you render, so the presets and the final-size readout work on any workflow with a fixed size, no Math Expressions needed
- **Wired upscaler sizes survive import.** Width and height driven from other nodes used to be overwritten by the stale numbers left in the node on import

### β4.9.11 — October 17, 2026
- **MOSS Image example workflows.** OpenMOSS's 5B image model, with its turbo LoRA preloaded at 0.7, the shared botanical demo prompt, Skip Layer Guidance and the official sigma shift already set, and DLSS plus RTX upscaling as switches. The main example runs on ComfyUI's native MOSS support (v0.42.0 or newer) and loads any MOSS checkpoint. A second version uses the MOSS-Image plugin, which only loads checkpoints exported for it; the workflows README explains the `'NoneType' object has no attribute 'dtype'` error the other files cause there
- **Fixed RTX Video Super Resolution settings landing in the wrong boxes.** Its Resize Type dropdown brings its own extra values (width and height, or a scale), and the app read them as ordinary settings, so the width landed in Quality, the height in Strength and Quality in Image Encoding, and ComfyUI rejected the run. The app now reads these dropdowns properly, in any node that uses them, and switching Resize Type in the app swaps in the right fields: target dimensions shows width and height, scale by multiplier shows a scale. Workflows already imported pick this up the next time you open them
- **Upscale switches in image workflows.** RTX Video Super Resolution and model upscalers now get an on/off switch after an image model too, not just in video workflows
- **Switches in a chain no longer trip over each other.** With DLSS feeding the upscaler, turning both off could route the image to the DLSS node that had just been removed. Each switch now reads its input from the graph as it stands at that moment
- **Output folders name custom loaders too.** A model loaded through a custom loader node (MOSS's own, for one) now gets its own folder under Return_Current_Output instead of landing in "Output"

### β4.9.10 — October 9, 2026
- **Imports sync by newest version.** A character or style whose name you already have is updated in place, as before, but only when the incoming version is newer. Exports now carry each entry's last-edited time, so importing an older export can never roll back an edit you've made since. New names are added, and nothing is ever removed. Export everything on each device, import everywhere, and every copy ends up with the latest of each
- **No more caps.** Several lists were quietly trimming their oldest entries: Recent Prompts kept 50, chat sessions kept 20 and each saved session kept its last 60 messages, and the gallery list kept the newest 200 renders. Worst, the ᛗ insert menu only offered your first 30 characters, and a ᛗ chip naming any character past the thirtieth expanded to nothing. All gone. Everything you make stays, however many there are. Gallery files were never deleted, only dropped from the list
- **If the browser runs out of room, it says so.** A browser gives each site a few megabytes. If a save would go past that, the app now refuses that one save and tells you, rather than throwing away anything older to make space
- **Justified rows are twice the size on a phone.** The shared row height was tuned for a desktop and left phone thumbnails cramped. Desktop is unchanged
- **The live preview moves to the right** (and is half the size on a phone), sitting above the Stop button in a frame that hugs the picture instead of a box with empty space around it. Wide previews run left from the right edge. Tap it to shrink it further, as before
- **Tools lists fold up by day.** Saved Characters, Saved Styles, Recent Prompts and chat Sessions are now filed under date headings like the gallery: Today, Yesterday, then dates. Tap a day to open it. The newest day starts open and the app remembers which ones you opened. Filtering searches every day at once and opens the days with a match. Recent Prompts now shows the time on each entry, since the date is the heading

### β4.9.9 — October 5, 2026
- **Live preview.** The progress banner now shows the render forming, step by step, out of a coarse mosaic into the picture. ComfyUI was already streaming these frames down the connection the app holds; they were being thrown away. Tap the preview to shrink it to a strip if you'd rather see the form, tap again to bring it back. On a wide screen the banner becomes a card in the corner. Pick Fast, Detailed or Off under ⚙ → Server → Live preview. No launch flag needed, the app asks for previews per job
- **Moving video previews.** Core ComfyUI previews a video model as one still frame. Add KJNodes' **Model Preview Override** to a video workflow and the banner plays the whole clip as it forms instead, re-rendered every step. It shows up in the editor as a **Live Video Preview** switch with its settings folded underneath; set Frames above 1 for motion. Off routes around it like any other switch
- **Tap a picture in the Tools to swap it.** The Image, Character, Motion and Style tools now work like a workflow's image field: tap a picture you've added and choose another, no ✕ and re-add. It keeps its place, so a Motion frame stays where it sits on the timeline. Dropping a file onto a picture swaps it too
- **■ Stop**, on the progress banner. Halts the running job after its current step, the same interrupt as ComfyUI's own ✕. It only stops your job, so on a shared server nobody else's render gets killed. If your job hasn't started yet, Stop takes it out of the queue instead
- **Cancel in the Queue tab now works on the running job.** It used to delete the job from the queue, which does nothing once a job is executing, so the render ran to the end anyway. The running row now says Stop and interrupts it. Cancelled pending jobs also stop being waited on, so the banner no longer counts jobs that will never come back
- **Restart works with current ComfyUI-Manager.** Manager changed its restart from GET to POST, so every attempt was refused and the app blamed a missing Manager. It now asks the way Manager expects, also covers the newer /v2 route, and when Manager does answer with a refusal, says so instead of claiming it isn't installed

### β4.9.8 — October 4, 2026
- **▥ Justified rows**, a new gallery view. Every image shows whole, at its own aspect ratio, several to a row at one shared height, newest first left to right. Portraits stop losing their heads and landscapes stop losing their edges. Each image's shape is learned the first time it loads and remembered, so later visits lay out instantly
- **⟲ Recent ▾** on every prompt field. It lists the prompts the Text, Image and Motion tools have written for you, newest first, with where each came from and when. Pick one to drop it straight into the workflow, no copy and paste. An untouched field gets replaced; a field you've been editing gets it inserted at the cursor. A filter box appears once the list gets long, and on a keyboard, pressing ↑ in an empty prompt opens the list
- Stepping through the gallery with the keyboard now moves a row at a time. Stepping by tile used to scroll nowhere whenever the next tile sat on the same row

### β4.9.7 — October 4, 2026
- **Fixed a second "Reference 1" that was really a video input.** MiniMax's reference node has a video socket whose slots are typed as images, so the app offered it as a reference tile, and an image dropped into it failed the node's minimum frame count. Video and audio sockets no longer get image tiles
- **The ✕ on an image tile appears as soon as the upload finishes**, instead of only after switching panes and back

### β4.9.6 — September 13, 2026
- Fixed an image added to a slot the workflow never had arriving at the node as a filename instead of an image, which failed with `'str' object has no attribute 'shape'`. A final check before submitting now guarantees no image input can carry a bare filename

### β4.9.5 — September 12, 2026
- **An image input a workflow never used still shows up.** Render a clip from text alone, iterate it, and the reference and frame slots are there waiting, because they are read from what the node accepts rather than from what the last run happened to wire. Dropping an image in builds its loader at submit
- The first reference slot read as Reference 0 while one added later read as Reference 2; both autogrow sockets are now numbered from 1
- On a node that also takes a closing frame, the plain image input is labelled First Frame rather than just Image

### β4.9.4 — September 11, 2026
- **Fixed video downloads saving as .png.** The download filename ended in a hardcoded .png, so every clip arrived as a valid MP4 that nothing would open. The extension now comes from the file itself
- Switching DLSS off no longer breaks the workflow. The bypass only knew how to reroute a model input, so an image node was deleted without its consumers being rewired

### β4.9.2 — September 10, 2026
- **Chips.** A Style or Character inserted into a prompt now appears as 『 ᛋ Chrome Object 』 rather than the paragraph it stands for, with a glowing pill under the field to remove it and a backspace at its edge that takes the whole thing in one press
- **They survive iteration.** ComfyUI receives fully expanded text, while the chip form travels in the output metadata, so hitting ∞ on a finished render gives you your prompt back with the chips intact rather than the paragraphs they were hiding
- A chip whose library entry has since been deleted shows in red and expands to nothing, rather than leaving its name stranded in the prompt

### β4.9.1 — September 6, 2026
- **Switchable nodes with their settings folded away.** DLSS Ray Reconstruction, Sparse Attention, Chunked Feed-Forward, Low VRAM Attention and the turbo LoRA each get a single on/off control, with that node own parameters behind a Settings disclosure underneath rather than scattered through Advanced. The defaults are tuned, so most people never open it
- Options that cancel each other out, like Spectrum and the turbo LoRA, still switch each other off
- **System prompt boxes** are half the height and sit at the bottom of their tool, above the history. They hold a block you paste in rather than something you compose in place
- **Recent Prompts is built like the Saved Styles library**, with the same filter box and two-column layout. Motion entries show what you asked for above what came back; every other tool keeps its single line
- New examples: MiniMax H3 with Sparse Attention and the 8-step turbo LoRA, and Krea 2 with DLSS

### β4.9.0 — August 29, 2026
- **⧖ Clear recent**, on the left of the gallery bar. Hold it for three seconds and a glowing bar spans the gallery bar and retracts into the rune as it charges; let go at any point and nothing happens. It clears the last few hours of output — a testing run that did not work out — and leaves everything older alone, so the gallery you have built up is never at risk
- The window sits beside Auto-advance delay, in hours or days, and defaults to six hours

### β4.8.1 — August 29, 2026
- **Restart ComfyUI** joins the memory controls in ⚙ → Server. Asks twice, then waits for the server to come back and reconnects on its own. Needs ComfyUI-Manager, since core has no restart endpoint

### β4.8.0 — August 26, 2026
- **Memory controls in Settings.** Unload Models drops models from VRAM, Free Memory runs collection and empties the CUDA cache. Both call ComfyUI's own endpoint, so nothing extra needs installing
- **Free memory when the queue empties** — an optional toggle that does both once the last job finishes. Deliberately not between queued jobs: that would throw away the model cache and make the next render reload everything

### β4.7.1 — August 20, 2026
- **Fixed the output folder setting being ignored by video workflows.** It only rewrote four node types by name and the core SaveVideo was not among them, so every MiniMax render went wherever the workflow said instead. It now redirects any node that writes files, whatever that node is called

### β4.7.0 — August 20, 2026
- **Reference-image workflows.** MiniMax H3 reference-to-video is supported: images are named Reference 1, 2, 3 and a fresh empty slot appears as you fill the last one, up to what the node allows. Filling a slot the workflow never declared creates its loader at submit
- **Fixed a widget mapping bug affecting any node with converted inputs.** When a widget is turned into an input in ComfyUI, its stale value stays in the saved list. The app was skipping the name without skipping the slot, shifting every value after it — which is how a reference-sizing dropdown ended up holding an empty prompt
- Attention backend is a labelled dropdown, so Comfy Kitchen and Sage both work depending on what a workflow was built with
- New example: MiniMax H3 reference-to-video, shipping with the turbo LoRA at 0.75 and an otherwise empty stack

### β4.6.1 — August 19, 2026
- The ▣ Image tool now runs the vision node's own analysis preset rather than sending it an instruction, matching how the reference workflow is configured. Every other tool still sends its own instruction, since no preset can express "describe the style and ignore the subject"

### β4.6.0 — August 19, 2026
- **Fixed the Tools pane hanging.** The Image tool was sending "generate an incredibly detailed JSON prompt" as the request, directly underneath a system prompt forbidding JSON — a leftover from when the tools produced JSON. Contradictory instructions are a reliable way to make a small model thrash, which is why the same prompt behaved perfectly in ComfyUI and hung in the app. Both dead JSON prompts and the extraction path are gone
- Token limits and temperature are left to the node throughout. Capping them was guarding against a runaway whose actual cause was that contradiction
- **ᛗ Character freeform accepts images.** Add reference images and Describe from Images writes the character as prose, so the sheet is optional rather than the only way in

### β4.5.0 — August 18, 2026
- **Fixed the Image tool running away.** The permission clause was being appended a second time *after* the task, and an instruction sitting after the request tells a small model there is more to do, so it kept writing until it hit the token ceiling. A prompt that already grants permission is now left exactly as written
- **The Image and Text tools use a prompt proven against this node**, replacing the one written blind
- **LM Studio support is gone.** Everything runs on the ComfyUI-hosted VLM; text-only work gets a blank placeholder image the model is told to ignore. Its settings, its model picker and its dead helpers are removed
- **ᛖ Motion has its own duration field**, so the length no longer has to be written into the direction or inferred from the workflow

### β4.4.0 — August 14, 2026
- **Spectrum support.** Workflows using Spectrum Apply MiniMax H3 get a single on/off switch; its ten parameters stay hidden, since the conservative preset is the maintained default and is not something to be adjusting from a phone
- **Spectrum and the turbo LoRA are offered as one choice.** They do not combine, so turning either on turns the other off, and turbo defers to Spectrum when both are in the graph. Spectrum wants 20+ sampler steps and trades speed for quality; turbo does the reverse
- **ᛖ Motion pins its own encoder** — the 32B H3-tuned repack, which is both faster and more descriptive for shot planning, regardless of the encoder chosen in settings. Every other tool still follows that setting

### β4.3.0 — August 13, 2026
- **ᛖ Motion writes continuous takes, not slideshows.** Shots now carry their momentum across the cut: each one opens on the motion already in progress, makes exactly one development, and ends on an action still unfinished for the next to pick up. That applies at every keyframe, so a multi-keyframe clip reads as one take rather than a run of poses
- **Cut count follows content before duration.** A face carrying a line stays in one continuous shot however long the clip; action and reveals get the upper end of the range
- **Dialogue is exact or explicitly absent** — no more clips where characters vaguely talk

### β4.2.0 — August 13, 2026
- **Edits survive navigation, but workflows stay templates.** What you type or upload is held for the session, so glancing at the gallery no longer loses it. Nothing is written back to the stored workflow, which opens clean every time rather than carrying yesterday's prompt and reference image into tomorrow
- **Frames can be cleared** — an ✕ on the tile empties the slot, so a first-frame workflow can go back to text-only without reimporting
- Frame inputs no longer throw the page off-centre; the pair is laid out as one row inside the reading column

### β4.1.0 — August 12, 2026
- **Workflows repair themselves.** The app now keeps the original graph alongside the converted one, so when a converter fix lands your saved workflows are rebuilt automatically instead of asking you to delete and re-import. Anything still not valid is corrected against the server's own schema at submit, and the app says what it changed
- **Fixed a widget mapping bug that had been quietly shifting values.** Node settings are positional, and the app was reading them in schema key order rather than the widget order ComfyUI publishes. Values could land one slot out, which is what put a resolution into a quality dropdown and a frame rate into a bit depth field
- Preview-only nodes are skipped, since nothing they produce can reach the app

### β4.0.0 — August 12, 2026
- **LM Studio is no longer needed.** If the H3 Vision nodes are installed, every tool runs on the VLM that ComfyUI already has loaded, using a text encoder you pick from the usual folder browser. No second application, no port, no API. LM Studio still works as a fallback on servers without those nodes, and the app decides on its own which is available
- **JSON output is gone.** The Text and Image tools write prose, and the ᛗ Character sheet now produces one cohesive Krea 2 image prompt instead of a JSON object. Characters save and round-trip as readable lines
- Settings loses the provider pills, which were the wrong idea; there is just the encoder picker

### β3.11.0 — August 12, 2026
- **No LM Studio required for Motion.** A Vision Model section in settings lets you pick the provider: LM Studio as before, or **ComfyUI VLM**, which runs the model on ComfyUI itself using a text encoder you already have. Pick the encoder from the usual folder browser. The app only offers providers actually installed on your server
- **ᛖ Motion routes through H3VisionPromptor** when ComfyUI VLM is selected. It is purpose-built for this, so it owns the H3 format and the anchor line for each task type; the app hands it the scenario, the duration and up to four keyframes, and your Motion Instructions only override its template when you have edited them

### β3.10.0 — August 12, 2026
- **Fixed: instructions leaking into Motion output.** The prompt described its own structure using "PART 1, PART 2" scaffolding, and a model with no separate user field would reproduce that text instead of following it. The structure is now described by the labels it actually produces, the anchor line is supplied as a concrete value rather than promised, and a sanitiser trims any preamble and folds duplicated blocks back together
- **RTX Video Super Resolution** is recognised as an upscaler, so the Upscale toggle works with it. A workflow carrying both RTX and model-based upscaling shows one switch per method, named, and turning either on turns the other off
- **Bit depth defaults to 8** wherever a workflow arrives with something impossible in that slot

### β3.9.1 — August 11, 2026
- **Videos play their audio.** MiniMax H3 generates sound, and every video in the app was muted. The lightbox now plays with sound and gains a speaker control beside the other playback buttons; gallery tiles stay silent, since a grid of talking thumbnails is nobody's idea of a good time. If the browser refuses unmuted playback the button corrects itself rather than showing a state that isn't real. `M` toggles it on desktop

### β3.9.0 — August 10, 2026
- **ᛖ Motion handles up to six keyframes.** Each frame sits at a percentage of the clip, shown on a timeline you can drag. The percentage carries the meaning: one frame at 0% is image-to-video, one at 100% makes the video arrive at that image, two are first-and-last, three or more are keyframes the video passes through in turn. "Space evenly" redistributes them
- Anchor lines are built from that timeline, so every picture gets the right time and a frame at the end correctly reads "at the final moment" rather than a timestamp
- **Keyframe positions are editable in workflows too** — a `0%, 33%, 66%` value is recognised by its shape whatever the node calls it, and gets the same timeline with sliders
- Restored the Upscale toggle's controls, which had gone missing from the editor

### β3.8.1 — August 10, 2026
- **Recent Prompts previews what you wrote, not what the format demands.** Motion entries all opened with the same anchor line, so the list read as a wall of identical rows. Entries now store the direction you typed alongside the result and preview that instead. With no direction, the preview skips the boilerplate and starts at the part that actually describes the scene
- Tapping a Motion entry restores the whole run, direction and output together, so you can adjust and regenerate

### β3.8 — August 5, 2026
- **ᛖ Motion handles every input scenario.** First frame only, last frame only, both, or none at all. The two frame slots are independent now, so clearing one no longer promotes the other, and the prompt adapts: a closing frame makes the video *arrive* at that image, and with no frames at all the prompt is written from your direction alone
- **Fixed: single-image prompts referencing a second picture that was never provided.** The app now hands the model the exact anchor line for the scenario instead of leaving it to choose between templates it cannot verify

### β3.7 — August 5, 2026
- **Upscale toggle understands two-save workflows.** When a workflow saves both a normal and an upscaled file, switching Upscale off now removes the entire upscale branch, including its own save node, so you get one file instead of two identical ones. Workflows with a single save still route around the upscaler as before, and the toggle says which behaviour applies
- New example workflow: MiniMax H3 with the upscale branch and both saves

### β3.6 — August 4, 2026
- **ᛖ Motion now writes real MiniMax H3 prompts.** The first version produced a prose paragraph, which is not the shape H3 asks for. It now outputs the documented structure: the frame anchor line, `integrated_multimodal_description` with `[Shot N]` blocks and `MM:SS.mmm` cut times, `overall_soundscape`, and `non_diegetic_music`. Shot count is budgeted against the duration of the workflow you have open, camera moves use H3's own vocabulary, and dialogue is preserved verbatim in `<d>` tags
- **Two frames supported** — add a first and last frame and the anchor line covers both, matching the first-to-last-frame workflows. Tiles are labelled so the roles are never ambiguous

### β3.5 — August 3, 2026
- **Import workflows from video.** ComfyUI embeds the workflow in the videos it renders, the same way it does with PNGs. Drop an MP4, MOV, or WebM on the import box and the whole graph comes back, subgraphs included. Falls back to a raw scan for containers that store it differently
- **Roomier LLM budgets** — every tool's token allowance doubled and the word caps in the prompt writers were raised. The tools were quietly clipping detail that the video and image guides actually ask for
- The Copy button on tool results now matches the rest of the app instead of using the browser's default styling

### β3.4 — August 3, 2026
- **ᛖ Motion, a sixth tool.** Drop in a still, optionally add direction or dialogue, and get back a video prompt written the way modern video models actually want one: preservation rules first, then what moves in order, one camera movement, what changes in the light, sound tied to visible events, and the frame it ends on. No re-describing the picture, because the model already sees it
- The instructions driving it sit in an editable field below, prefilled and readable. Rewrite them for your own model and hit Save, or hit Default to put them back
- Results save to Recent Prompts under ᛖ, so a good motion prompt is one tap away from any workflow

### β3.3 — August 2, 2026
- **Subgraph support.** ComfyUI's collapsed subgraphs kept every control inside them invisible to the app, because the workflow file stores them as separate definitions with a single placeholder node in the graph. They are now inlined on import: internal nodes surface as real fields, promoted widgets keep their values, and bypassed subgraphs stay bypassed. Any workflow built with subgraphs will need re-importing
- **MiniMax H3 support**, with a new example workflow: first and last frame image tiles side by side, duration promoted near the top where it belongs rather than buried, and the model, encoder and VAEs all selectable
- **Upscale toggle** — video upscale chains become a single on/off bar in your theme colour, with the upscale model on its own picker. Off reroutes around the upscaler at submit
- Frame and image inputs are now dashed drop tiles matching the Tools pane, with a small camera button in the corner
- **Character sheets survive a truncated reply.** Long descriptions could exceed the model's output budget and get cut mid-JSON, which used to throw the whole response away. The token budget now scales with your input, and a partial reply is salvaged field by field instead of failing

### β3.2.1 — July 25, 2026
- **Chat stopped writing ad copy.** The chat system prompt now bans markdown, headers, bold, blockquotes, section breaks, em dashes, rhetorical questions and closing taglines outright, keeps replies short, and when you ask it to alter a prompt it returns the prompt alone and changes only what you asked
- **Rendered prompts are model-shaped.** "Show me" prompts now open with the shot type and camera angle and cap at 150 words of concrete, drawable detail, so fewer tokens are wasted on language image models ignore
- **Text tool converts both ways** — a JSON / Natural Language toggle sits under the prompt box and the button reads Generate Prompt. Paste JSON and get prose, paste prose and get JSON, in either direction
- **⇤ Send to Freeform** in the Character tool, the mirror of Load into Sheet, so a character moves between the 18 fields and a plain text box freely

### β3.2 — July 25, 2026
- **Hidden prompts are found now.** Workflows that route their prompt through a primitive string node (so the encoder's text box is an input socket, not a widget) used to show no prompt field at all. The app now reads the prompt wherever it actually lives, and works out positive vs negative by following the graph instead of guessing from names
- **GetNode / SetNode support** — workflows wired with KJNodes' named-wire nodes now import correctly, links resolved back to their real sources. Re-import any workflow that used them
- **ᚲ Copy / ᛈ Paste Parameters** — carry sampler, scheduler, steps, CFG, denoise, text encoders, VAE, aspect ratio, megapixels, model and both seeds from one workflow to another, leaving the prompt and LoRAs alone. Values the target can't use are skipped and counted rather than forced
- **The status line moved up and lit up.** It now sits at the top of the Tools pane and sticks there, glowing in your theme and pulsing while the model works, settling when it's done. The elapsed timer is untouched
- **New example workflow: LTX-2 video** with audio, image-to-video, and the spatial upscaler chain

### β3.1 — July 18, 2026
- **Pinned characters are personas now.** Pin ᛗ in Chat and you're talking TO that character: first person, in their voice, fully uncensored, over your local model. The persona instructions are visible and editable right in the pane. "Show me" renders whatever they just described, and "you" means them
- **"Show me" is grounded in the moment** — the image prompt is written from the character's latest message plus your request, not a long transcript, so what renders is what was just said
- **ᚲ Copy / ᛈ Paste LoRA combos** — copy a whole LoRA stack with weights and toggles from one workflow and paste it into any other. Trigger words follow automatically
- **⇅ Import / Export** for Styles and Characters — a plain JSON array any LLM can write for you. Entries merge by name (newest version wins since β4.9.10)
- **Filterable libraries** — past 8 saved entries, a filter box appears; on desktop the lists go two columns
- Elaborate/Extract moved between Copy-as and Save in the Style tool; Recent Prompts now highlights your selection

### β3.0 — July 16, 2026
- **Two new themes.** ⚜ **Aurum** — obsidian glass with molten metallic gold: the progress bar, rails, and active elements run an animated bright-core gradient that reads as polished metal, never flat. Legendary-tier. 📼 **Trapper** — 1990s fluorescent: translucent chartreuse current with hot-orange flashes on deep trapper-keeper blue
- **The viewer wraps.** Panning past the last image lands on the first, mouse, keys, or swipe — no more dead ends. Repeat now only governs auto-advance
- **Image tool speaks Natural Language** — output pill alongside JSON, same as the other tools
- **Roomier prompts** — every prompt box grew ~25% and all of them are drag-stretchable now, chat box included

### β2.9.4 — July 15, 2026
- **Keyboard navigation inside the image viewer actually works now** — A/D and the arrow keys pan through stacks and single images alike. The navigation function was scoped where the keyboard handler could never reach it, so keys silently did nothing while the on-screen arrows worked fine

### β2.9.3 — July 15, 2026
- **Gallery misses actually fixed at the root.** A finished render whose history wrote slowly (video runs especially) was being permanently locked out of the gallery by an overeager duplicate-guard — which is why the watchdog seemed to make things worse. Completion is now only marked done after images are actually collected, so the fast path and the watchdog can both retry until it lands
- Lightbox keyboard navigation now works in every stack viewer regardless of how it was opened

### β2.9.2 — July 15, 2026
- **The ghost of Gemma is exorcised.** If no LM Studio model was configured in *this* browser (settings are per-browser, so a fresh device or tester always starts empty), the app silently fell back to a hardcoded model that may not exist on your machine — producing a Python traceback from the node. There is no silent fallback anymore: every LLM feature checks first and tells you exactly what to do — "open ⚙ → LM Studio and tap ⌁ Find"

### β2.9.1 — July 15, 2026
- **The gallery can no longer miss a finished render.** Completion used to depend on catching a single WebSocket message; if it was dropped, the image sat on the server until you refreshed. A watchdog now polls active jobs directly, so every generation lands in the gallery without ever refreshing — and without resetting whatever you were doing in the other panes
- **Desktop lightbox navigation** — mouse clicks use the same edge zones as touch, hover reveals ‹ › arrows at the edges (bare glyphs, invisible on touch devices), and A/D and the arrow keys were already live

### β2.9 — July 14, 2026
- **∞ on every rendered bubble** — re-run the exact crafted prompt with a fresh seed, straight to the queue, no LLM round-trip. Seed-rolling a look you like is now one tap. A **Prompt** button beside it copies what the model actually wrote
- **Pinned ᛗ Character and ᛋ Style** — pin a saved character and style to the conversation and every "show me" honours them automatically. Standing art direction: Marla stays Marla, the style never drifts, and you never repeat yourself. Unpin with a tap
- **Sessions** — save a conversation (messages, render workflow, and pins together) and pick it back up later. Auto-named from your first message, update-in-place, tap to load, ✕ to delete

### β2.8 — July 14, 2026
- **Fixed: your uploaded image being ignored.** If an image upload failed mid-flight (the classic case: picking a photo while your phone's connection was still waking up), the app would silently render the workflow's original example image. Uploads now always attempt regardless of connection state, fail loudly, and Generate refuses to run until your chosen image has actually reached the server
- **VAE and Text Encoder pickers** — VAELoader and CLIP loader fields (single, dual, and triple) now open the folder-tree picker like every other model list. No more native dropdowns for encoder swaps
- **ᛗ Character is now a full studio.** Named character library with edit-in-place, exactly like Styles. Two input modes: **▦ Sheet** (the 18 fields, image extraction, JSON/Natural output, as before) and **≋ Freeform** (one box that takes natural language or pasted JSON). "Load into Sheet" converts either into the fields: JSON instantly, prose via the LLM. Save from either mode; tapping a saved character routes it to the right mode automatically

### β2.7 — July 14, 2026
- **ᛗ / ᛋ injection in Chat** — the same Character and Style pickers from the workflow editor now sit above the chat box. Drop a saved character or style into your message at the cursor, then "show me…" renders it

### β2.6 — July 14, 2026
- **⇄ Chat renders images now.** Pick a render workflow at the bottom of the Chat pane, then just talk. Say "show me…", "draw…", "generate…", or "make me a picture of…" and the model writes an image prompt from your conversation, pushes it through your chosen workflow (your enabled LoRA keywords prepended automatically, fresh seed every time), and the finished image lands in the conversation as its own bubble. Tap it to open the lightbox. Keep talking, keep iterating — "same scene but at dawn" just works, because the prompt is written from the whole conversation
- Renders use the exact same queue, progress bar, and gallery as everything else — chat images are gallery images
- A failed render reports its reason right in the conversation
- **Aspect ratio and megapixels in the pane** — if your render workflow has a ResolutionSelector, its ratio picker and a compact MP field appear right under the workflow selector. Set 16:9 at 3.5MP once and every conversational render honours it; each workflow remembers its own
- Recent Prompts no longer renders under Chat; that space belongs to the render workflow now

### β2.5 — July 13, 2026
- **Shuffle and repeat** in the lightbox, sitting alongside auto-advance. Shuffle uses a proper bag: every image shows once before any repeats, so it never lands on the same photo twice in ten steps. Repeat joins the ends together, for auto-advance and for manual swipes alike. Both glow in your theme while active and remember their state

### β2.4 — July 13, 2026
- **▸ Auto-advance** — step through images hands-free in the lightbox. The glyph sits with the other controls and burns in your theme colour while it runs. Delay is configurable in settings
- **Vertical carousel** — the gallery gets the lightbox's progress bar stood on its end: the thumb sizes itself to how much is on screen and tracks as you scroll

### β2.3 — July 13, 2026
- **Desktop layout** — on a wide screen the fields stop sprawling and settle into a readable column, while the gallery spreads out to use the space
- **Gallery view modes** — ᛜ dense, ▣ comfortable, ▤ full size (one image per row at its true aspect ratio, no square crop). Switches instantly, remembers your choice
- **▸ Auto-advance** — step through images hands-free in the lightbox. The glyph sits with the other controls and burns in your theme colour while it runs. Delay is configurable in settings
- **Vertical carousel** — the gallery gets the lightbox's progress bar stood on its end: the thumb sizes itself to how much is on screen and tracks as you scroll
- **Edge taps are narrower** — the next/previous zones shrank from 30% to 18% per side, and navigation is now blocked outright while pinching or zoomed
- **Keyboard shortcuts** (desktop, undocumented on purpose): Enter sends in chat, Ctrl/Cmd+Enter generates, A/D or arrows move image to image (lightbox and gallery), W/S scroll the gallery, Space toggles auto-advance, 1–4 switch tabs, `/` jumps to the prompt, Esc closes anything

### β2.2 — July 13, 2026
- **Keep model loaded** — stops LM Studio unloading the model after every call. On a large model, reloading between requests costs far more than the actual inference. On by default
- **Response timing** — every chat reply shows how long it took, and the Tools status line reports the same
- **Configurable timeout** — default raised from 3 to 10 minutes, adjustable in settings

### β2.1 — July 13, 2026
- **Bring your own model** — the LLM behind the Tools suite is no longer hardcoded. Set any LM Studio model key in settings, or tap **⌁ Find** to pull the list straight from LM Studio and pick from it. Optional separate vision model if you run one
- **Thinking toggle** — for reasoning models. Off by default. Automatically forced off for image analysis, where thinking is far slower for little gain, and left to you for text tasks where it actually helps
- **Reasoning traces are stripped** from every output, so `<think>` blocks never leak into your prompts, styles, characters, or chat

### β2.0 — July 13, 2026
- **Errors reach your pocket** — when a generation fails, the app now shows you *why*, on your phone: the failing node, the exception, and the full traceback behind a toggle. One tap copies the whole thing for a bug report. No more walking to the PC to read a console
- **Rejected workflows name names** — validation failures list exactly which node and which input ComfyUI refused
- **Any model, any format** — model pickers list your safetensors and GGUF files together. Pick either one and the app swaps the loader node to match on submit, keeping every link in the graph intact
- Model dropdowns now read their options from the live server for the exact node in your workflow, so no loader variant can be handed the wrong list

### β1.8 — July 11, 2026
- **ᛗ / ᛋ prompt injection** — saved Characters and Styles drop into any prompt at your cursor with one tap. Pills sit above the prompt box; no LLM, no clipboard, no retyping
- **Folder-tree pickers** — every LoRA and model dropdown is replaced by a navigable directory browser with breadcrumbs and live search. It opens inside your current file's folder, so swapping is two taps instead of scrolling past your entire collection. No more native dropdowns anywhere
- Editor and settings labels now share the same typographic language

### β1.7 — July 10, 2026
- **ᛗ Character from image** — extract a subject from up to 4 reference images straight into the 18 character fields. The LLM ignores style completely and returns schema-locked JSON, so the character arrives pre-filled and immediately editable
- **Character round-trip** — tap any saved ᛗ entry to reload it into the creator, tweak a few fields, and generate a variant

### β1.6 — July 9, 2026
- **ᛋ Style tool** — build a style library out of plain text you own, not opaque reference codes. Write a style, elaborate it with the LLM, or **extract one from up to 4 images** (subject ignored entirely, style only). Name it, save it, edit it, copy it as natural language or JSON
- Editable extraction instructions for both Style and Character, persisted between sessions

### β1.5 — July 8, 2026
- **Consolidated outputs** — optional override sends every generation to `output/<your folder>/<model>/` with dated filenames, so app renders stop scattering across the paths baked into each workflow. Name the folder whatever you like, or switch it off to respect your workflows' own save paths

### β1.4 — July 7, 2026
- **Tools is now a suite** — four tools behind glyph pills: ≡ Text, ▣ Image, ⇄ Chat, ᛗ Character
- **⇄ Chat** — talk directly to the model running in LM Studio, from your phone. Full conversation memory, one image attachment per message, live elapsed indicator, and fail-fast errors that name what went wrong
- **ᛗ Character Creator** — an 18-field character builder. Fill only what matters; output as instant JSON (assembled locally, no LLM round-trip) or LLM-composed natural language. Characters save to Recent Prompts under ᛗ
- **Uncensored by design** — every built-in system prompt now defers entirely to your local model. The app adds zero content filtering of its own; what your model allows is between you and the model you chose to run
- **GGUF everywhere** — GGUF models now populate loader dropdowns correctly (plus a fix for ComfyUI's newer COMBO spec across all model lists)
- **Glyph design language** — emoji replaced with typographic marks throughout the tools: ≡ ▣ ⇄ ᛗ ⌬ ⌁, with ∞ remaining the glowing blend marker (Legendary theme gives blended history entries a holographic border)
- **Prompt provenance** — Recent Prompts entries are tagged by source: ≡ ▣ ᛗ LoRA ∞
- Fixed: Chat hanging forever on send; image tiles bleeding into the Chat and Character panes; GGUF dropdowns coming back empty

### β1.3 — July 6, 2026
- **LoRA info panel** — tap ⌬ on any LoRA to pull its CivitAI page: trigger words as tappable glowing bubbles (tap to add/remove from your keyword set), example images with full generation metadata (prompt, sampler, steps, CFG, seed, model)
- **One-tap prompt harvesting** — Copy button on any LoRA example prompt sends it to your clipboard *and* your Recent Prompts history
- **Recent Prompts source labels** — history entries now tagged *Text*, *Image*, or *LoRA* so you know where each prompt came from
- **Multi-image Image ➔ JSON** — add up to 4 images as thumbnail tiles; each is analyzed individually, then blended into one cohesive prompt
- **Multi-prompt Text ➔ JSON** — blend up to 4 separate concepts into a single scene
- **Editable blend instructions** — tune how the LLM fuses your images/prompts; your edits persist
- Version number moved to settings panel; header now carries a glowing β

### β1.2 — July 5, 2026
- **JSON workflow import** — both standard ComfyUI exports and API-format files, converted on import (handles bypassed nodes, Reroutes, dict-style widgets, and modern COMBO specs)
- **Stale-import detection** — workflows imported under an older converter warn you to re-import after fixes
- **Advanced section** — unrecognized custom nodes expose their editable parameters in a collapsed section instead of disappearing
- **Seed lock** 🔒 — freeze the seed for A/B comparisons across models, LoRAs, and prompt edits
- **Ideogram color palette** — chip-based hex color picker, up to 12 colors
- **LoRA trigger keywords** — per-LoRA persistent keyword memory with aggregate Copy bar
- **Editable LoRA strength** — type exact values beyond the slider range
- Ideogram 4 quality presets corrected to 12 / 20 / 28 steps
- VRAM cleanup runs silently on every video generation (no more allocator crashes on repeat runs)

### β1.0 — July 5, 2026
- Initial public release: workflow import from PNG, auto-detected editor fields with smart sorting, gallery with prompt grouping and video autoplay, lightbox with swipe/auto-pan, ∞ iterate, 7 glow themes, queue with live progress and ETA, Tools pane (Text ➔ JSON / Image ➔ JSON via LM Studio)

---

## License

GPL-3.0 · free and open source · built by dreamerisms in conversation with Claude

If Return Current saves you trips to your desk, consider [supporting development](https://ko-fi.com/dreamerisms).
