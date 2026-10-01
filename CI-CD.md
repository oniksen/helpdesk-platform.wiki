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
cd dist && zip -r ../webApp.zip . -x '*.DS_Store' && cd ..

# Бутстрап-оболочка с авторизацией и проверкой версии (деплой на Helpdesk платформу)
./gradlew build-web-shell
```

`build-web-app` и `build-web-shell` — короткие алиасы в корне проекте, разворачиваются в `:webApp:jsBrowserDevelopmentExecutableDistribution` и `:webShell:jsBrowserDevelopmentExecutableDistribution` соответственно.

## Ручной деплой

Публикация выполняется вручную, без CI: на статический хостинг выкладываются два артефакта, затем обновляется манифест версий. Все пути — на `helpdesk.lpmti.ru`.

### Шаг 0. Поднять версию

Версия задаётся константами в корневом `build.gradle.kts` — её нужно увеличить **до** сборки, иначе на сервер уедет сборка с прежней версией и обновление не сработает.

Правила расчёта версии (в том числе перевод `buildIteration` в техническую версию для манифеста) описаны в проекте на GitHub — [README](https://github.com/oniksen/helpdesk-platform#readme); сами константы и формула расчёта — в `build.gradle.kts` в корне репозитория.

### Шаг 1. Сборка

```bash
./gradlew build-web-shell   # бутстрап-оболочка → dist-shell/
./gradlew build-web-app     # полное приложение → dist/
```

### Шаг 2. Упаковка приложения

```bash
# git bash / Linux / macOS — файлы в корне архива
cd dist && zip -r ../webApp.zip . -x '*.DS_Store' && cd ..

# PowerShell
Compress-Archive -Path dist\* -DestinationPath webApp.zip -Force
```

PowerShell-вариант допустим: разделители путей в именах файлов архива нормализуются при распаковке. Архив собирается в корень репозитория и не коммитится.

Требования к содержимому архива:

- плоский корень, без общей вложенной папки (допускается ровно один уровень — он срезается автоматически);
- без служебных файлов macOS — `__MACOSX/`, `._*`, `.DS_Store` (они отфильтровываются, но лучше их не добавлять).

### Шаг 3. Выгрузка на сервер

| Артефакт | Путь на сервере | Режим выгрузки |
|----------|-----------------|----------------|
| Содержимое `dist-shell/` — бутстрап-оболочка | `helpdesk.lpmti.ru/helpdesk-app/pwa` | с полной заменой всего содержимого |
| `webApp.zip` — архив приложения | `helpdesk.lpmti.ru/helpdesk-app` | с заменой файла |

Полная замена содержимого обязательна: в сборке есть чанки с хешем в имени (`731.js`, `bfa5198fb2fe683c613a.wasm`), и после релиза их имена меняются — без замены на сервере останутся мёртвые файлы.

Приложение скачивается не как статика, а через `https://helpdesk.lpmti.ru/helpdesk-app/download-web-app-source.php`, поэтому после выгрузки нужно убедиться, что скрипт отдаёт именно `webApp.zip`. Расположение архива и оболочки независимо: область действия Service Worker задаётся путём оболочки (`/helpdesk-app/pwa/`), а файлы приложения он раздаёт из локального хранилища браузера.

### Шаг 4. Обновить манифест версий — последним

Файл `helpdesk.lpmti.ru/helpdesk-app/update-manifest-v3.json`.

Порядок шагов обязателен: манифест — единственный сигнал обновления для приложения. Если поднять версию в манифесте раньше выгрузки архива, пользователи скачают старый zip, и повторного обновления уже не произойдёт — версия будет считаться актуальной.

```json
{
  "schema_version": 3,
  "channels": {
    "prod": {
      "date": "<дата релиза>",
      "last_version": "<техническая версия>",
      "web": {
        "hash": "<хеш webApp.zip>",
        "link": "https://helpdesk.lpmti.ru/helpdesk-app/download-web-app-source.php",
        "size": 0
      },
      "macos": { "hash": "", "link": "", "size": 0 },
      "windows": { "hash": "", "link": "", "size": 0 },
      "patch_note": [],
      "tags": []
    }
  }
}
```

Требования к манифесту:

- `schema_version` — не меньше `3`;
- `last_version` — в техническом виде (`1.2.3005`), а не в пользовательском (`1.2.0-alpha.5`);
- все поля обязательны, кроме `patch_note` и `tags` — их отсутствие равносильно пустому списку;
- `web.hash` — непустой и `web.size` больше нуля, иначе web-сборка считается неопубликованной и обновление не предлагается;
- `web.size` — размер `webApp.zip` в байтах;
- читается только канал `prod`.

### Проверка

1. `download-web-app-source.php` отдаёт архив: HTTP 200, `Content-Length` совпадает с `web.size`.
2. `update-manifest-v3.json` содержит новую `channels.prod.last_version`.
3. `helpdesk.lpmti.ru/helpdesk-app/pwa` открывается, архив распаковывается, приложение запускается на новой версии.
4. Заполнены `date`, `patch_note` и `tags`.

### Откат

Вернуть на сервер предыдущие `dist-shell/` и `webApp.zip`, затем откатить `channels.prod.last_version` в манифесте. Порядок тот же — манифест последним.

## Линтер detekt

> ⚠️ Не забудь объединить конфигурацию встроенного в IDE плагин detekt с `detekt.yml`. Иначе IDE будет показывать предупреждения, которых не будет при запуске `./gradlew detekt` — и наоборот, проблемы, найденные линтером в CI, не будут видны в IDE.
