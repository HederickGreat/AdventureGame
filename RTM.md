# Requirements Traceability Matrix

## Lesson 01 — Dungeon and Player

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-001 | Room constructor and `Connect` graph | xUnit `RoomTests` and `RoomConnectionTests` | VERIFIED | Three-room dungeon slice |
| AGB-FR-002 | `ShowRoom(player.CurrentRoom)` on move and LOOK | Entrance, Gallery, Archive descriptions; manual LOOK | PARTIAL | Visible-room slice |
| AGB-FR-003 | `Player.TryMove`, GO dispatch | xUnit `PlayerTests` round trip and manual commands | PARTIAL | Closed-door blocking belongs to the full requirement |
| AGB-FR-004 | Missing-neighbor and invalid-direction handling | xUnit accepted/rejected-move tests; manual GO NORTH and GO UP | PARTIAL | Connected-room movement rejection |
| AGB-NFR-001–003 | Interactive console and input guards | xUnit `InputTests` plus manual grammar and EOF scenarios | PARTIAL | Text feedback, case-insensitive input, introductory command set |
| AGB-RULE-003 | Persistent `CurrentRoom` reference | xUnit room-identity and inspection tests; manual move / LOOK | PARTIAL | Persistent location state |
**Evidence (2026-12-06):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and all manual scenarios behaved as expected.

## Lesson 02 — Items, Take, Drop, and Inventory

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-008 | `Room.Items`, `PlaceItem`, `ShowRoom` | Room-collection test; Gallery LOOK | VERIFIED | Several collectible items in one room |
| AGB-FR-009 | `Player.TryTake`, TAKE branch | Transfer and rejection tests; manual TAKE | VERIFIED | Current-room item selection |
| AGB-FR-010 | `Player.Inventory`, `ShowInventory` | Multi-item test; empty and populated INVENTORY | VERIFIED | Multi-item possession and display |
| AGB-FR-011 | `Player.TryDrop`, `Room.PlaceItem`, DROP branch | Drop/retake test; manual route | VERIFIED | Transfer to the current room |
| AGB-RULE-001 | Initial placement and transfer operations | Source/destination membership checks | PARTIAL | Cross-room duplicate setup is not prevented |
| AGB-RULE-002 | `TryTake`, `TryDrop` | Transfer and rejection tests | VERIFIED | Original reference moves between collections |
| AGB-RULE-003 | Persistent room and player collections | Travel/drop/retake tests; manual route | PARTIAL | Item changes persist in this lesson's world |
| AGB-FR-002 | Extended `ShowRoom` | LOOK in the three visible rooms | PARTIAL | Dark-room visibility not implemented |
| AGB-FR-001 | Inherited `Room.Connect` | Room-connection regression tests | VERIFIED | Three interconnected rooms remain |
| AGB-FR-003 | Inherited `TryMove`, GO | Movement regression tests and manual route | PARTIAL | Closed-door blocking not implemented |
| AGB-FR-004 | Inherited `TryMove`, GO | Invalid-direction and absent-exit tests | PARTIAL | Doors and other blockers not modeled |
| AGB-NFR-001 | Console command loop | Manual command scenarios | VERIFIED | Text interface |
| AGB-NFR-002 | `TryTake`, `TryDrop`, console messages | Success and rejection scenarios | PARTIAL | Supported commands give feedback |
| AGB-NFR-003 | Input and target checks, EOF handling | Input tests; malformed-command scenarios | PARTIAL | Supported invalid input handled |

**Evidence (2026-12-07):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through E behaved as expected.

## Lesson 03 — State, Darkness, and the Grue

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-005 | `Room.IsLit` and guarded `ShowRoom` | Dark entry and direct helper inspection | VERIFIED | Visibility without a Lamp is implemented; active illumination is deferred |
| AGB-FR-006 | `Player.ReturnDirection`, Grue phase before domain effects | `GrueCommandTests`, manual retreat and wrong-way GO | PARTIAL | No-Lamp hazard slice implemented; Lamp exceptions and light-loss cases remain |
| AGB-FR-003–004 | Existing `Player.TryMove` with return tracking | Movement test; lit-room failure and retreat scenarios | PARTIAL | Current room graph works; doors and blocked passages are later requirements |
| AGB-FR-024 | Grue defeat exits the command loop | `GrueCommandTests` fatal movement and TAKE paths | PARTIAL | Grue defeat is implemented; other causes of defeat are not introduced here |
| AGB-FR-002 | Lit-room `ShowRoom`, guarded dark displays | Enter dark Archive; LOOK in Gallery | PARTIAL | Full visibility behavior will include active light sources |
| AGB-NFR-006 | `DescribeGrueEncounter` with command-sensitive text | GO, DROP and INVENTORY scenarios | VERIFIED | Exact wording is illustrative |

**Evidence (2026-12-07):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through H behaved as expected.

## Lesson 04 — Command Refactoring

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-001–004 | Inherited Room/Player operations; GO and LOOK command classes | Movement and console regression scenarios | PARTIAL | Existing dungeon slice retained; blocked doors are later requirements |
| AGB-FR-005–006 | Inherited lighting and return direction; centralized Grue branch | Existing Grue tests; fatal/retreat manual scenarios | VERIFIED | Lamp illumination and reactivation remain deferred |
| AGB-FR-008–011; AGB-RULE-001–003 | Player inventory and transfers delegated by TAKE/DROP | `CommandDispatchTests`, inherited item identity tests | VERIFIED | No new physical-item representation or transfer rule |
| AGB-FR-024 | Existing Grue termination in `Program.Main` | Fatal GO/TAKE console tests | PARTIAL | Grue defeat only; other defeat conditions remain outside this slice |
| AGB-FR-025 | `QUIT` retained in `Program.Main` | Quit and EOF scenarios from existing tests and manual runs | VERIFIED | Same voluntary end-of-session behavior |
| AGB-NFR-001–003 | Verb lookup, per-command syntax checks, preserved domain errors | Malformed/unknown syntax and lit-room error scenarios | PARTIAL | Current six-command vocabulary only |
| AGB-NFR-006 | `ICommand.DescribeInterruptedAttempt` implementations | Added narrative assertions and manual Grue scenarios | VERIFIED | Narration is command-sensitive; exact wording remains illustrative |
| AGB-NFR-005 | Existing C# application and xUnit solution | `dotnet build` and `dotnet test` steps | VERIFIED | Application and tests build and pass |

**Evidence (2026-12-08):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through E behaved as expected.

## Lesson 05 — Lamp

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-002, AGB-FR-005 | `HasLight`, `ShowRoom(Player)`, GO/LOOK display calls | Captured Archive output with carried and dropped active Lamp | VERIFIED | Both inventory and current-room Lamps contribute illumination |
| AGB-FR-006 | Inline reactivation exception and centralized Grue branch | Reactivation with LOOK, unsafe USE, malformed USE, and SOUTH retreat after switch-off | VERIFIED | Light is checked before exceptional action tests |
| AGB-FR-007 | `Lamp.Toggle`, `Player.FindItem`, `UseCommand` | On/off, dropped-Lamp illumination and recovery assertions | VERIFIED | Lamp must be carried to toggle, not to emit light |
| AGB-FR-008-011; AGB-RULE-001-003 | Inherited transfer methods and one Lamp instance | Reference-identity tests and TAKE/DROP scenarios | VERIFIED | Transfers preserve Lamp identity and switch state |
| AGB-FR-012-013; AGB-RULE-004-005 | USE grammar and Lamp-specific operation | Normal unsupported-USE, uncarried-target, and absent-target checks | PARTIAL | Potion and Weapon use effects remain outside this lesson |
| AGB-NFR-002-003, AGB-NFR-006 | USE feedback and `DescribeInterruptedAttempt` | Input, narrative, and precedence tests | PARTIAL | The game still implements a subset of final commands and outcomes |
| AGB-NFR-005 | Existing application and test solution | `dotnet build`, `dotnet test`, `dotnet run` steps | VERIFIED | Final repository delivery is a course-end requirement |

**Evidence (2026-12-08):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through J behaved as expected.

## Lesson 06 — Doors, Keys, and Locks

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-001-004 | Storage connection, Door association, `Player.TryMove` | Door-state and blocked/allowed movement tests; play path | VERIFIED | The Room graph remains reciprocal; movement is blocked while Door is closed |
| AGB-FR-014 | `Door.IsLocked`, `Door.IsOpen`, guarded `TryOpen` | Locked-door direct tests and manual attempt | PARTIAL | Locked Door implemented; the required treasure chest is not yet present |
| AGB-FR-015 | Compatible Item reference, `Door.TryOpen`, `OpenCommand` | Exact-key and non-consumption test; play path | PARTIAL | Door slice supports inventory checking and unlocking; the final chest is not yet implemented |
| AGB-FR-016 | Unlocked and repeated Door opening | Unlocked-door and repeated-OPEN assertions | PARTIAL | Door slice implemented; other openable objects are not yet built |
| AGB-FR-005-007 | Existing `HasLight`, Lamp, command-start hazard | Archive visibility and OPEN-in-darkness scenarios | VERIFIED | Inherited illumination and Grue behavior are preserved |
| AGB-RULE-001-003 | Existing item transfers, shared Door instance, guarded state | Identity and state-persistence tests | VERIFIED | Key remains carried, and Door state persists without duplicated objects |
| AGB-RULE-004 | `OpenCommand` ordinary target lookup and Door failures | Missing-target and wrong-Key scenarios | PARTIAL | OPEN handles unsupported targets; additional final-game capabilities remain |
| AGB-NFR-002-003, AGB-NFR-006 | OPEN feedback, grammar and interrupted-attempt narration | Console-input and Grue precedence tests | PARTIAL | Other final-game commands remain deferred |
| AGB-NFR-005 | Existing source and test projects | `dotnet build`, `dotnet test`, `dotnet run` steps | VERIFIED | Final repository delivery is a course-end requirement |

**Evidence (2026-12-08):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through H behaved as expected.

## Lesson 07 — Levers and World-State

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-017 | Lever, `Room.PlaceLever`, `InteractCommand` | Direct state tests and console activation/repetition scenarios | VERIFIED | The Lever slice enables a previously unavailable passage; other interactive objects remain outside this lesson |
| AGB-FR-001-004 | Workshop, validated reciprocal `Room.Connect`, inherited `TryMove` | Initial-null, reciprocal-identity, before/after GO, and post-interaction Door travel checks | VERIFIED | Connection creation is delegated to Room; existing movement and Door checks remain |
| AGB-FR-002; AGB-FR-005 | Guarded `ShowRoom(Player)` with Lever status | Visible Storage and inherited dark Archive checks | VERIFIED | Every local Lever appears only through visible-room formatting |
| AGB-FR-006; AGB-NFR-006 | Inherited central hazard and new interrupted INTERACT narration | Dark-Archive and malformed-command console tests | VERIFIED | INTERACT is unsafe in unlit darkness unless general established exceptions apply |
| AGB-RULE-001; AGB-RULE-003 | Lever placement guard, derived `IsActivated`, persistent Room links | Local name lookup, remote command rejection, multiple placement, duplicate-name rejection, activation, and repeated-interaction checks | VERIFIED | Workshop is not recreated; connected Room identities persist |
| AGB-RULE-004; AGB-NFR-002-003 | INTERACT syntax and unsupported-target feedback | Grammar and normal-failure checks | PARTIAL | Additional capabilities of the completed game remain unfinished |
| AGB-NFR-005 | Existing source project, tests, and run instructions | `dotnet build`, `dotnet test`, `dotnet run` | VERIFIED | Final-repository delivery is a course-end requirement |

**Evidence (2026-12-08):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through H behaved as expected.

## Lesson 08 — Goblins

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-018 | `Room.Goblins`, `PlaceGoblin`, Workshop Goblin | Placement, unplaced direct-call, and visibility tests | PARTIAL | Current slice stores Goblins; broader creature variety remains |
| AGB-FR-019 | `Goblin.GuardedDirection`, `FindGuard` | Registered, unplaced, remote, and unguarded cases | PARTIAL | Grue remains distinct; Goblin removal follows with Weapon |
| AGB-FR-020 | `Player.ReceiveGoblinAttack`, `Goblin.TryBlockPassage` | First and repeated `GO EAST`, state assertions | PARTIAL | Wounding and defeat implemented; defeated-Goblin passage behavior is deferred |
| AGB-FR-003-004 | Door-aware, Goblin-aware `Player.TryMove` | Blocked location and direction; post-retreat NORTH assertions | VERIFIED | Current lesson's movement slice only |
| AGB-FR-024 | `Player.IsDefeated`, Program post-command termination | Fatal console test and inherited Grue tests | VERIFIED | Fatal Goblin path and existing Grue path end play |
| AGB-FR-005-006; AGB-NFR-006 | Guarded room display; existing command-start Grue logic | Player-based dark-room display and Grue regression tests | VERIFIED | Creature details remain concealed without illumination |
| AGB-RULE-003; AGB-NFR-002-003 | Player condition and clear encounter messages | Wounded retreat and malformed-command regressions | PARTIAL | Persistent Player condition is added; full-game rules remain in progress |
| AGB-NFR-005 | Existing source project, test project, and run instructions | `dotnet build`, `dotnet test`, `dotnet run` | VERIFIED | Final repository delivery remains a later course requirement |

**Evidence (2026-12-08):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through G behaved as expected.

## Lesson 09 — Potions and Weapons

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-012 | `Item.TryUse`, `UseCommand.Execute`, Player inventory selection | Virtual-use and command scenarios | VERIFIED | A well-formed USE delegates to the selected carried Item |
| AGB-FR-013 | Lamp, Potion, and Weapon overrides; Player recovery | Lamp, healthy/wounded Potion, and Weapon tests | VERIFIED | Healing consumes Potion only on success |
| AGB-FR-020 | `Weapon.TryUse`, `Room.RemoveGoblin`, existing `FindGuard`, `Player.TryMove` | Defeat, remote target, and post-defeat movement cases | VERIFIED | The previously guarded exit becomes passable |
| AGB-FR-006-007 | Existing Grue check, Lamp exception, Lamp override | Dark unsafe USE and Lamp toggle regressions | VERIFIED | Grue evaluation remains before normal use |
| AGB-FR-009-011; AGB-RULE-001-002 | Room placements and Player TAKE/DROP/consumption | Potion identity and Weapon retention assertions | VERIFIED | Consumed Potion leaves inventory; ordinary transfers remain |
| AGB-RULE-003-005 | Player and Goblin state transitions; base fallback and overrides | Repeat-use and persistent removal cases | VERIFIED | Different Items respond differently to USE |
| AGB-NFR-002-004 | USE feedback; automated and manual scenarios | Normal, rejected, and interrupted outcomes | PARTIAL | Full course scenario includes Treasure and Victory |
| AGB-NFR-005 | Cumulative source and build instructions | `dotnet build` and `dotnet test` | VERIFIED | Final repository buildability remains a course-end deliverable |

**Evidence (2026-12-09):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through I behaved as expected.

## Lesson 10 — Treasure Chests and Victory

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-021 | `TreasureChest`, `Room.PlaceChest`, Inner Hall setup | Initial containment and locked-state tests | VERIFIED | Chest contains Treasure before release |
| AGB-FR-022 | `TreasureChest.TryOpen`, `Room.PlaceItem`, inherited TAKE | Pre-opening rejection, single release, transfer tests | VERIFIED | Treasure is inaccessible to TAKE until release |
| AGB-FR-023 | `Player.Carries(treasure)` in `Program.Main` | Winning console path and no-premature-win test | VERIFIED | Victory uses designated object identity |
| AGB-FR-014, AGB-FR-015, AGB-FR-016 | `IOpenable`, Door, TreasureChest, OpenCommand | Missing/wrong Key, repeat OPEN, Door regression | VERIFIED | Door behavior is preserved; Chest Key is not consumed |
| AGB-FR-009-011 | `Room.Items`, `Player.TryTake`, `Player.Inventory` | Treasure transfer and noncollectible Chest cases | VERIFIED | Uses inherited Item-transfer operations |
| AGB-RULE-001-003 | Contained reference, Room collection, Player inventory | Identity/location assertions and repeated OPEN | VERIFIED | Same Treasure instance persists across locations |
| AGB-RULE-004-005 | `IOpenable` shared capability with distinct implementations | Interface lookup and unsupported TAKE/OPEN cases | VERIFIED | Objects differ in applicable actions and effects |
| AGB-FR-005-006 | Existing Grue check and guarded `ShowRoom(Player)` | Dark OPEN, malformed OPEN, hidden-Chest tests | VERIFIED | Inherited behavior receives targeted regression checks |
| AGB-FR-020; AGB-FR-024 | Inherited Goblin and Program defeat path | Weapon traversal and fatal-Goblin paths | VERIFIED | No new movement or Goblin code required |
| AGB-FR-025 | Existing QUIT branch | Separate quit scenario and post-Victory QUIT suppression | VERIFIED | QUIT remains normal game control |
| AGB-NFR-002-003 | OPEN error and success feedback | Console and domain rejection cases | VERIFIED | Recognized but unavailable targets do not cause ordinary crashes |
| AGB-NFR-004 | Full winning route and separate Grue/Goblin/QUIT paths | Manual scenarios A through I | VERIFIED | Repeatable demonstration paths executed |
| AGB-NFR-005 | Existing solution plus build/run commands | `dotnet build`, `dotnet test`, `dotnet run` | VERIFIED | Updated to VERIFIED after the clean-clone check in the final submission step |

**Evidence (2026-12-09):** `dotnet build` succeeded, `dotnet test` passed with 0 failures, and manual scenarios A through I behaved as expected.