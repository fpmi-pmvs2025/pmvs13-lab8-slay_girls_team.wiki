---

```markdown
# Additional Specification

## 1. Ограничения и допущения
| Категория      | Ограничение / Требование                                           |
|----------------|--------------------------------------------------------------------|
| Платформа      | Android 5.0 (Lollipop, API 21)+                                    |
| Язык           | Java 17 (Android Studio Giraffe/Flamingo)                          |
| Архитектура    | Минималистичная, single-activity-per-screen, Room + MVVM elements  |
| Сеть           | OkHttp 4, таймаут ответа 5 сек, fallback на локальный словарь      |
| Данные         | Хранятся локально в Room; миграции — destruct-fallback             |
| Локализация    | По умолчанию EN; строки вынесены в `strings.xml`                   |

## 2. Безопасность
- Используются только исходники словаря из публичного gist — проверка HTTPS.  
- Нет внешних приватных API-ключей.  
- Приложение запрашивает **только** разрешение `INTERNET`.  
- Данные игроков не покидают устройство.

## 3. Надёжность & Тестирование
- **Unit-tests**: DAO, бизнес-логика, утилиты.  
- **Instrumented UI-tests**: Espresso для `MainActivity`, `GameActivity`.  
- **Coverage goal**: ≥ 80 % по классам ядра.

## 4. CI / CD
GitHub Actions запускает BDD-пайплайн:

```yaml
name: Android CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin', cache: gradle }
      - run: chmod +x gradlew
      - run: ./gradlew build

  unit-test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '17', distribution: 'temurin', cache: gradle }
      - run: chmod +x gradlew
      - run: ./gradlew test