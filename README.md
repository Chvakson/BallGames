# BallGames

Набор учебных мини-игр на WinForms с общей библиотекой нарисованных шариков (`BallsGames.Common`).

## Демо

| CatchBalls | Firework |
| :---: | :---: |
| ![CatchBalls](docs/catch-balls.gif) | ![Firework](docs/firework.gif) |

| Fruit Ninja | Angry Birds |
| :---: | :---: |
| ![Fruit Ninja](docs/fruit-ninja.gif) | ![Angry Birds](docs/angry-birds.gif) |

| Pool Balls | BallGames |
| :---: | :---: |
| ![Pool Balls](docs/pool-balls.gif) | ![BallGames](docs/ball-games.gif) |

## Мини-игры

| Проект | Суть |
| --- | --- |
| `BallGamesWinFormsApp` | Шарики хаотично двигаются |
| `CatchBallsWinFormsApp` | Поймай шарики кликом |
| `FireworkWinFormsApp` | «Фейерверк» из шариков |
| `FruitNinjaWinFormsApp` | Разрезание «фруктов» |
| `AngryBirdsWinFormsApp` | Упрощённый Angry Birds |
| `poolBallsWinFormsApp` | Шары с отскоками / столкновениями |

Общая логика: `BallsGames.Common` (`Ball`, `FallingBall`, `RisingBall`, `RandomMoveBall`, …).

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- Solution: `BallGamesWinFormsApp.sln`

## Запуск

Только Windows. В Visual Studio выберите startup-проект или:

```bash
dotnet run --project CatchBallsWinFormsApp/CatchBallsWinFormsApp.csproj
```
