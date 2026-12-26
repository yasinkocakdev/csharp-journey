<img src="docs/cover.png" alt="csharp-journey: a cinema seat map where the reserved seats spell C#, next to a console menu of five projects" width="100%">

# csharp-journey

[![CI](https://github.com/yasinkocakdev/csharp-journey/actions/workflows/ci.yml/badge.svg)](https://github.com/yasinkocakdev/csharp-journey/actions/workflows/ci.yml)

Five C# console apps, written one after another while learning the language. Each one adds something the one before it didn't have.

This is a learning repository, not a product. I write the C# here myself.

## The projects

| # | Project | What it does | What was new |
|:---:|---|---|---|
| 1 | [Canteen Order System](CanteenOrderSystem) | Take an order, apply a tiered discount, print the bill | Variables, `if`/`else`, `switch`, `while` |
| 2 | [Lucky Number Game](LuckyNumberGame) | Guess a number in 7 tries, with hints and a score | Arrays, `Random`, `do-while`, `decimal` |
| 3 | [Cinema Ticket Booking](CinemaTicketBookingSystem) | Draw a seat map, reserve seats, apply a group discount | 2D arrays, nested loops, `DateTime` |
| 4 | [Game Character Management](GameCharacterManagementSystem) | Create a Warrior and a Mage, attack, defend, compare power | **Classes**, constructors, properties, inheritance |
| 5 | [Mini Game & Utility Center](MiniGameAndUtility%20Center) | Eight small programs behind one menu | Methods, `Stack`, reading and writing files |

## Run one

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download). Works on Windows, macOS and Linux.

```bash
git clone https://github.com/yasinkocakdev/csharp-journey.git
cd csharp-journey
dotnet run --project GameCharacterManagementSystem/GameCharacterManagementSystem
```

## Where I am

| Stage | Topics | |
|---|---|:---:|
| Fundamentals | Variables, conditions, loops, arrays, methods | done |
| First objects | Classes, constructors, properties, inheritance | done |
| Data and files | `Stack`, reading and writing files | done |
| Going deeper | Abstract classes, interfaces, polymorphism | now |
| Backend | ASP.NET Core, Web API, databases | next |

[`asama-0`](asama-0) holds the daily exercises: a bank account written twice (the second time from memory) and the next task, a shape hierarchy, waiting to be written.

I'm on a short break for exams. Back in January.
