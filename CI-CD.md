# CI/CD

## Пайплайн

- **Ветка:** PR → `develop`
- **Проверки:** `detekt` + `allTests`
- **JDK:** 21
- **Gradle:** configuration cache

---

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

# Бутстрап-оболочка с авторизацией и проверкой версии (деплой на Helpdesk платформу)
./gradlew build-web-shell
```

`build-web-app` и `build-web-shell` — короткие алиасы в корне проекте, разворачиваются в `:webApp:jsBrowserDevelopmentExecutableDistribution` и `:webShell:jsBrowserDevelopmentExecutableDistribution` соответственно.

---

## Деплой (web)

> **Область:** процесс актуален только для web-таргета.
> Публикация идёт через страницу на сервере — ручная выгрузка файлов и правка манифеста версий не нужны.

### Шаг 0. Поднять версию

> **Важно:** поднимать версию нужно **до** сборки, иначе на сервер уедет сборка с прежней версией и обновление не сработает.

Версия задаётся константами в корневом `build.gradle.kts`. Правила расчёта версии (в том числе перевод `buildIteration` в техническую версию) описаны в проекте на GitHub — [README](https://github.com/oniksen/helpdesk-platform#readme); сами константы и формула расчёта — в `build.gradle.kts` в корне репозитория.

### Шаг 1. Сборка

| Команда | Артефакт |
|---------|----------|
| `./gradlew build-web-app` | приложение → `dist/` |
| `./gradlew build-web-shell` | бутстрап-оболочка → `dist-shell/` |

### Шаг 2. Открыть страницу публикации

https://helpdesk.lpmti.ru/helpdesk-app/v2/actions/flush-update.php

- требуется авторизация учётными данными Битрикс;
- на странице есть подсказки по выгрузке и что именно требуется.

### Шаг 3. Прикрепить файлы

Прикрепить файлы, описанные на странице публикации — состав и требования к ним указаны там же.

---

## Линтер detekt

> ⚠️ Не забудь объединить конфигурацию встроенного в IDE плагин detekt с `detekt.yml`. Иначе IDE будет показывать предупреждения, которых не будет при запуске `./gradlew detekt` — и наоборот, проблемы, найденные линтером в CI, не будут видны в IDE.
