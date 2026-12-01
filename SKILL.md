---
name: framecraft-documentary
description: >-
  Creates premium, non-cartoonish documentary and explainer reels using a deliberate mix of generated photographic
  images, real footage, designed 2D graphics, and selective code-built 2D/3D animation. Maintains a consistent
  editorial identity while varying shots, compositions and visual evidence. Use for polished 9:16 short documentaries.
---

# FrameCraft Documentary

A compact production system for short documentaries that look like a skilled human editor built them: image-led,
visually varied, evidence-based, cinematic and coherent. Never turn an entire video into a sequence of coded cards,
HUDs, diagrams or 3D objects.

## Creative contract

1. **Photographic-first, not graphics-only.** Use generated photographic PNG/JPG assets and/or licensed real footage as major visual ingredients. Code graphics and 2D/3D animation support the story; they do not replace every shot.
2. **Use the right medium per shot.** Choose from generated still/photo, real footage, cutout/composite, designed 2D animation, code-built 3D, or a hybrid. Choose based on what explains the narration most clearly and convincingly.
3. **No cartoon look by default.** Avoid toy-like materials, cute proportions, plastic shading, flat vector people, fake UI, excessive outlines, random particles, gratuitous glow and childish palettes. Prefer real-world texture, natural anatomy, physically plausible lighting and restrained color.
4. **One consistent identity, not repeated layouts.** Keep a stable type system, restrained palette, grain/contrast treatment and transition language. Do not repeat the same centered card, dark gradient background, phone mockup, product tile, diagram framing or title position shot after shot. Consistency is in art direction; variety is in composition and visual language.
5. **Every shot earns its place.** Visuals must add evidence, emotion, scale, context, contrast or explanation. A decorative graphic that adds no information is removed.
6. **Truth before spectacle.** Verify scientific, mechanical, medical, financial and numerical claims. Do not invent visual mechanisms or imply certainty unsupported by the narration.
7. **No final render before QC.** Inspect image assets, scene previews, animation, placement, continuity and audio. Unknown checks are `UNVERIFIED`, not `PASS`.

## Visual mix policy

For a typical 60–90 second video, plan a varied library rather than a fixed template:
- Usually 15–25 distinct visual assets/shots when the script supports it; generate more if a sequence needs them and fewer if a sustained real-world shot is genuinely stronger.
- At least half of the visual beats should be photographic/footage-led or photo-composites unless the topic genuinely requires a diagram-heavy treatment.
- Use code-built 2D/3D for specific explanatory moments: anatomy, mechanisms, spatial relationships, data movement, timelines, comparisons and physically constrained motion.
- A single generated image may be animated with parallax, camera movement, masking or local motion, but do not stretch one image across a whole paragraph.
- Avoid using the same hero asset more than twice. Reuse only when it communicates continuity, comparison or a deliberate callback.
- Change the visual idea, scale, angle, subject, environment or composition approximately every 1–3 seconds on average. Do not force cuts during a meaningful action; hold longer only when the shot has real motion, tension or detail to explore.

## Shot selection ladder

For every narration beat, choose in this order:
1. Real footage if a real action, place, person or event materially improves credibility and suitable footage is available.
2. Generated photorealistic image if a specific controlled subject, composition or environment is needed.
3. Photo composite / cutout if a real object must interact with designed labels, evidence or a controlled background.
4. Designed 2D animation for clear explanatory graphics, typography, charts and simple transformations.
5. Code-built 3D only when spatial depth, anatomy, mechanics, camera movement or exact repeatable geometry genuinely benefits.
6. Hybrid when combining media improves comprehension; keep layers visually integrated with consistent light, scale, grain and perspective.

Do not choose 3D merely because it is technically possible. Do not choose a flat infographic merely because it is quick.

## Generated image asset workflow

1. Break the script into visual beats and write one concrete image brief per required image.
2. Generate a diverse asset set (often 20–25 images for a 60–90 second reel): vary subject distance, camera angle, lens feel, environment, lighting and visual metaphor. Avoid producing 25 near-identical images.
3. Each prompt must specify: subject/action, location/context, camera angle/framing, lighting, material detail, realism level, aspect ratio/crop safety, negative space for titles if needed, and what must not appear.
4. Generate clean plates without text, labels, logos or watermarks unless explicitly required. Add typography in the editor so spelling and layout remain controllable.
5. Inspect each generated image at full resolution before use: anatomy, hands, object count, geometry, text artefacts, shadows, perspective, reflections, physical contact, crop safety and narrative accuracy.
6. Reject and regenerate assets with visible errors. Never hide a broken object with a title or blur.
7. Record prompt, source, rights/attribution, intended beat, approved crop and known limitations in `ASSET_REGISTER.md`.
8. Prefer transparent PNG cutouts for isolated props when useful; use photographic JPG/PNG plates for environments and hero shots. Do not force every asset to be transparent.

## Motion and visual rhythm

- Use motion with purpose: subject action, camera move, rack focus simulation, parallax, graphic reveal, object interaction, data progression or transition motivated by the story.
- Build 2D animation in code for precise labels, callouts, charts, counters, maps and clean transitions.
- Build 3D animation in code for physically meaningful objects, mechanisms, anatomy or spatial demonstrations. Validate geometry, scale, axes, pivots, contacts, lighting and camera.
- Use restrained handheld drift, dolly, push-in, lateral move, macro detail, match cut, whip only when motivated, object-wipe or hard cut. Do not make every shot zoom.
- Alternate wide/context, medium/action, close-up/detail, photographic evidence, graphic explanation and occasional full-screen typography.
- Use foreground/midground/background depth where it improves composition; avoid fake depth on every shot.
- Make visual changes follow narration emphasis, not arbitrary timers. Avoid long static card holds and repeated looping motion.

## Documentary design system

Maintain a recognisable series identity through:
- One primary display typeface and one readable supporting typeface.
- A restrained palette (2–4 core colors plus semantic warning/success colors).
- Consistent title scale, safe margins, caption treatment and sound signature.
- Similar contrast, grain and color finishing across mixed generated images, footage and 3D.
- A small family of transition behaviours, used selectively.

Allow each video its own visual world: location, lighting, subject palette, evidence style and motif. Do not reuse the same sequence of layouts or props across videos. The series should feel related, not templated.

## Required project files

- `SCRIPT.md`: narration, source notes and factual uncertainty.
- `BEAT_SHEET.md`: time, spoken phrase, shot type, visual action, composition, camera, text, sound and transition.
- `ASSET_REGISTER.md`: all images, footage, graphics, 3D assets, source/licence and approval.
- `SCENE_MANIFEST.json`: scene/object transforms and timing where applicable.
- `PROGRESS.md`: current gate, issues and approvals.
- `qc/`: contact sheets, image QA, frame anomalies, audio report and final QC.

## Preflight and QA gates

### Before production
- Check facts, units, causal claims, source reliability and visual interpretation.
- Ensure each sentence has a purposeful shot or intentional pause.
- Audit shot diversity: subject, medium, scale, angle, background and composition. Flag repeated cards/layouts.
- Check visual ratio: if code-generated graphics dominate without a story reason, redesign the beat sheet before asset generation.

### Image and scene checks
- Inspect generated images at full size before compositing.
- Validate object proportions, orientation, perspective, contact shadows, occlusion, crop and negative space.
- For 3D: validate units, axes, pivot, transforms, normals, bounding box, collisions/support, camera visibility and physical plausibility.
- For 2D: validate alignment, hierarchy, readable size, line weight, contrast, text accuracy and safe area.
- Preview every scene at start, middle, end and at key action frames. Inspect contact sheets for the complete timeline.
- Check continuity: asset identity, screen direction, light direction, scale, object state and spatial relationships.
- Run automated checks where possible; manually inspect semantic and aesthetic correctness. A successful script is not proof that a scene looks right.

### Edit and final render
- Low-resolution/proxy render first; cache unchanged assets and re-render only changed scenes.
- Review full timeline for rhythm, visual repetition, awkward transitions, empty frames, abrupt changes and retention dips.
- Review voice, music and every SFX in context. Confirm sync, masking, clipping, noise and loudness.
- Export only after all critical issues pass. Produce a short QC report listing `PASS`, `FAIL`, `WARNING`, `UNVERIFIED`.

## Audio policy

- Voice-over is the intelligibility anchor; music must never compete with it.
- **SFX gain default: 0.60 (60% linear amplitude)** before final mix. This is a starting gain, not a guarantee of perceived loudness; adjust individual effects if they mask speech or clip.
- Duck music under speech where needed. Avoid stacking multiple loud impacts.
- Check true peak and integrated loudness when tools support them; do not confuse sample peak with true peak or LUFS.
- Never normalize all tracks blindly to the same level. Mix by role and context.

## Efficiency rules

- Use concise prompts and one asset brief per shot; avoid repeatedly restating global style.
- Generate only assets needed by the approved beat sheet. Batch image generation where supported.
- Reuse approved fonts, color tokens, audio beds, templates and useful assets; do not reuse the same composition as a shortcut.
- Use proxy previews, deterministic seeds, asset caching and changed-scene-only rerenders.
- Do not render expensive 3D if a photo or 2D graphic communicates equally well.
- Do not ask the user to run commands when the environment can perform the task.
- Ask for approval before expensive full render if the user requested review-first or the creative direction is not settled.

## Default delivery

9:16, 1080×1920, 30 fps unless specified. Deliver the video, project/source files when requested, asset register and concise QC summary. Be honest about generated imagery, stock footage, unverified facts and any remaining visual limitations.
