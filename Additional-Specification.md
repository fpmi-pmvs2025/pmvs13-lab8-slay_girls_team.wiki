# Additional Specification

## 1. Ограничения и допущения

| Категория   | Ограничение / Требование                                          |
|-------------|-------------------------------------------------------------------|
| **Платформа** | Android 5.0 + (Lollipop, API 21)                                 |
| **Язык**      | Java 17 (Android Studio Giraffe / Flamingo)                       |
| **Архитектура** | Минималистичная: single-activity-per-screen, Room + лёгкие MVVM-элементы |
| **Сеть**      | OkHttp 4, таймаут 5 с, fallback на локальный словарь             |
| **Данные**    | Локальная Room DB; миграции — destructive fallback              |
| **Локализация** | По умолчанию EN; строки вынесены в `strings.xml`               |

## 2. Безопасность
- Словарь загружается только из публичного gist по HTTPS.  
- Внешних приватных API-ключей нет.  
- Приложение запрашивает **только** разрешение `INTERNET`.  
- Данные игроков хранятся локально и не покидают устройство.

## 3. Надёжность & Тестирование
- **Unit-tests**: DAO, бизнес-логика, вспомогательные утилиты.  
- **Instrumented UI-tests**: Espresso-сценарии `MainActivity`, `GameActivity`.  
- **Coverage goal**: ≥ 80 % по core-классам.

## 4. CI / CD

GitHub Actions запускает полный pipeline (сборка + unit-тесты) при каждом `push` и `pull_request`.

```yaml
name: Android CI

on:
  push:
    branches: [ "tests", "develop", "main" ]
  pull_request:
    branches: [ "tests", "develop", "main" ]

jobs:
  build:
    name: Build project
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Grant execute permission for gradlew
        run: chmod +x wordle_project/gradlew
      - name: Build with Gradle
        working-directory: ./wordle_project
        run: ./gradlew build

  Unit-test:
    name: Run unit tests
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - name: set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: gradle

      - name: Grant execute permission for gradlew
        run: chmod +x wordle_project/gradlew
      - name: Run unit tests
        working-directory: ./wordle_project
        run: ./gradlew test