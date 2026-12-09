---
name: scail2-video-swap
description: Replace a character in a video locally using SCAIL-2, a reference image and tracked colored masks in ComfyUI. Use for source-video-driven character replacement.
---

# SCAIL-2 视频人物替换

Use the user's source video and character reference. A character-specific LoRA is optional and can generate a reference in a compatible image model. Select references by visible resemblance and ask for one if identity cannot be established.

1. Inspect duration, frame rate, cuts, audio, subject and props. Choose a difficult representative shot for a pilot.
2. Identify the local ComfyUI and installed nodes/models using its API. Read [references/setup.md](references/setup.md) for the tested hardware, model links and settings. Reuse existing weights and install missing dependencies where authorized.
3. For the initial 8 GB trial, prepare an 832×480, 16 fps, 33-frame clip. Track the source person and reference character with SAM3 Video Track. Use SCAIL2ColoredMask in replacement mode to produce aligned source and reference identity masks. Inspect masks for tracking loss and correct failures. Split longer footage at cuts with timestamped overlap.
4. The editable workflows in assets provide preprocessing and generation starting points. Select actual files, subject labels and prompts. Encode the driving mask as a lossless, frame-aligned video and load its matching reference mask. Supply the original RGB clip as pose_video to WanSCAILToVideo with replacement_mode enabled. Match the reference framing to each shot. Run preprocessing and generation separately to manage memory.
5. Compare pilot output with the original and reference, especially face, proportions, hands, object contact, original-character remnants and mask edges. Track important original foreground elements separately and check occlusion order. A smaller replacement may expose background that needs reconstruction. Fix significant defects and rerun.
6. Render and inspect each shot and seam, composite original layers where suitable, restore the original audio, and export. Use interpolation or upscale when desired. Verify full decode, duration, frame rate and source audio.

The previous RTX 5060 Laptop 8 GB / 32 GB RAM pilot took roughly three minutes per 33-frame 832×480, 16 fps sample with six steps, excluding preparation. This is a measurement, not a guarantee. It had framing drift, unreliable hand-to-hammer contact and mask leakage. Dynamic white-mesh guidance is a separate workflow.
