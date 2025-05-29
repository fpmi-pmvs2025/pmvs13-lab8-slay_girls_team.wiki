# Functional Requirements

## 1. Краткое описание
Wordle App предоставляет игрокам интуитивный интерфейс для угадывания слов и ведёт статистику игр. Приложение разработано на Java с использованием Android SDK 34, Room DB и OkHttp.

## 2. Основные функции
| ID  | Функция                                      | Приоритет |
|-----|----------------------------------------------|-----------|
| FR1 | Начать новую игру                            | Must      |
| FR2 | Ввод букв через экранную клавиатуру          | Must      |
| FR3 | Предоставление обратной связи после попытки  | Must      |
| FR4 | Подсказка (открыть слово)                    | Could     |
| FR5 | Запись результатов в локальную БД            | Must      |
| FR6 | Просмотр личной статистики после игры        | Should    |
| FR7 | Просмотр глобального рейтинга игроков        | Should    |
| FR8 | Загрузка словаря из сети с fallback на local | Must      |

## 3. Use Case Diagram
```mermaid
%% диаграмма поддерживается GitHub Wiki
graph TD
  Player -->|Start game| GameLoop
  GameLoop -->|Enter letter| Grid
  GameLoop -->|Submit word| Judge
  Judge -->|Win| Stats
  Judge -->|Lose| Stats
  Player -->|View leaderboard| Rating