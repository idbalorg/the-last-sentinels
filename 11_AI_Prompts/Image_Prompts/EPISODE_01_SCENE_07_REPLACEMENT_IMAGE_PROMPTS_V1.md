# Episode 01, Scene 07 — Replacement Image Prompts
**Prompt pack:** V1.0  
**Prepared:** 30 December 2026  
**Authority:** Complete Episode One Screenplay V1.13 and Scene 07 visual-continuity README.  
**Target workflow:** Google Gemini image generation and editing, using approved vehicle and character references. ComfyUI remains part of the project's image workflow and asset organisation; Qwen Image 2.1 was an earlier experiment, not the current image-generation choice.

## Important source-control note
The separate scene draft `SCENE_07_THE_ROAD_TO_KORDAI.md` is Version 1.4 and contains outdated blocking that conflicts with Complete Screenplay V1.13. Do not use its older seating description. V1.13 is the dialogue and blocking authority.

## Before generating
- Use the matching approved vehicle interior master as the base/composition reference (Image 1).
- Add the named approved character reference images as identity references.
- Do not use the incorrect existing Shot B, C or D as the main image/base reference. Their seating is the reason for replacement.
- Preserve the vehicle's exact body, dashboard, upholstery, window layout, trim, markings and colour from its vehicle master. Do not redesign it.
- Preserve each character's face, age, skin tone, hair, build and approved uniform from their individual reference. Do not blend identities.
- Keep the visual style consistent with the approved Scene 7 exterior stills: grounded cinematic realism, natural daylight, restrained colour grading, believable human proportions.
- Landscape 16:9 composition. No captions, subtitles, logos, flags, extra insignia or readable AI-generated text.

---

## Shot 7B — Vehicle 01, correct seating

**Output filename:** `E01_S07_B_VEHICLE_01_CORRECT_SEATING_V01.jpeg`

**Reference images**
1. Base: `04_Storyboard/Location_References/SDF_TRANSPORT_VEHICLE_01_INTERIOR_MASTER_REFERENCE_V01.jpeg`
2. Chukwudi identity: `02_Character_Design/Chukwudi/CHUKWUDI_OKAFOR_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`
3. Ibrahim identity: `02_Character_Design/Ibrahim/IBRAHIM_DANJUMA_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`
4. Musa identity: `02_Character_Design/Musa/MUSA_GAMBO_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`

**Prompt**

Create a photorealistic cinematic interior still inside the exact SDF Vehicle 01 shown in the vehicle interior reference. Treat that vehicle reference as the authoritative guide for the cabin, dashboard, seats, windows, trim, colours and camera realism. Do not redesign or substitute the vehicle.

Show the three characters in the correct, unmistakable seating positions:
- Chukwudi is the driver, seated in the driver's seat with his hands naturally positioned on the steering wheel and his attention on the road.
- Ibrahim is in the front passenger seat beside the driver, reviewing the route information calmly.
- Musa is seated alone in the rear passenger row, looking out through the side window at the passing northern Aderian landscape.

Use the individual character references to preserve each man's exact identity and approved appearance. Chukwudi must read clearly as the driver. Ibrahim must be visibly in the front passenger seat. Musa must be visibly behind them in the rear row. Keep all three in their own seats with realistic body proportions and natural posture.

Camera position: a restrained wide interior angle from the rear cabin, looking diagonally forward so the driver, front passenger and rear passenger positions are all legible in one frame. The vehicle is moving on a normal paved northern Aderian highway in late morning. Natural daylight enters through the windows. The mood is focused and conversational, not action-heavy.

Grounded cinematic realism, believable reflections and glass, realistic hands, consistent uniform details, subtle depth of field, 16:9 landscape frame.

**Negative prompt / exclusions**

Do not put Chukwudi in the front passenger seat or rear seat. Do not put Ibrahim behind the driver. Do not put Musa in either front seat. No extra passengers, no Tunde, no Zainab, no duplicate people, no merged faces, no duplicated limbs, no distorted hands, no floating objects, no altered vehicle layout, no left/right seat reversal relative to the vehicle reference, no steering wheel on the wrong side, no readable text, no logos or real-world military insignia.

---

## Shot 7C — Vehicle 02, correct seating

**Output filename:** `E01_S07_C_VEHICLE_02_CORRECT_SEATING_V01.jpeg`

**Reference images**
1. Base: `04_Storyboard/Location_References/SDF_TRANSPORT_VEHICLE_02_INTERIOR_MASTER_REFERENCE_V01.jpeg`
2. Tamuno identity: `02_Character_Design/Tamuno/TAMUNO_BRIGGS_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`
3. Tunde identity: `02_Character_Design/Tunde/TUNDE_AKIN_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`
4. Zainab identity: `02_Character_Design/Zainab/ZAINAB_BELLO_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`

**Prompt**

Create a photorealistic cinematic interior still inside the exact SDF Vehicle 02 shown in the vehicle interior reference. Treat that vehicle reference as the authoritative guide for the cabin, dashboard, seats, windows, trim, colours and camera realism. Do not redesign or substitute the vehicle.

Show the three characters in the correct, unmistakable seating positions:
- Tamuno is driving, seated in the driver's seat, focused on the road while operating his communications equipment safely.
- Tunde sits in the front passenger seat beside Tamuno. He is checking his mobile phone briefly, with a subdued, thoughtful expression.
- Zainab sits in the rear passenger row, attentive and composed, following the conversation.

Use the individual character references to preserve each person's exact identity and approved appearance. Tamuno must read clearly as the driver. Tunde must be visibly in the front passenger seat. Zainab must be visibly behind them in the rear row. Do not swap their seats.

Camera position: a restrained wide interior angle from the rear cabin, looking diagonally forward so all three seating positions are clear. The vehicle is moving on a normal paved northern Aderian highway in late morning. Natural daylight enters through the windows. Keep the mood calm and familiar, with no dramatic action.

Grounded cinematic realism, believable reflections and glass, realistic hands, consistent uniform details, subtle depth of field, 16:9 landscape frame.

**Negative prompt / exclusions**

Do not put Tamuno in the front passenger seat or rear seat. Do not put Tunde in the driver's seat or rear seat. Do not put Zainab in either front seat. No extra passengers, no Ibrahim, no Chukwudi, no Musa, no duplicate people, no merged faces, no duplicated limbs, no distorted hands, no floating objects, no altered vehicle layout, no left/right seat reversal relative to the vehicle reference, no steering wheel on the wrong side, no readable text, no logos or real-world military insignia.

---

## Shot 7D — Tunde's missed-call reaction, Vehicle 02

**Output filename:** `E01_S07_D_TUNDE_MISSED_CALL_VEHICLE_02_V01.jpeg`

**Reference images**
1. Base: `04_Storyboard/Location_References/SDF_TRANSPORT_VEHICLE_02_INTERIOR_MASTER_REFERENCE_V01.jpeg`
2. Tunde identity: `02_Character_Design/Tunde/TUNDE_AKIN_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`
3. Optional identity/continuity reference: `02_Character_Design/Tamuno/TAMUNO_BRIGGS_COMPLETE_CHARACTER_REFERENCE_V1.jpeg`

**Prompt**

Create a photorealistic cinematic close interior still inside the exact SDF Vehicle 02 shown in the vehicle interior reference. This is a separate reaction insert during the same journey as Shot 7C. Preserve the exact vehicle cabin, upholstery, dashboard, window layout, colours and trim from the reference.

Focus on Tunde seated in the FRONT PASSENGER SEAT. He has just noticed a missed call on his mobile phone from his wife. He pauses for a brief moment, looking down at the phone with a quiet, restrained expression before putting it away. His emotion should be subtle and personal, not tearful or exaggerated. The phone screen may show a soft, generic call-notification glow, but must contain no readable words or invented names.

Tamuno remains the driver in the driver's seat. If visible, show only a natural partial profile or shoulder in the driver's position, softly out of focus. Zainab remains in the rear passenger row and may be outside the crop. Do not introduce Musa or any character from Vehicle 01.

Camera position: medium close-up from near the dashboard or centre of the cabin, angled toward Tunde in the front passenger seat. Keep enough of the passenger-side window and cabin visible to establish that he is inside Vehicle 02. Late-morning daylight, normal highway movement suggested softly through the windows, grounded cinematic realism, natural skin texture, realistic hands and phone, restrained colour grading, 16:9 landscape frame.

**Negative prompt / exclusions**

Tunde must not be driving and must not be seated in the rear. Do not show Tunde and Zainab together as if they are having a conversation. Do not show Musa. Do not place Tunde in Vehicle 01. No extra passengers, no duplicate people, no merged faces, no distorted hands, no malformed phone, no readable phone text, no exaggerated sadness, no altered vehicle design, no real-world flags or military insignia.

---

## Credit-saving generation order
1. Generate Shot 7B first and check the three seat positions before spending credits on further variations.
2. Generate Shot 7C and check the three seat positions.
3. Generate Shot 7D only after 7C is correct. It is a close reaction insert, not a new scene or a new conversation.
4. Do not regenerate approved exterior Shots 7A, 7E or 7F.
5. Do not mark any replacement approved until the faces, seats, vehicle identity and continuity have been visually checked.

## Acceptance checklist
- [ ] Vehicle 01 matches its approved interior master.
- [ ] Chukwudi drives Vehicle 01; Ibrahim is front passenger; Musa is rear.
- [ ] Vehicle 02 matches its approved interior master.
- [ ] Tamuno drives Vehicle 02; Tunde is front passenger; Zainab is rear.
- [ ] Shot 7D shows Tunde in the front passenger seat of Vehicle 02, reacting quietly to his phone.
- [ ] No image combines Musa and Zainab in one vehicle.
- [ ] Character faces, uniforms and vehicle details match approved references.
- [ ] No new action, threat or unsupported event is introduced.


## Final replacement status — 30 December 2026

The three replacement images have been generated, uploaded and approved:

- Shot 7B: `E01_S07_B_VEHICLE_01_CORRECT_SEATING_V02.jpeg`
- Shot 7C: `E01_S07_C_VEHICLE_02_CORRECT_SEATING_V02.jpeg`
- Shot 7D: `E01_S07_D_TUNDE_MISSED_CALL_VEHICLE_02_V01.jpeg`

Shot 7B was checked for correct Vehicle 01 orientation and seating. Shot 7C was checked for correct Vehicle 02 orientation, correct character seating, and Zainab's rear seat facing forward in the same direction as the front seats. Shot 7D was checked and approved as Tunde's missed-call reaction insert in the front passenger seat.

All three replacement shots are approved. The original exterior shots 7A, 7E and 7F remain approved and unchanged.
