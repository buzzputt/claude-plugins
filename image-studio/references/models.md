# Model notes

Written from memory, and these models change often. Check anything that matters for the job if you can search, and record what you find in the state file's `model.notes`. For a model that isn't listed, use the group it behaves like.

## Contents
- [Groups at a glance](#groups-at-a-glance)
- [Instruction-following models](#instruction-following-models): GPT Image, Gemini image, Flux Kontext / Flux 2, Qwen-Image-Edit, Seedream
- [Midjourney](#midjourney)
- [Tag-and-weight models](#tag-and-weight-models): Stable Diffusion family, many local setups
- [Text-first models](#text-first-models): Ideogram, Recraft
- [Other app tools](#other-app-tools): Firefly, Canva, Leonardo, Imagen

## Groups at a glance

| Group | Prompt style | Edits | Several fixes in one edit? | Text in image |
|---|---|---|---|---|
| Instruction-following | Plain sentences; can take instructions ("change X, keep Y") | Send the image and describe the change | Usually 2-3 if they're in separate areas | Good to very good |
| Midjourney | Short and descriptive, parameters at the end | Region edit in the web editor, or reroll | One area per Vary Region | Fair for short words |
| Tag-and-weight | Comma phrases, weights, separate negative prompt | Inpaint with a mask | One per masked area | Weak in older versions |
| Text-first | Sentences, quoted text | Varies by tool | Varies | Strong |

## Instruction-following models

**GPT Image** (ChatGPT, OpenAI API), **Gemini image** ("Nano Banana", "Nano Banana Pro", in the Gemini app, AI Studio or API), **Flux Kontext** and **Flux 2**, **Qwen-Image-Edit**, **Seedream**.

- **Prompt:** full plain sentences. Subject, setting, style, light, camera, shape. Detail helps up to a point; past a short paragraph, extra detail tends to get lost.
- **Edits:** attach the image and say what changes, described as the result, then what stays: "Replace the background with a warm marble kitchen counter. Keep the bottle, its label and its lighting exactly the same."
- **Several images:** most take a few reference images. Say which is which by order: "Use the first image as the product, the second for the color palette."
- **Text:** quote the exact words and say where they go and in what style. Pro and newer versions are much better at text.
- **Shape:** set it in the app's or API's setting when there is one, or else say it in words ("tall 2:3 poster").
- **Before you run it:**
  - Start a new chat for a new job, so old images don't bleed in.
  - Attach the files in the order the prompt names them.
  - For an edit, attach the latest best image, not the original, unless you're going back.
  - In ChatGPT or Gemini, ask for one image per message.
- **Watch for:** faces and fine detail getting softer over repeated edits, the whole image shifting slightly when only one area should change, and color drift. After 3-4 edits in a row, go back to the best image or regenerate.

## Midjourney

Versions: v7 is current as of this writing, v6.1 is older, and Niji is for anime styles.

- **Prompt:** short and descriptive. Most important words first; around 20-60 words works best. Midjourney doesn't follow instructions ("make it", "please change"), so describe the picture.
- **Parameters** go at the end: `--ar 2:3`, `--stylize` (0-1000, how much house style), `--chaos` (variety), `--no x` (things to leave out), `--seed`, `--v 7`, `--raw` (more literal).
- **References:**
  - Image prompts: put an image URL at the start, or drag the image into the web app.
  - `--sref <url>` for style, with `--sw` for weight.
  - v7 uses omni reference `--oref <url>` with `--ow` for a character or object. v6's `--cref` doesn't work in v7.
- **Edits:** in the web Editor, use Vary Region / erase to brush over an area and reprompt it. Use Vary (Subtle / Strong) for small or bigger takes, Pan / Zoom to extend, or reroll for layout problems.
- **Text:** keep it short and put it in quotes. Long text usually comes out garbled, so plan to add it in an editor.
- **Before you run it:**
  - Upload the reference images to the web app and copy their links for `--sref` / `--oref`.
  - Pick the version in settings, or add `--v 7`.
  - Choose a grid image and Upscale it before editing.

## Tag-and-weight models

Stable Diffusion 1.5 / SDXL / SD 3.5 and their fine-tunes, in tools like ComfyUI, Automatic1111, Forge or Invoke. Flux run locally usually prefers sentences, so treat it as instruction-following for wording.

- **Prompt:** comma-separated phrases, most important first. Weights like `(lighthouse:1.3)` in A1111-style tools. Fine-tunes often expect their own trigger words.
- **Negative prompt:** a separate field. Keep it short and specific to problems you've actually seen.
- **Settings matter as much as words:** model or checkpoint, sampler, steps, CFG, resolution, seed. Give them as a labeled block.
- **Edits:** inpaint with a mask over the area, and set denoise around 0.3-0.5 for small fixes or 0.6-0.8 to replace something. Use ControlNet (pose, depth, canny) to hold layout, and IP-Adapter for style or face references.
- **Before you run it:** pick the checkpoint and any LoRA (with its weight), set the resolution the model was trained on, fix the seed when you're tweaking words, and paint the mask over the right area.
- **Text:** weak before SD 3.x. Add text afterwards.

## Text-first models

**Ideogram** (2.0 / 3.0) and **Recraft** (V3; also does vector output).

- **Prompt:** sentences. Put the exact text in quotes, say where it goes, and describe the font style in words.
- **Ideogram:** turn Magic Prompt off when the prompt is already tuned, because it rewrites it. Pick the style preset and aspect ratio in settings. Edits go through the canvas / Magic Fill with a region.
- **Recraft:** choose the style (and vector or raster) in settings, not in the prompt. Brand colors can be set as a palette.

## Other app tools

**Adobe Firefly** (also Generative Fill in Photoshop), **Canva**, **Leonardo**, **Google Imagen** (also inside other apps).

- Mostly sentence prompts. Style, shape and "content type" are usually settings, so list them in the before-you-run-it steps.
- **Region edits** (Generative Fill and the like): select the area and type only what goes in it, not the whole scene.
- **Leonardo:** pick the model and preset in settings, and use image guidance for references.
