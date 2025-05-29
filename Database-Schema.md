<!-- =================  Database Schema  ======================== -->
# Database Schema

## Таблицы

| Таблица     | Поля (основные)                                               | Назначение            |
|-------------|---------------------------------------------------------------|-----------------------|
| **players** | `id` PK · `name` · `gamesCount` · `totalCoef`                 | Справочник игроков    |
| **results** | `uid` PK · `playerId` FK→players · `win` · `attempts` · `coefficient` · `timestamp` | История партий        |

## ER-диаграмма (Mermaid)

```mermaid
erDiagram
  players {
    INT id PK
    STRING name
    INT gamesCount
    FLOAT totalCoef
  }
  results {
    INT uid PK
    INT playerId FK
    BOOL win
    INT attempts
    FLOAT coefficient
    LONG timestamp
  }
  players ||--o{ results : "has many"