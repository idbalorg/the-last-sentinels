# THE LAST SENTINELS
## Episode One: The Last Radio Call
### AI Production Asset Plan V1.0

**Purpose:** Map the approved storyboard to reusable visual references and identify the minimum still-image and video assets required before production.

**Production rule:** Do not generate one video for every storyboard shot. Reuse approved references, still images, camera moves in editing and a small number of short motion clips.

## 1. Approved reusable references

Location references are stored in `04_Storyboard/Location_References/`.

| ID | Reference file | Main use |
|---|---|---|
| L01 | `SSOG_COMMON_ROOM_MASTER_REFERENCE.jpeg` | Scene 1 |
| L02 | `SSOG_OPERATIONS_ROOM_MASTER_REFERENCE.jpeg` | Scenes 2–5 |
| L03 | `SSOG_EQUIPMENT_ROOM_MASTER_REFERENCE.jpeg` | Scene 6 |
| L04 | `KORDAI_FORWARD_OPERATIONS_BASE_MASTER_REFERENCE.jpeg` | Scenes 8 and 11 |
| L05 | `DABIRA_JUNCTION_MASTER_REFERENCE.jpeg` | Scenes 9 and 10 |
| V01 | `SDF_TRANSPORT_VEHICLE_01_MASTER_REFERENCE.jpeg` | Vehicle convoy, road and interior coverage |
| V02 | `SDF_TRANSPORT_VEHICLE_02_MASTER_REFERENCE.jpeg` | Vehicle convoy, road and interior coverage |

The six approved principal character master references remain the identity sources for Ibrahim, Chukwudi, Zainab, Tunde, Musa and Tamuno. Always attach the relevant character reference images when generating a shot containing them.

## 2. Scene-to-reference map

| Scene | Location reference | Character references | Main reusable visual assets |
|---|---|---|---|
| 01 Before the Briefing | L01 | All six | Common-room master; routine-action inserts; communications-log insert; team reaction |
| 02 The Incoming Call | L02 | All six; Duty Officer | Communications console; incoming-call insert; team listening coverage |
| 03 Two Different Accounts | L02 | All six | Audio playback device; movement-record insert; evidence comparison coverage |
| 04 What We Know | L02 | All six | Full-team briefing composition; route-map insert; manifest insert |
| 05 The Commander's Decision | L02 | Ibrahim, Chukwudi, Zainab, Tamuno; Regional Command voice only | Ibrahim close-up; written-authority insert; team response |
| 06 Ready to Move | L03 and vehicle area | All six | Equipment-room master; equipment detail inserts; V01/V02 loading and departure |
| 07 The Road to Kordai | Aderian highway; vehicle interiors | All six | Highway plate; V01/V02 road view; two consistent vehicle-interior setups |
| 08 Forward Base | L04 | All six; Captain Adebisi; local patrol leader | Base exterior; briefing-space coverage; patrol briefing |
| 09 The Last Known Point | L05 | Ibrahim, Chukwudi, Zainab, Tamuno; patrol leader; civilian vendor | Junction master; vendor shelter coverage; patrol briefing; device/file arrival insert |
| 10 A Voice in the Static | L05 | Ibrahim, Chukwudi, Zainab, Tamuno | Audio-file playback insert; listening reactions; vehicles departing |
| 11 The Call That Should Not Exist | V01/V02 interiors and L04 | All six; communications operator | Return-road vehicle coverage; live-radio insert; base arrival; final signal reaction |

## 3. Production approach by scene

| Scene | Preferred approach | Motion generation priority |
|---|---|---|
| 01 | 4–5 stills plus edit moves | One short Duty Officer entrance/reaction clip only if needed |
| 02 | 3–4 stills and audio-led editing | Incoming-call activation |
| 03 | Evidence inserts and listening stills | No dedicated video required initially |
| 04 | Briefing master and close-up stills | No dedicated video required initially |
| 05 | Ibrahim close-up, authority insert and team stills | Optional short authority/contact moment |
| 06 | Equipment and vehicle stills | One short vehicle departure clip |
| 07 | Reusable road plate, vehicle stills and separately recorded dialogue | One short travelling-vehicle clip |
| 08 | Base exterior and briefing stills | Optional vehicle arrival clip |
| 09 | Junction master, patrol/vendor coverage and evidence inserts | Optional restrained vehicle arrival clip |
| 10 | Playback insert and reaction stills | No dedicated video required initially |
| 11 | Vehicle interior, radio insert and base stills | One short live-radio reaction or vehicle arrival clip |

## 4. First production test: Scene One

Generate and review Scene One before creating assets for the remaining scenes.

| Asset ID | Visual asset | Reference inputs | Format |
|---|---|---|---|
| S01-A | Wide common-room establishing composition with the six Sentinels naturally occupying the room | L01 + all six character masters | Still |
| S01-B | Routine activity detail: Tunde placing cups / Musa checking kit / Tamuno testing radio / Chukwudi checking schedule | L01 + relevant character masters | Prefer 2–3 stills, not four videos |
| S01-C | Zainab notices the communications-log discrepancy | L01 + Zainab master; Tamuno master if both appear | Still |
| S01-D | Insert of the communications log with one visibly inconsistent entry | L01 visual style | Still insert; add any readable text in editing |
| S01-E | The team's attention shifts as the Duty Officer announces the missed check-in | L01 + all six character masters + Duty Officer reference if available | Still or short clip |

### Scene One generation order

1. Generate S01-A first. Check all six faces, uniforms and the room layout.
2. Approve the composition before generating any close-ups.
3. Generate S01-C and S01-D together as a continuity pair. The log must be a visual clue, not proof of sabotage.
4. Generate S01-B routine details using the approved room and character references.
5. Generate S01-E last, preserving the same room layout and character positions where practical.

### Scene One acceptance checks

- All six Sentinels are recognisable and match their approved master references.
- No character has changed uniform, age or body type.
- The common-room architecture matches L01.
- The communications discrepancy is visible but not explained.
- Tamuno is not visually framed as responsible for the discrepancy.
- No readable AI-generated text is relied upon.
- The images can be edited into a coherent sequence without requiring a separate video for every action.

## 5. Asset naming and storage

Use this structure for generated assets:

`05_AI_Generated_Images/Episode_01/Scene_01_Before_the_Briefing/`

`06_AI_Generated_Videos/Episode_01/Scene_01_Before_the_Briefing/`

Suggested filenames:

- `E01_S01_A_COMMON_ROOM_ESTABLISHING_V01.png`
- `E01_S01_B_ROUTINE_DETAILS_TUNDE_V01.png`
- `E01_S01_B_ROUTINE_DETAILS_MUSA_V01.png`
- `E01_S01_C_ZAINAB_LOG_DISCOVERY_V01.png`
- `E01_S01_D_COMMUNICATIONS_LOG_INSERT_V01.png`
- `E01_S01_E_TEAM_REACTION_V01.png`

Keep rejected generations separate from approved assets. Do not overwrite an approved master reference with a scene-specific variation.

## 6. Production status

| Item | Status |
|---|---|
| Five location reference files uploaded | Complete |
| Two SDF vehicle reference files uploaded | Complete |
| Six principal character master references | Existing approved assets; attach as needed |
| Scene-to-reference mapping | Complete |
| Scene One asset test | Not started |
| Scene One review and approval | Pending |
| Remaining scene asset generation | Pending |

## 7. Production gate

Do not generate the full episode in bulk. Complete the Scene One test first. Review identity consistency, room continuity, image quality and editing usefulness. If the test passes, use the same approach to produce the remaining scenes.

**Version:** V1.0  
**Status:** Working production plan
