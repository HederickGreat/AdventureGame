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