# THE LAST SENTINELS
## Episode 1 Audio Assembly and Continuity Audit

**Episode:** The Last Radio Call  
**Audit version:** 1.4  
**Audit date:** 31 December 2026 (updated after final-mix plan V2 was created)  
**Controlling screenplay:** Complete Screenplay V1.14  
**Status:** All 11 scene read-throughs and the episode-wide timed read-through are user-approved. The episode master is present in the repository. User reports total playback duration of 15:18; container duration has not been independently parsed.

## 1. Purpose and scope

This audit consolidates the approved scene read-through records, identifies source-version mismatches, checks the episode chronology and radio-evidence sequence, and defines the safe assembly order.

The existing recordings are timed read-throughs, not final episode voice tracks. They must remain separate from any later final dialogue, sound-design and music mix.

## 2. Scene audio inventory

| Scene | Approved audio assets | Existing complete scene export | Screenplay alignment |
|---|---|---|---|
| 1 — Before the Briefing | Four V01 MP3 chunks, all user-approved | `E01_S01_COMPLETE_READTHROUGH_V01.MOV`, 01:28; user confirmed continuous playback | **No confirmed Chunk 02 mismatch.** On 31 December 2026, the user re-checked the approved V01 audio and confirmed Chunk 02 is solid, including Zainab's V1.14 clarification that the second entry shows a different channel and its timestamp is from the previous night. No pickup or regeneration is required. Preserve the original V01 MP3 and assembled MOV. On 31 December 2026, the user confirmed that Chunk 01 contains all eight dialogue lines from V1.14. Together with the user's earlier confirmation of Chunk 02 and the exact dialogue records for Chunks 03–04, Scene 1 is confirmed against V1.14 for dialogue coverage and wording. Preserve all approved V01 assets; no pickup is required. |
| 2 — The Incoming Call | Four V01 MP3 chunks, all user-approved | `E01_S02_COMPLETE_READTHROUGH_V01.MOV`, 01:28 | **Confirmed against V1.14.** User confirmed Chunk 01 contains all six opening dialogue turns and Chunk 02 contains all three radio-playback dialogue turns exactly as written in V1.14. Chunks 03–04 documented dialogue matches V1.14. Preserve all four approved V01 chunks and the assembled MOV; no pickup or regeneration is required. |
| 3 — Two Different Accounts | Two original V01 MP3 chunks, targeted pickup MP3, revised Chunk 01 V02 MOV and revised complete Scene 3 V02 MOV; user-approved | `E01_S03_COMPLETE_READTHROUGH_V02.MOV` (revised export; 84.010 sec). Original V01 MOV preserved. | **V1.14 correction integrated and user-approved.** The user confirmed that the corrected Chukwudi line was integrated into `E01_S03_READTHROUGH_CHUNK_01_V02.MOV` and the complete `E01_S03_COMPLETE_READTHROUGH_V02.MOV`. Both revised MOV files are present in the expected GitHub folders and were reviewed and approved by the user on 31 December 2026. GitHub sizes: Chunk 01 MOV 1,925,076 bytes (41.913 sec); complete Scene 3 MOV 3,261,498 bytes (84.010 sec). Both MOV files were retrieved from GitHub and their `ftyp`, `mdat`, `moov` and `mvhd` container/duration metadata parsed successfully. Preserve all original V01 files and the pickup MP3 unchanged. |
| 4 — What We Know | Two approved V01 MP3 chunks; 40.36 + 46.03 sec | `E01_S04_COMPLETE_READTHROUGH_V01.MOV`, 3,349,344 bytes; user-approved | Scene export exists and is approved. Source-chunk sum is 86.39 sec; MOV header duration not independently recorded. |
| 5 — The Commander's Decision | Two approved V01 MP3 chunks; 45.79 + 38.84 sec | `E01_S05_COMPLETE_READTHROUGH_V01.MOV`, 84.684 sec; user-approved | Complete scene export duration verified. |
| 6 — Ready to Move | One approved V01 MP3 chunk; 49.084 sec | Use the approved MP3 directly; no separate scene export needed | Full-scene single chunk; no joining required. |
| 7 — The Road to Kordai | Three approved V01 MP3 chunks; 28.369 + 20.114 + 17.789 sec | `E01_S07_COMPLETE_READTHROUGH_V01.MOV`, 2,750,111 bytes; 66.340 sec; user-approved | Complete scene export uploaded, verified and approved. |
| 8 — Forward Base | Two approved V01 MP3 chunks; 52.846 + 50.756 sec | `E01_S08_COMPLETE_READTHROUGH_V01.MOV`, 3,833,744 bytes; 103.654 sec; user-approved | Complete scene export uploaded, verified and approved. |
| 9 — The Last Known Point | Two approved V01 MP3 chunks; 33.149 + 64.836 sec | `E01_S09_COMPLETE_READTHROUGH_V01.MOV`, 3,693,373 bytes; 98.035 sec; user-approved | Complete scene export uploaded, verified and approved. |
| 10 — A Voice in the Static | One approved V01 MP3 chunk; 55.249 sec | Use the approved MP3 directly; no separate scene export needed | Full-scene single chunk. User explicitly agreed to skip a redundant MOV/MP4 export. |
| 11 — The Call That Should Not Exist | Two approved V01 MP3 chunks; 48.117551 + 67.317551 sec | `E01_S11_COMPLETE_READTHROUGH_V01.MOV`, 4,197,947 bytes; user-approved | Complete scene export uploaded and repository object confirmed. MOV header duration not independently confirmed; source-audio sum 115.435102 sec. |

**Important distinction:** User approval of an audio take confirms the listening review. It does not by itself certify that an older take matches the current V1.14 screenplay. Existing files must be preserved; corrections must use new versioned takes.

## 3. Assembly readiness

### Cleared against the current screenplay
Scenes 1–11 have approved dialogue read-throughs and are cleared against Complete Screenplay V1.14 for dialogue coverage and wording. Scene 3's V1.14 correction is integrated into the user-approved revised exports. Scenes 4–11 are recorded against V1.14 in their scene documentation.

### No outstanding dialogue pickups
No scene currently requires a dialogue pickup or regeneration for V1.14 alignment. Preserve all approved originals and revised versions.

### Assembly notes
- **Scene 1:** Chunk 02 was re-checked by the user and confirmed solid, including Zainab's V1.14 timestamp clarification. No pickup is required. Chunk 03 and Chunk 04 dialogue are textually aligned with V1.14 based on their READMEs. Chunk 01's eight lines were confirmed by the user on 31 December 2026. Along with Chunk 02's listening confirmation and the exact README dialogue for Chunks 03–04, Scene 1 is confirmed against V1.14 for dialogue coverage and wording.
- **Scene 2:** The user confirmed Chunk 01 contains all six opening V1.14 dialogue turns and Chunk 02 contains all three radio-playback dialogue turns exactly as written. Chunks 03–04 have exact documented dialogue matching V1.14. Scene 2 is cleared against V1.14 for dialogue coverage and wording. Preserve all approved V01 takes; no pickup or regeneration is required.
- **Scene 3:** The V1.14 comparison identified one wording difference in Chunk 01. The targeted Chukwudi pickup was generated, uploaded and user-approved. The user subsequently confirmed that it was integrated into revised Chunk 01 and complete Scene 3 MOV exports, both uploaded, reviewed and approved on 31 December 2026. Preserve the original V01 files and pickup MP3 unchanged. The revised MOV duration/container metadata is verified.

## 4. Chronology and continuity checks

The V1.3 continuity review file is stale because it identifies Complete Screenplay V1.4 as its source. The following current V1.14 references should control the audio and edit:

1. **Day One, 13:20:** Unity Relief Convoy V-D/17 departs Kordai.
2. **Day One, 15:35:** Last routine check-in recorded at Dabira Junction.
3. **Day One, 18:42:** Route-verification transmission received by the regional station. It is a separate event from every later recording.
4. **Day Two, 06:00:** Scheduled convoy check-in missed.
5. **Day Two, 06:20:** Regional Command alerts SSOG.
6. **Day Two, 06:45–07:30:** Scenes 1–6 cover the briefing, evidence review, authority decision and preparation to move. Preserve the scene-specific times in V1.14.
7. **Day Two, 07:30–13:30:** Scene 7, Nambara to Kordai.
8. **Day Two, 13:30–14:15:** Scene 8, Kordai Forward Operations Base.
9. **Day Two, 14:20–16:20:** Travel to Dabira.
10. **Day Two, 16:20–16:50:** Scene 9, Dabira Junction assessment. The separate warning file is received by Kordai at 16:38 and forwarded to the team at approximately 16:50. The original recording timestamp and source remain unknown.
11. **Day Two, 16:50–17:05:** Scene 10 continues immediately from the static at the end of Scene 9. Do not replay the warning.
12. **Day Two, 17:05–19:05:** Scene 11 return journey and arrival at Kordai. The live transmission occurs at 18:22 while the team is still returning.
13. **Day Two, 19:18:** A separate brief signal is received at Kordai. It contains no intelligible words and has no voice identification.

### Radio evidence must remain four separate events

1. **18:42 Day One route-verification recording:** The original convoy transmission and unidentified second voice.
2. **Undated Dabira warning file:** Kordai receipt at 16:38 Day Two; team receives it around 16:50. Do not present receipt time as recording time.
3. **18:22 Day Two live transmission:** Received independently by Vehicle 01 and Vehicle 02. The call sign and assigned channel do not authenticate the sender or prove location.
4. **19:18 Day Two brief signal:** No intelligible speech. Do not invent a line for the signal.

At Kordai, preserve and compare both vehicle recordings with the original base reception file before enhancement or export. Preserve original files, reception logs and transfer history.

## 5. Continuity safeguards for the edit

- Keep the six Sentinels loyal to one another. Do not create suspicion between team members.
- Vehicle 01 leads: Chukwudi drives, Ibrahim sits front passenger, Musa sits rear.
- Vehicle 02 follows: Tamuno drives, Tunde sits front passenger, Zainab sits rear.
- Dabira Junction is the last recorded position in the movement record, not proof that the convoy stopped there or disappeared there.
- Keep the amended route branch distinct from the narrow secondary road at Dabira.
- The unidentified caller is not confirmed as a genuine convoy member. Do not reveal identity or location.
- The 19:18 signal has no intelligible dialogue.
- Keep clean read-through dialogue separate from radio processing, sound effects, ambience and music.
- Do not add scene headings, narration or stage directions to the dialogue read-through.
- Use the approved character voice IDs. Do not infer the Communications Operator's ElevenLabs ID from the role name; the user-approved render is accepted, but its exact ID remains undocumented.

## 6. Recommended assembly sequence

1. Scene 1 and Scene 2 V1.14 dialogue checks are complete. Scene 3's V1.14 correction has been integrated into revised Chunk 01 and complete-scene MOV exports, both user-reviewed and approved. The revised MOV duration/container metadata is verified; complete the outstanding Scene 11 technical checks before labelling an episode-wide file as current-script aligned.
2. Scene 11 Chunk 01 and Chunk 02 technical verification is complete. Preserve the verified original MP3s and use the recorded durations for assembly.
3. Assemble the approved chunks into scene-level continuous read-through exports for Scenes 6–11, preserving the existing chunk files.
4. Record exact scene export durations and verify uninterrupted playback.
5. Place scene exports in screenplay order, Scenes 1–11, with no added transitions that change the timing or imply missing story events.
6. Export a clearly labelled **Episode 1 Complete Timed Read-Through V01** only after the V1.14 alignment issues are resolved.
7. Review the full episode for dialogue accuracy, repeated or missing lines, speaker transitions, timing, and continuity.
8. Keep this timed read-through separate from the later final episode sound mix.

## 7. Episode-wide timed read-through

**Master file:** `E01_COMPLETE_TIMED_READTHROUGH_V01.MOV`  
**Repository path:** `07_Voice_and_Audio/Read_Throughs/Season_01/Episode_01/E01_COMPLETE_TIMED_READTHROUGH_V01.MOV`  
**GitHub file size:** 20,145,007 bytes  
**Git blob SHA:** `e4a3f39ada1c4240c3f6da9a37b3b9621cf8de75`  
**User-reported playback duration:** 15:18  
**Upload status:** Present in the Episode 1 root folder and confirmed through the GitHub directory listing on 31 December 2026.  
**Technical duration verification:** MOV header duration has not been independently parsed. The 15:18 duration is recorded as user-reported, not as an independently measured metadata value.  
**Review status:** User explicitly confirmed full-episode review and approval on 31 December 2026. This records the user's listening approval; it does not claim an independent audio-content inspection by the assistant.

## 8. Current audit decision

**Episode 1 scene read-through production:** All eleven scenes have user-approved dialogue recordings.  
**V1.14 dialogue alignment:** Cleared for all eleven scenes; no pickups currently required.  
**Scene-level masters:** Complete exports exist for Scenes 1–5 and 7–9, plus Scene 11. Scenes 6 and 10 are single-chunk scenes and are represented directly by their approved MP3s in the episode assembly.  
**Episode-wide timed read-through:** Uploaded, repository presence and blob SHA confirmed, and user-approved after listening on 31 December 2026. User-reported playback duration: 15:18. MOV header duration has not been independently parsed.  
**Final audio mix:** Planning document V2 created and verified: [Episode 1 Final Audio Mix Plan V2](../../../../Final_Mixes/Season_01/Episode_01/EPISODE_01_FINAL_AUDIO_MIX_PLAN_V2.md). V1 is preserved unchanged for version history. Stage A is underway. Three Scene 1 candidates (kettle, footsteps and vehicle pass-by) have been listened to, but the pass-by is excluded from Scene 1. The kettle source and 36-second working edit are approved; a shorter placement excerpt remains pending. Footsteps are approved for listening, with final suitability and level still pending. A vehicle engine-start candidate is approved for listening but has not yet been imported; its exact source URL and filename still need to be recorded. No sound effects have been finally placed in the mix, no music has been approved, and no mix export has been created.  
**Next production action:** Import the approved Scene 1 engine-start candidate into a separate CapCut audio track. Preserve the approved timed read-through unchanged as the reference master.

---
End of Episode 1 Audio Assembly and Continuity Audit V1.4.
