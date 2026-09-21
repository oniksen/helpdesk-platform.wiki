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
```
