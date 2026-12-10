# Adventure Game

A text-based dungeon adventure written in C# (.NET) for COMP2400. The player explores rooms, collects items, avoids a Grue in the dark, fights a Goblin, and tries to recover a Treasure from a locked chest.

## Requirements

- Git
- The .NET SDK that matches the `TargetFramework` in `src/AdventureGame/AdventureGame.csproj`

## Clone, restore, build, test, and run

```cmd
git clone https://github.com/HederickGreat/AdventureGame.git
cd AdventureGame
dotnet restore
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

## Commands

| Command | What it does |
| --- | --- |
| `GO <direction>` | Move NORTH, SOUTH, EAST, or WEST |
| `LOOK` | Show the current room |
| `TAKE <item>` / `DROP <item>` | Pick up or drop an item |
| `INVENTORY` | List what you carry |
| `USE <item> [ON <target>]` | Use a Lamp, Potion, or Weapon |
| `OPEN <object>` | Open a door or chest |
| `INTERACT <object>` | Operate a mechanism such as the Lever |
| `QUIT` | Leave the game |

## Project layout

- `src/AdventureGame` — game source code
- `tests/AdventureGame.Tests` — xUnit tests
- `RTM.md` — requirements traceability matrix
- Each lesson was built on its own branch (`lesson-01` through `lesson-10`) and merged into `main`.

## OOP concepts demonstrated

- **Encapsulation:** private setters on `Player`, `Door`, and `TreasureChest`; read-only collections in `Room`.
- **Inheritance:** `Lamp`, `Potion`, and `Weapon` extend `Item`.
- **Interfaces:** `ICommand`, `IOpenable`, and `IInteractable`.
- **Polymorphism:** commands, openable objects, interactable objects, and item use are all called through shared types.