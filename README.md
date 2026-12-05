# TickTackToe

A C# tic-tac-toe domain model with an MSTest suite, a TCP client library, and a partial TCP server, packaged as a Visual Studio solution targeting .NET Framework 4.6.1.

## What it does

The solution `TickTackToe.sln` contains four projects:

- `TickTackToe` (console executable) - the game model. `Classes.cs` defines `Game`, `Grid`, `Player` and `GridPoint` plus the enums `GameStates`, `TurnStates` and `PlayerAssignment`. `Interfaces.cs` defines `IGame`, `IGrid`, `IPlayer` and `IGridPoint`. A `Game` is constructed from two `IPlayer` instances and an `IGrid`; `MakeMove` checks the turn, checks that the target cell is open, assigns ownership, and updates the board.
- `TickTackToeTests` (MSTest) - 15 test methods in `TestDomainClasses.cs` covering game construction, winner declaration, draw, stop, moves, grid open-location checks, board updates, clearing, point ownership, and player positions.
- `TickTacToeAPI` (class library) - `Api` connects a `TcpClient` to `localhost:9999`, serializes `GridPoint` objects as JSON with Newtonsoft.Json in `move`, and reads newline-delimited messages in a background `listen` loop, passing them to an `OnMessageHandler` delegate.
- `TickTacToeServer` (console executable) - `ConnectionHandler` reads JSON lines, deserializes `GridPoint`, and calls `Game.MakeMove`; invalid moves are logged. `Session` builds a game from two `TcpClient` streams and starts a handler task per player. Logging uses Serilog with console and rolling file sinks (`logs\debuglogs.txt`).

## Layout

```
TickTackToe.sln
TickTackToe/            game domain classes, interfaces, entry point
TickTackToeTests/       MSTest suite
TickTacToeAPI/          TCP client wrapper
TickTacToeServer/       TCP session and connection handler
```

Each project has an `App.config` (where applicable), `Properties/AssemblyInfo.cs`, and `packages.config`.

## Requirements

- Visual Studio 2017 or later, or MSBuild with the .NET Framework 4.6.1 targeting pack.
- NuGet packages restored from the per-project `packages.config` files:
  - `Newtonsoft.Json` 11.0.2 (`TickTackToe`, `TickTacToeAPI`, `TickTacToeServer`)
  - `Serilog` 2.7.1, `Serilog.Sinks.Console` 3.1.1, `Serilog.Sinks.File` 4.0.0 (`TickTacToeServer`)
  - `MSTest.TestAdapter` 1.2.1 and `MSTest.TestFramework` 1.2.1 (`TickTackToeTests`)

The projects reference DLLs by relative path (`..\packages\...`), so package restore must run before building.

## Build / Run

Build from a Developer Command Prompt with the standard packages.config workflow:

```
nuget restore TickTackToe.sln
msbuild TickTackToe.sln /p:Configuration=Debug
```

Alternatively, open `TickTackToe.sln` in Visual Studio and build the solution. The `TickTackToe` and `TickTacToeServer` projects produce console executables, but both `Program.Main` methods are empty, so running them does nothing observable.

## Tests

After building, run the MSTest assembly through Visual Studio Test Explorer or `vstest.console.exe`:

```
vstest.console.exe TickTackToeTests\bin\Debug\TickTackToeTests.dll
```

## Status / Notes

- Both console entry points are empty stubs; the server never opens a listening socket, and the client assumes a server already listening on `localhost:9999`.
- `Game.MakeMove` does not advance `TurnStates`; only `Start` sets it, to `Player1`.
- `Grid` declares fields for rows, columns and diagonals, but the constructor assigns those lists to local variables instead of the fields.
- No license file is present.
