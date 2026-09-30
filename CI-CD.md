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
./gradlew build-web-app

# Архив для динамической подгрузки на helpdesk
cd dist && zip -r ../app.zip . -x '*.DS_Store' && cd ..

# Бутстрап-оболочка с авторизацией и проверкой версии (деплой на Helpdesk платформу)
./gradlew build-web-shell
```

`build-web-app` и `build-web-shell` — короткие алиасы в корне проекте, разворачиваются в `:webApp:jsBrowserDevelopmentExecutableDistribution` и `:webShell:jsBrowserDevelopmentExecutableDistribution` соответственно.

## Линтер detekt

> ⚠️ Не забудь объединить конфигурацию встроенного в IDE плагин detekt с `detekt.yml`. Иначе IDE будет показывать предупреждения, которых не будет при запуске `./gradlew detekt` — и наоборот, проблемы, найденные линтером в CI, не будут видны в IDE.
