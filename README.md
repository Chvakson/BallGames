# BallGames

Набор учебных мини-игр на WinForms с общей библиотекой нарисованных шариков (`BallsGames.Common`).

| Проект | Суть |
| --- | --- |
| `BallGamesWinFormsApp` | Шарики хаотично двигаются по форме |
| `CatchBallsWinFormsApp` | Поймай шарики кликом |
| `FireworkWinFormsApp` | «Фейерверк» из шариков |
| `FruitNinjaWinFormsApp` | Разрезание «фруктов» (шариков) |
| `AngryBirdsWinFormsApp` | Упрощённый Angry Birds (птица / свинья) |
| `poolBallsWinFormsApp` | Шары с отскоками / столкновениями |

Общая логика движения и отрисовки — в `BallsGames.Common` (`Ball`, `FallingBall`, `RisingBall`, `RandomMoveBall` и др.).

## Стек

- .NET 6 WinForms (`net6.0-windows`)
- Solution: `BallGamesWinFormsApp.sln`

## Запуск

Только Windows. Откройте solution в Visual Studio и запустите нужный проект как startup, либо:

```bash
dotnet run --project CatchBallsWinFormsApp/CatchBallsWinFormsApp.csproj
```

(подставьте путь к нужному `.csproj`).
