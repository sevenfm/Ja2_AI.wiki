[← Home](Home)

# 8. Fixes and features by AI

This section documents bug investigations, technical fixes, and features implemented with AI assistance for **Jagged Alliance 2 1.13 +AI**, including root-cause analyses and architectural details.

---

## Topics

### 1. [[Door Interrupt Fixes (r3319)|Door-Interrupt-Fixes]]
Comprehensive fix for broken door-opening interrupts across Turn-Based Classic (OIS), Improved Interrupt System (IIS), and Real-Time modes (`commit f9145b7`, legacy tag `// door_interrupt:`):
* **Root causes resolved:**
  * `StandardInterruptConditionsMet()` unconditionally failing during `AllTeamsLookForAll(TRUE)` due to missing `SIGHT_INTERRUPT` flag and `gusSelectedSoldier` / `SOLDIER_UNDERAICONTROL` filtering — completely disabling interrupts on `SIDE_OPEN_DOOR` and ignoring teammates on frontal door opens.
  * Premature single-soldier `HandleSight()` (`Soldier Ani.cpp` `case 495:`) and `HandleFlashLights()` (`Handle Doors.cpp`) resolving interrupts/combat for the opener alone before `AllTeamsLookForAll(TRUE)`.
  * Premature `OurNoise(..., NOISE_CREAKING)` firing before `SwapStructureForPartner()` and `InitOpplistForDoorOpening()`, plus `SIGHTINTERRUPT` / `SIGHT_INTERRUPT` typo and `SIDE_OPEN_DOOR` X-ray LOS bug in `HearNoise()`.
  * Legacy `HandleBestSightingPositionInTurnbased()` LIFO push-order reversal, 6-soldier cap, flat-list blind spots, AI `SOLDIER_UNDERAICONTROL` leak, tie-breaking bias, and missing IIS gating.
  * IIS `DeductPoints()` running before post-door LOS updates and ignoring newly-exposed teammates.
* **Implementation:** Encapsulated post-door-open orchestration, pair-aware turn-based sighting interrupt resolution, and deferred IIS door-open AP registration inside `CDoorInterruptHandler` (`Tactical/DoorInterruptHandler.h` & `.cpp`), with minimal C++03 hooks in legacy tactical files.
* **Go to article:** [[1. Door Interrupt Fixes (r3319) →|Door-Interrupt-Fixes]]

---

[← Previous section: 7. Разработка и модификация игры](Разработка-и-модификация-игры) | [Home](Home)
