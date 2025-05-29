---

```markdown
# File Structure

## 1. Диаграмма каталогов
```mermaid
%% упрощённое дерево проекта
graph TD
  root[/wordle_project/]
  root --> app
  app --> java
  java -->|com.example.wordle_project| packages
  packages --> MainActivity
  packages --> GameActivity
  packages --> RatingActivity
  packages --> db[database layer]
  db --> AppDatabase
  db --> PlayerDao
  db --> GameResultDao
  packages --> model
  model --> Player
  model --> GameResult
  model --> RatingItem
  packages --> ui
  ui --> adapters
  adapters --> RatingAdapter


### Описание ключевых файлов

| Путь / Класс            | Содержание                                                                      |
|-------------------------|---------------------------------------------------------------------------------|
| `MainActivity`          | Экран приветствия: запуск игры и переход к рейтингу.                            |
| `GameActivity`          | Логика игровой сессии, обработка ввода и хранение состояния.                    |
| `RatingActivity`        | Получение статистики из Room и отображение рейтинга в `RecyclerView`.           |
| `AppDatabase`           | Singleton-экземпляр Room DB c DAO `PlayerDao` и `GameResultDao`.                |
| `GameResultDao`         | CRUD-операции и агрегаты (кол-во игр, побед, `avgCoef`, рейтинг).               |
| `RatingAdapter`         | `RecyclerView.Adapter` для списка рейтинга игроков.                             |
| `.github/workflows/`    | Скрипты GitHub Actions: сборка (`gradle build`) и запуск unit-тестов.           |

> **Примечание:** полный исходный код с тестами и CI находится в репозитории; см. ветку **`main`**.