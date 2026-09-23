# CI/CD

## Пайплайн

PR → `develop`: `detekt` + `allTests`

- **JDK:** 21
- **Gradle:** configuration cache

## Команды

```bash
# Линтер
./gradlew detekt

# Все тесты
./gradlew allTests

# Тесты Wasm
./gradlew :shared:wasmJsTest

# Покрытие тестами
./gradlew koverXmlReportsAll
./gradlew generateCoverageBadge

# Билд webApp (создаёт каталог dist)
./gradlew :webApp:jsBrowserDevelopmentExecutableDistribution

# Архив для динамической подгрузки на helpdesk
cd dist && zip -r ../app.zip . -x '*.DS_Store' && cd ..

# Бутстрап-версия (деплой на GitHub Pages)
./gradlew :webShell:jsBrowserDevelopmentExecutableDistribution
```
