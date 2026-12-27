# THE LAST SENTINELS
# Semi-Automated Production Workflow V1.0

## 1. Purpose

This document defines the working production process for The Last Sentinels using ChatGPT for production planning and quality control, Gemini for image generation, GitHub for project records and approved assets, and CapCut for final editing.

The workflow is semi-automated. The creator retains approval authority over every generated visual and every production milestone.

The immediate objective is to reduce repeated prompt writing, avoid unnecessary image generations, protect visual continuity, and keep production records accurate without building a custom dashboard.

## 2. Tool responsibilities

### ChatGPT: production manager
- Use the approved Story Bible, Character Bible, Aderia World and Geography Bible, military structure, scripts, storyboard and continuity tracker.
- Prepare scene and shot instructions.
- Prepare Gemini prompts and list the exact reference images to attach.
- Always include the exact GitHub destination folder link with every production prompt.
- Prepare concise review criteria for each image.
- Record approved decisions and continuity notes.
- Never claim to have inspected an image unless its contents were actually accessible.
- Never claim an upload or GitHub change succeeded unless the relevant tool confirms it.

### Gemini: image generation and correction
- Generate the requested image using the supplied prompt and references.
- Prefer a targeted edit when an image is substantially correct.
- Do not regenerate an image for a minor defect that can be cropped, masked or corrected during editing.
- Avoid generating readable text, dates, names, numbers, maps or screen content when those will be added in post-production.
- Use approved individual character references as the primary identity authority.

### GitHub: source of truth
- Store approved project documents, prompts, image assets and production records.
- Preserve the existing repository structure and naming conventions.
- Store each asset in its correct scene folder.
- Do not replace or delete an approved version without an explicit reason and version update.

### CapCut: final assembly
- Assemble approved stills and video clips.
- Use crops, pans, zooms and reframing to create additional editorial coverage from a single approved image where appropriate.
- Add readable text, maps, records, labels, sound effects, dialogue, music and transitions during editing.
- Keep project files and final exports in their designated folders.

## 3. Standard shot workflow

For every shot, follow these steps:

1. **Check story context.** Confirm the scene purpose, timeline, character actions and continuity constraints against the approved project documents.
2. **Decide whether a new image is necessary.** Consider reusing an approved image, cropping an existing image, or using a short video only where motion adds value.
3. **Prepare the prompt packet.** Include:
   - Shot ID and title.
   - Scene purpose and action.
   - Characters appearing.
   - Exact reference images to attach.
   - Location reference.
   - Camera and composition.
   - Continuity restrictions.
   - Filename.
   - Direct GitHub scene-folder link.
   - Short approval checklist.
4. **Generate in Gemini.** Submit one planned generation. Do not make exploratory variations unless a real issue requires them.
5. **Review the result.** Check identity, number of characters, uniforms, location, composition, expression, story accuracy and continuity.
6. **Approve or correct.** The creator makes the final decision. Use a targeted correction for a specific defect. Regenerate only when the image fails an important requirement.
7. **Save to GitHub.** Upload the approved image to the exact scene folder with the agreed filename.
8. **Update the tracker.** Record status, filename, version, approval basis and any continuity note.
9. **Move to the next shot.** Do not reopen approved shots unless a later continuity conflict makes it necessary.

## 4. Approval statuses

Use these statuses consistently:

- PLANNED: shot is identified but prompt is not ready.
- PROMPT READY: prompt and references are prepared.
- GENERATED: image has been generated but not reviewed.
- NEEDS CORRECTION: image has a specific defect to fix.
- APPROVED: image meets the required criteria.
- APPROVED WITH NOTE: image is usable with a documented minor continuity issue.
- REJECTED: image cannot be used.
- UPLOADED: approved asset is confirmed in the correct GitHub folder.

An image is not considered uploaded merely because a filename or path has been discussed. Confirm the GitHub operation or repository contents.

## 5. Generation-saving rules

1. Use the individual approved character reference as the primary source for each person's face and appearance.
2. Use approved location references to preserve the environment.
3. Use an earlier approved scene image as a continuity reference only when it helps preserve camera, lighting or blocking. It must not override individual character identity references.
4. Do not attach entire bibles when a small set of exact reference images and a focused prompt are sufficient.
5. Do not generate text-heavy screens, maps or documents. Add exact content in CapCut or another editor.
6. Reuse a good wide image for editorial crops where the resolution allows.
7. Accept minor background differences when they do not affect story comprehension or continuity.
8. Correct only the faulty element when editing is available.
9. Avoid generating a video for a shot that works as a still with a slow pan or zoom.
10. Prepare the prompt, references, filename and review criteria before opening Gemini.

## 6. Visual continuity rules

- Individual approved character references are the primary authority for identity.
- The approved team reference is secondary and must not override individual references.
- Preserve the established fictional Sentinel Defence Force uniform design: muted olive digital camouflage, blank patches, no real-world flags or insignia.
- Preserve approved location layouts and furniture positions.
- Record accepted deviations in the scene continuity notes.
- Keep Tunde Akin and Tamuno Briggs visibly distinct.
- Preserve the characters' established Nigerian cultural identities and natural dialogue.
- Fictionalise Aderia's geography, institutions and military identity. Do not introduce real-world Nigerian military insignia.

## 7. Scene prompt packet template

Every new prompt should include:

- Scene and shot ID:
- Shot title:
- Story purpose:
- Timeline and location:
- Characters and actions:
- Required reference images:
- Camera and composition:
- Lighting and visual style:
- Continuity requirements:
- What must not appear:
- Exact output filename:
- GitHub destination folder link:
- Review checklist:

Avoid repeating the entire series bible in every prompt. Put only the information needed for the specific shot in the prompt, while preserving the core identity and continuity rules.

## 8. Review checklist

Review each generated image against the applicable points:

- Correct number of characters.
- Faces match the approved individual references.
- Distinguishing features and body builds remain consistent.
- Correct uniform and fictional insignia rules.
- Correct location and room layout.
- Correct props and evidence for the scene.
- Expressions and body language fit the story.
- Camera composition supports the intended shot.
- No unwanted readable AI-generated text.
- No contradiction with the episode timeline or established facts.

Record any minor accepted deviation rather than repeatedly regenerating the image.

## 9. File naming

Use the existing convention:

E01_S[SCENE]_[SHOT]_[SHORT_DESCRIPTION]_V01.jpeg

Example:

E01_S04_A_ESTABLISHING_KNOWN_FACTS_V01.jpeg

Increment the version when a revised image is generated. Preserve the previously approved version unless there is a clear replacement decision.

## 10. Implementation phases

### Phase 1: Standardise the current manual workflow
- Continue using ChatGPT for prompt preparation and review.
- Continue using Gemini's interface for generation.
- Include the GitHub folder link in every prompt response.
- Maintain scene folders and approval notes.
- Finish the current Episode One storyboard assets using this method.

### Phase 2: Improve production tracking
- Maintain one shot register for Episode One.
- Track shot ID, prompt status, generation status, approval, filename, GitHub location and continuity notes.
- Update the register after each approval.
- Avoid creating duplicate tracking documents for the same information.

### Phase 3: Introduce limited automation
Only after Phase 1 and Phase 2 are working reliably:
- Consider a small workflow that prepares prompt packets from the shot register.
- Consider automated filename and folder checks.
- Consider GitHub-based status updates where the connector supports them.
- Keep image approval manual.
- Do not assume the Gemini consumer app can be controlled by an API. API use may require a separate Google AI Studio/Gemini API setup, model availability checks and separate billing.

### Phase 4: Dashboard later
A production dashboard is deferred until the workflow has been tested across several scenes. It may eventually show:
- Episode and scene progress.
- Shot approval status.
- Required references.
- Generated and approved asset links.
- Continuity notes.
- Outstanding corrections.

## 11. Cost and data discipline

- Do not introduce paid APIs or automation services until the expected saving is clear.
- Prefer existing tools and the Gemini interface for the current production stage.
- Keep prompts concise and shot-specific.
- Avoid uploading large documents repeatedly when approved reference images and project documents already establish the relevant facts.
- Back up important approved assets.
- Use video generation selectively because it can consume more resources than still-image generation.

## 12. Current operating decision

The approved production approach is:

- Automation level: Semi-automated.
- Main image generator: Gemini.
- Production manager and quality-control assistant: ChatGPT.
- Project archive and source of truth: GitHub.
- Editing: CapCut.
- Custom dashboard: Deferred.

The creator retains final approval over all generated images and production decisions.
