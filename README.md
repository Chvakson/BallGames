# BallGames

Набор учебных мини-игр на WinForms с общей библиотекой нарисованных шариков (`BallsGames.Common`).

<!-- ![BallGames](docs/screenshot.png) -->

> 📷 **Скриншоты / гифки:** отдельных картинок в репо нет (графика рисуется GDI+). Снимите 1–2 игры и положите, например:
> - `docs/catch-balls.png`
> - `docs/firework.gif`
> - `docs/angry-birds.png`  
> Затем раскомментируйте/добавьте `![](...)` ниже.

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
