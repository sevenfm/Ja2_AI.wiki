[← 8. Разработка (Back to Development)](Разработка) | [На главную (Home)](Home)

# 1. Door Interrupt Fixes (r3320)

* **Commit:** `f9145b7` (`r3320 - door interrupt fixes (by Gemini)`)
* **Author:** Gemini (AI-assisted analysis & implementation)
* **Legacy Edit Tag:** `// door_interrupt:`
* **Scope:** Turn-Based Classic Interrupts (OIS), Improved Interrupt System (IIS), Real-Time / Non-Combat, Door Noise (`NOISE_CREAKING`), and Flashlights.

---

## 1. Problem Overview

When a soldier opened a door and newly established Line of Sight (LOS) between a defending enemy behind the door and members of the opening team, interrupts behaved incorrectly in multiple scenarios:

1. **`SIDE_OPEN_DOOR` (diagonal/side door opening) in Turn-Based Combat:** When a soldier opened a door from behind an adjacent wall tile while teammates stood near the doorway in direct LOS of enemies inside the room, **no interrupt ever occurred** — neither under Classic Interrupts (OIS) nor under the Improved Interrupt System (IIS). Defenders inside the room had zero chance to react to exposed teammates.
2. **Direct (frontal) door opening in Turn-Based Combat:** Interrupts were evaluated **solely** for the soldier who opened the door (`pSoldier`). Teammates who also became visible (or who were covering the doorway on overwatch) were completely ignored.
3. **Direct (frontal) door opening in Real-Time / Non-Combat:** Combat was initiated prematurely based only on the opener vs. enemies who saw the opener, ignoring teammates standing near the door.
4. **Door creaking noise (`NOISE_CREAKING`):** Door-opening noise fired *before* the door structure physically opened and *before* door-opening opplist state was initialized, disabling the door-noise interrupt bonus and breaking LOS checks during noise handling.

---

## 2. Root Cause Analysis

Both normal door opening and `SIDE_OPEN_DOOR` (`Tactical/Handle UI.cpp`, `gGameExternalOptions.fSideOpenDoor`) execute animation keyframe `case 495:` in `Tactical/Soldier Ani.cpp`.

The original JA2 engine actually contained a multi-soldier door interrupt pipeline (`InitOpplistForDoorOpening()` -> `AllTeamsLookForAll(TRUE)` -> `HandleBestSightingPositionInTurnbased()` / `HandleBestSightingPositionInRealtime()`), using `gubInterruptProvoker` to identify the door opener. However, **seven interlocking bugs** broke this pipeline:

### Bug 1: `StandardInterruptConditionsMet()` unconditionally failed during `AllTeamsLookForAll(TRUE)` in Turn-Based Combat
* `AllTeamsLookForAll(TRUE)` (`Tactical/opplist.cpp`) iterates over all active soldiers and calls `HandleSight(pSoldier, SIGHT_LOOK)` — deliberately omitting `SIGHT_INTERRUPT` (`0x8`) so `HandleSight` does not invoke `ResolveInterruptsVs()` prematurely.
* Inside `HandleSight()`, `gubSightFlags = ubSightFlags;` overwrote `gubSightFlags` with `SIGHT_LOOK` (`0x1`).
* When `ManSeesMan()` called `StandardInterruptConditionsMet()`, the guard at the top of `StandardInterruptConditionsMet()` (`Tactical/TeamTurns.cpp`):
  ```cpp
  if ( (gTacticalStatus.uiFlags & TURNBASED) && (gTacticalStatus.uiFlags & INCOMBAT) && !(gubSightFlags & SIGHT_INTERRUPT) )
  {
      return FALSE;
  }
  ```
  unconditionally returned `FALSE` for every soldier pair. As a result, `gubBestToMakeSighting[]` remained empty and `HandleBestSightingPositionInTurnbased()` **never fired**.

### Bug 2: `StandardInterruptConditionsMet()` rejected interrupts involving any teammate of the opener
* Even without Bug 1, `StandardInterruptConditionsMet()` (`Tactical/TeamTurns.cpp`) restricted non-active soldiers to interrupting only `gusSelectedSoldier` (on player turns) or a soldier with `SOLDIER_UNDERAICONTROL` (on AI turns):
  * An enemy spotting a player teammate (`ubOpponentID != gusSelectedSoldier`) returned `FALSE`.
  * A player merc spotting an AI teammate (without `SOLDIER_UNDERAICONTROL`) returned `FALSE`.
  * An active-team teammate spotting a defender (not under AI control) also returned `FALSE`, preventing teammates from contesting interrupt points.
* While `TeamTurns.cpp` exempted `gubBestToMakeSightingSize == BEST_SIGHTING_ARRAY_SIZE_ALL_TEAMS_LOOK_FOR_ALL` from the active-team check earlier in the function, it lacked that exemption for the `gusSelectedSoldier` / `SOLDIER_UNDERAICONTROL` filter.

### Bug 3: Premature single-soldier `HandleSight()` and `HandleFlashLights()` before `AllTeamsLookForAll(TRUE)`
* In `Tactical/Soldier Ani.cpp` (`case 495:`), `HandleSight(pSoldier, SIGHT_LOOK | SIGHT_RADIO | SIGHT_INTERRUPT)` ran **before** `InitOpplistForDoorOpening()` and `AllTeamsLookForAll(TRUE)`.
  * In **Turn-Based Combat**, this single-soldier call ran `ResolveInterruptsVs(pSoldier, SIGHTINTERRUPT)` for the opener alone (which is why frontal door opening still worked for the opener, while `SIDE_OPEN_DOOR` never interrupted). Worse, if the opener was interrupted here, `ubCurrentTeam` flipped *before* `AllTeamsLookForAll(TRUE)` ran.
  * In **Real-Time**, because `gfDelayResolvingBestSightingDueToDoor` was still `FALSE`, this call immediately invoked `HandleBestSightingPositionInRealtime()` -> `EnterCombatMode()` for the opener alone, ignoring teammates.
* Additionally, `HandleDoorChangeFromGridNo()` (`Tactical/Handle Doors.cpp`) called `pSoldier->HandleFlashLights()`, which triggered `HandleSight(this, SIGHT_LOOK | SIGHT_INTERRUPT)` whenever the opener carried a flashlight — causing the same premature single-soldier interrupt/combat trigger at night.

### Bug 4: Door creaking noise fired too early + flag typo in `HearNoise()`
* `OurNoise(..., NOISE_CREAKING)` had been moved into `HandleDoorsOpenClose()` (`Tactical/Handle Doors.cpp`), executing:
  1. **Before** `SwapStructureForPartner()` swapped the door open (door still blocked LOS during `HearNoise()`), and
  2. **Before** `InitOpplistForDoorOpening()` set `gfDelayResolvingBestSightingDueToDoor = TRUE`.
* As a result, the door-opening noise interrupt bonus block (`if (gfDelayResolvingBestSightingDueToDoor)` in `Tactical/opplist.cpp`) was dead code. That block also contained a constant mismatch bug: `gubSightFlags & SIGHTINTERRUPT` (`1`, equal to `SIGHT_LOOK`) instead of `SIGHT_INTERRUPT` (`8`).

### Bug 5: X-Ray LOS bug in `HearNoise()` when noise spot differs from noise maker
* `HearNoise()` (`Tactical/opplist.cpp`) checked LOS only to `sNoiseSpot` (the door tile for `NOISE_CREAKING`) via `SoldierTo3DLocationLineOfSightTest()`. If visible, it set `bSourceSeen = TRUE` and called `ManSeesMan(pSoldier, MercPtrs[ubNoiseMaker], ...)`.
* With `SIDE_OPEN_DOOR`, once door noise runs after the door opens, a defender can see the doorway (`sNoiseSpot`) while the opener is hidden behind a solid wall — which would falsely reveal the hidden opener through the wall unless LOS to the noise maker himself is verified.

### Bug 6: Latent defects in `HandleBestSightingPositionInTurnbased()`
* **Reversed interrupt priority:** `AddToIntList()` pushes onto a LIFO stack (`LATEST_INTERRUPT_GUY` acts first), but `HandleBestSightingPositionInTurnbased()` pushed `gubBestToMakeSighting[0..ubLoop-1]` in forward order — causing the lowest-scoring interrupter to act first instead of the highest-scoring one.
* **Hard 6-soldier cap:** If 6 opposing soldiers filled `gubBestToMakeSighting[0..5]`, the loop never found `NOBODY` or an active-team member, leaving `fOk = FALSE` and silently dropping the interrupt.
* **Flat list without pair awareness:** A high-scoring active-team soldier spotting Enemy A could suppress an interrupt from an **unseen** Enemy B in a dark corner.
* **Team-order tie bias & missing `fRandomInterrupts`:** Because `MercSlots[]` iterates player mercs before enemies, ties on an AI turn favored the player instead of the active team, and `gGameExternalOptions.fRandomInterrupts` was ignored.
* **AI control flag leak:** On AI turns, if a teammate (not the active AI soldier holding `SOLDIER_UNDERAICONTROL`) was chosen as the interrupted soldier, `SOLDIER_UNDERAICONTROL` was never cleared from the active AI opener.
* **Missing IIS guard:** `HandleBestSightingPositionInTurnbased()` did not check `gGameOptions.fImprovedInterruptSystem` / `fAllowInstantInterruptsOnSight`.

### Bug 7: IIS (`fImprovedInterruptSystem`) ordering & teammate blindness + Real-Time sneak leak
* In `HandleOpenableStruct()`, `DeductPoints(pSoldier, sAPCost, sBPCost)` ran **before** `AllTeamsLookForAll()` updated `bOppList`. On a silent frontal open (`ubDoorOpeningNoise == 0`), defenders did not yet have `SEEN_CURRENTLY` or `HEARD_THIS_TURN`, registering 0 AP.
* IIS AP registration (`Tactical/Points.cpp`) and `ResolvePendingInterrupt()` (`Tactical/Soldier Control.cpp`) checked only `pSoldier` (the opener), ignoring teammates exposed by `SIDE_OPEN_DOOR`.
* In `HandleBestSightingPositionInRealtime()` (`Tactical/opplist.cpp`), the early `return` for `TOPTION_ALLOW_REAL_TIME_SNEAK` skipped resetting `bInterruptDuelPts = NO_INTERRUPT` on `gubBestToMakeSighting[0]`.

---

## 3. Technical Implementation

Following the repository's `CODING_GUIDELINES.md` (isolate new logic into a dedicated C++14 class; keep legacy edits minimal, strict ISO C++03, and tagged with `// door_interrupt:`), all new orchestration and resolution logic is encapsulated in `CDoorInterruptHandler`.

### 3.1 New Module: `CDoorInterruptHandler`
* **Files:** `Tactical/DoorInterruptHandler.h`, `Tactical/DoorInterruptHandler.cpp` (registered in `Tactical_VS2022.vcxproj`, `Tactical_VS2013.vcxproj`, and `Tactical_VS2013.vcxproj.filters`).
* **State Safety:** Uses an internal `ScopedDoorOpenGuard` RAII helper so transient sighting collections and deferred AP state are strictly scoped to the synchronous door-opening / `AllTeamsLookForAll` call stack and always cleared on exit (no cross-frame or savegame state).

#### Post-Door-Open Pipeline (`CDoorInterruptHandler::HandlePostDoorOpen`)
Called from `Tactical/Soldier Ani.cpp` (`case 495:`) immediately after `SoldierHandleInteractiveObject(pSoldier)` succeeds:
1. Calls `InitOpplistForDoorOpening()` (sets `gubBestToMakeSightingSize = 6`, `gfDelayResolvingBestSightingDueToDoor = TRUE`, clears sight arrays, and begins pair collection).
2. If `pOpener->ubDoorOpeningNoise > 0`, emits `MakeNoise(..., NOISE_CREAKING)` **after** the door is open and `gfDelayResolvingBestSightingDueToDoor` is `TRUE`.
3. Sets `gubInterruptProvoker = pOpener->ubID` and calls `AllTeamsLookForAll(TRUE)` — evaluating LOS, radioing sightings, and resolving interrupts for **all** soldiers across all teams together.
4. If `gGameOptions.fImprovedInterruptSystem` is enabled and the turn has not already changed, invokes `HandleIISDoorOpenInterrupts(pOpener, sDoorAPCost)`.
5. Calls `HandleSystemNewAISituation(pOpener, TRUE)`.

#### Pair-Aware Turn-Based Resolution (`CDoorInterruptHandler::ResolveTurnbasedSightingInterrupts`)
Replaces `HandleBestSightingPositionInTurnbased()` at the end of `AllTeamsLookForAll(TRUE)`:
1. During `AllTeamsLookForAll(TRUE)` (and `HearNoise()` for door-opening noise bonuses), every passing `(ubSighterID, ubTargetID, bDuelPts)` pair is recorded via `RecordSightingDuel()` (retaining the maximum points per pair so door-noise bonuses upgrade base points).
2. Gated on `!gGameOptions.fImprovedInterruptSystem || gGameExternalOptions.fAllowInstantInterruptsOnSight`.
3. For each unique opposing-team sighter `E` who newly spotted at least one active-team soldier:
   * Takes `E`'s highest duel points among newly-spotted active-team targets.
   * Finds the best active-team soldier `F` who newly spotted `E` (from recorded duels). If none newly spotted `E`, checks whether any of `E`'s newly-spotted targets *already* had `bOppList[E] == SEEN_CURRENTLY` and meets interrupt/AP requirements (so `E` does not falsely receive an unseen-ambush auto-interrupt against someone already watching `E`).
   * If no active-team soldier sees `E` -> `E` wins an automatic interrupt.
   * Otherwise -> calls `InterruptDuel(E, F)` (preserving active-team tie-breaking and `fRandomInterrupts` support).
4. Sorts all winning interrupters **ascending by duel margin** so the highest-margin interrupter is pushed **last** onto the LIFO interrupt stack and acts **first** (matching `ResolveInterruptsVs()`).
5. Selects the interrupted active-team soldier cleanly:
   * On AI turns: locates the AI soldier with `SOLDIER_UNDERAICONTROL`, clears that flag, and passes them to `AddToIntList(..., FALSE, TRUE)`.
   * On Player turns: uses `gubInterruptProvoker` (falling back to `gusSelectedSoldier`).
6. Pushes winning interrupters via `AddToIntList(..., TRUE, TRUE)` (resetting `ubInterruptCounter` under IIS and checking `gubOutOfTurnPersons == 1`), calls `DoneAddingToIntList()`, and resets `bInterruptDuelPts = NO_INTERRUPT` for all soldiers.

#### Deferred IIS Door-Open Interrupts (`HandleIISDoorOpenInterrupts`)
* When `fDoor && fHandleDoor && gGameOptions.fImprovedInterruptSystem`, `HandleOpenableStruct()` calls `DeductPoints(pSoldier, sAPCost, sBPCost, DISABLED_INTERRUPT)` and stores `sAPCost` via `CDoorInterruptHandler::SetPendingDoorAPCost()`.
* During `AllTeamsLookForAll(TRUE)`, `ManSeesMan()` calls `RecordIISExposedSighting(pSoldier->ubID, pOpponent->ubID)` whenever an opposing soldier newly spots an active-team soldier.
* After `AllTeamsLookForAll(TRUE)` completes, `HandleIISDoorOpenInterrupts()` iterates over valid opposing soldiers:
  * Selects `pOpener` if visible (or heard with LOS), otherwise selects the closest newly-exposed teammate of `pOpener` (handling `SIDE_OPEN_DOOR`).
  * Computes registered points (`CalcIISPointsRegistered()`, matching `Tactical/Points.cpp` with signed clamping to prevent underflow) and increments `pOpponent->aiData.ubInterruptCounter[pExposedTarget->ubID]`.
  * Evaluates `CalcIISReactionTime()` (matching `ResolvePendingInterrupt()`). If the threshold is reached, initiates an interrupt against `pOpener`, applies `fAllowCollectiveInterrupts` if enabled, resets counters, and calls `DoneAddingToIntList()`.

### 3.2 Legacy File Hooks (`// door_interrupt:`)
* **`Tactical/Soldier Ani.cpp`:** Replaced premature `HandleSight` + inline door sight sequence in `case 495:` with `CDoorInterruptHandler::HandlePostDoorOpen(pSoldier)`.
* **`Tactical/Handle Doors.cpp`:**
  * Removed premature `OurNoise(..., NOISE_CREAKING)` from `HandleDoorsOpenClose()`.
  * Changed `pSoldier->HandleFlashLights()` to `pSoldier->HandleFlashLights(FALSE)` in `HandleDoorChangeFromGridNo()`.
  * Deferred IIS interrupt check in `HandleOpenableStruct()` via `DISABLED_INTERRUPT` + `SetPendingDoorAPCost()`.
* **`Tactical/Soldier Control.h` & `Tactical/Soldier Control.cpp`:**
  * Added optional `BOOLEAN fUpdateSight = TRUE` parameter to `SOLDIERTYPE::HandleFlashLights()`.
  * Emitted `MakeNoise(..., NOISE_CREAKING)` using `sEndDoorOpenCodeData` after AI auto-closing a door (`bEndDoorOpenCode == 2`).
* **`Tactical/TeamTurns.cpp` (`StandardInterruptConditionsMet`):**
  * Exempted `gubBestToMakeSightingSize == BEST_SIGHTING_ARRAY_SIZE_ALL_TEAMS_LOOK_FOR_ALL` from both the `!(gubSightFlags & SIGHT_INTERRUPT)` check and the `gusSelectedSoldier` / `SOLDIER_UNDERAICONTROL` filter (while preserving the active-team check).
* **`Tactical/opplist.cpp`:**
  * Wired `InitOpplistForDoorOpening()`, `AllTeamsLookForAll()`, and `ManSeesMan()` into `CDoorInterruptHandler`.
  * Fixed `HearNoise()` X-ray LOS: when `ubNoiseMaker < TOTAL_SOLDIERS && sNoiseSpot != Menptr[ubNoiseMaker].sGridNo`, requires `SoldierToSoldierLineOfSightTest()` to `MercPtrs[ubNoiseMaker]` before setting `bSourceSeen = TRUE`. (Conservative behavior: enemies facing away from a noisy `SIDE_OPEN_DOOR` do not turn their head to search for teammates.)
  * Fixed `SIGHTINTERRUPT` -> `SIGHT_INTERRUPT` / IIS gating in `HearNoise()` and recorded door-noise bonuses in `CDoorInterruptHandler`.
  * Reset `bInterruptDuelPts = NO_INTERRUPT` before the early `return` in `HandleBestSightingPositionInRealtime()` real-time sneak mode.

---

## 4. Behavior Summary (Before vs. After)

| Mode & Scenario | Before Fix | After Fix |
|---|---|---|
| **TB Classic — `SIDE_OPEN_DOOR` (teammates exposed)** | Never interrupts (`AllTeamsLookForAll` blocked by Bugs 1 & 2) | Defender interrupts if winning `InterruptDuel` vs. best active-team sighter (or auto-interrupts if unseen); opener behind wall is never X-ray spotted |
| **TB Classic — Frontal door open (opener + teammates)** | Only opener checked; teammates ignored; reversed stack order if TB handler ran | Opener and all teammates evaluated together; pair-aware duels; highest-margin interrupter acts first; active team wins ties |
| **TB IIS (`fAllowInstantInterruptsOnSight = TRUE`)** | Only opener checked; `SIDE_OPEN_DOOR` never interrupts | Pair-aware instant sight interrupts + deferred IIS AP registration for opener and newly-exposed teammates |
| **TB IIS (`fAllowInstantInterruptsOnSight = FALSE`)** | Silent frontal open registered 0 AP; `SIDE_OPEN_DOOR` ignored teammates | Door APs registered *after* LOS updates against opener or closest newly-exposed teammate (triggering immediate interrupt if reaction time is reached, or priming counter for next action) |
| **Real-Time — Frontal door open** | Entered combat prematurely on opener alone | Opener, teammates, and enemies evaluated together before entering combat |
| **Real-Time — `SIDE_OPEN_DOOR`** | Worked for teammates, but without post-open door noise and with RT-sneak duel-pts leak | Evaluates all teams cleanly with post-open door noise and no X-ray or RT-sneak leak |

---

[← 8. Разработка (Back to Development)](Разработка) | [На главную (Home)](Home)
