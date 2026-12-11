
# ♟️ ChessGame — Real-Time Multiplayer Chess

A real-time multiplayer chess application built with C#, .NET 10, ASP.NET Core, SignalR, and Blazor WebAssembly.

The project demonstrates object-oriented programming, layered architecture, real-time client-server communication, and automated testing.

## Technology Stack

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge)
![SignalR](https://img.shields.io/badge/SignalR-0078D4?style=for-the-badge)
![xUnit](https://img.shields.io/badge/xUnit-25A162?style=for-the-badge)

## Application Preview

![ChessGame Preview](docs/screenshot.jpg)

## Features

- Real-time multiplayer chess
- Game rooms and invitation links
- Server-side move validation
- Check and checkmate detection
- Stalemate and automatic draws
- Castling, en passant, and pawn promotion
- Multiple time controls
- Player reconnection support
- Spectator mode
- Draw offers and resignation
- Rematch functionality
- Light and dark themes
- Responsive user interface

## Project Architecture

The application consists of six projects, each responsible for a specific part of the system.

| Project | Responsibility |
|---|---|
| ChessGame.Logic | Chess engine, domain models, and game rules |
| ChessGame.Contracts | Shared DTOs, enums, and communication contracts |
| ChessGame.Server | Server-side functionality and SignalR hubs |
| ChessGame.Web | Blazor WebAssembly frontend |
| ChessGame.Logic.Tests | Chess engine unit tests |
| ChessGame.Server.Tests | Server-side game room tests |

## Engineering Concepts

- Object-Oriented Programming (OOP)
- Separation of Concerns
- Layered Architecture
- Dependency Injection
- Abstraction and Encapsulation
- Inheritance and Polymorphism
- Asynchronous Programming
- Real-Time Communication
- Thread Safety
- Unit Testing
- Client-Server Architecture
- Git Version Control

## Backend

The backend is built with ASP.NET Core and SignalR.

It manages game rooms, validates player moves, synchronizes game states, handles chess clocks, and broadcasts updates to connected clients.

The server acts as the authoritative source of game state, preventing invalid client-side moves.

Game state is stored in memory.

## Frontend

The frontend is built with Blazor WebAssembly and provides an interactive chessboard, game room management, real-time updates, and responsive gameplay.

Communication between the client and server is handled through SignalR.

## Testing

The project includes automated tests using xUnit.

Test coverage includes:

- Chess movement rules
- Legal and illegal moves
- Checkmate and stalemate
- Special chess moves
- Game room management
- Player reconnection
- Time controls
- Draw and rematch functionality
- FEN and SAN notation
- Perft move generation verification

## Getting Started

### Requirements

- .NET 10 SDK
- Visual Studio or Visual Studio Code
- Git

### Installation

```bash
git clone https://github.com/samhambarcumyan/ChessGame.git
cd ChessGame
dotnet restore
dotnet build
```

### Run the Application

```bash
dotnet run --project ChessGame.Server --launch-profile http
```

Open the application in your browser:

http://localhost:5207

### Run Tests

```bash
dotnet test
```

## Future Improvements

- User authentication and authorization
- Database integration with Entity Framework Core
- Player profiles and statistics
- Rating and ranking system
- Game history
- AI chess opponent
- Cloud deployment

## Repository Maintainer

**Sam Hambardzumyan**

Junior C# / .NET Developer

[GitHub Profile](https://github.com/samhambarcumyan)

## Credits

Original project developed by
[Levon Manukyan](https://github.com/Levon229).

[Original Repository](https://github.com/Levon229/ChessGame)

---

Built with C# and .NET.

## Developers

- [Sam Hambardzumyan](https://github.com/samhambarcumyan)
- [Levon Manukyan](https://github.com/Levon229)
