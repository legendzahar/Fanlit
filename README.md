# ФанЛит

**ФанЛит** — нативное Android-приложение для написания, хранения и чтения фанфиков. Полностью офлайн: без интернета, аккаунтов и облачной синхронизации. Все произведения, главы, обложки, иллюстрации и настройки читалки хранятся только на устройстве.

Kotlin · Jetpack Compose · Material 3 (Material You) · Room · DataStore · Edge-to-Edge · Android 15–17

[Возможности](#возможности) · [Скриншоты](#скриншоты) · [Скачать](#скачать) · [Сборка](#сборка-и-запуск) · [Публикация на GitHub](#публикация-на-github)

---

## Возможности

### Библиотека

- Карточки произведений: обложка, название, автор, фэндом, статус («В процессе» / «Завершён»), теги, персонажи, количество глав и прогресс чтения.
- Поиск по названию, автору и фэндому; фильтры по фэндомам и тегам.
- Создание, редактирование, удаление произведений; сортировка по последнему обновлению.

### Читалка

- Два режима: плавная прокрутка и постраничное перелистывание.
- Настройки прямо во время чтения: шрифт (с засечками, без засечек, моноширинный, рукописный), размер, межстрочный интервал, выравнивание.
- Четыре темы страницы: светлая, тёмная, сепия и AMOLED-чёрная.
- Автосохранение позиции чтения: глава, точное место остановки и прогресс в процентах.
- Встроенные иллюстрации в главах (отдельные страницы в режиме страниц).
- Режим «не гасить экран».

### Мастерская

- Создание произведения: обложка из галереи через системный Photo Picker, название, автор, фэндом, описание, статус, теги и персонажи.
- Текстовый редактор глав с автосохранением каждые 5 секунд и сохранением при уходе с экрана.
- Панель форматирования над клавиатурой: жирный, курсив, разделитель сцен `***`, кавычки-«ёлочки», длинное тире.
- Счётчик слов и символов в реальном времени.
- Управление главами: добавление, переименование, удаление и изменение порядка перетаскиванием.

### Импорт, экспорт и резервные копии

- Импорт `.txt`, `.fb2`, `.epub`, `.md` через Storage Access Framework: метаданные, главы, теги, персонажи и обложка.
- Экспорт в `.txt`, `.epub` (с оглавлением, обложкой и иллюстрациями) и `.pdf` (A4, титульная страница, нумерация).
- Полный бэкап библиотеки в один `.json` или `.zip` файл: произведения, главы, теги, закладки, обложки, иллюстрации и настройки читалки.
- Восстановление из копии в режиме замены библиотеки или добавления произведений.
- Все обмены файлами идут через системный проводник Android — APK не содержит разрешения `INTERNET`.

### Оформление и платформы

- Material You: динамические цвета системы на Android 12+, собственная тёплая палитра-фолбэк.
- Edge-to-Edge на Android 15–17, предиктивный жест «Назад».
- Экран запуска с анимированным приветствием по времени суток (`AnimatedWelcomeLoader`).
- Первый предзагруженный фанфик — **«Империя из пепла»**: две версии истории Захара, обложка и три иллюстрации.

---

## Скриншоты

| Читалка | Настройки чтения |
|:---:|:---:|
| ![Читалка](docs/screenshots/reader.png) | ![Настройки чтения](docs/screenshots/reader-settings.png) |

| Редактор глав | Новое произведение |
|:---:|:---:|
| ![Редактор](docs/screenshots/editor.png) | ![Новое произведение](docs/screenshots/new-fanfic.png) |

| Постраничное чтение (сепия) | Импорт и бэкап |
|:---:|:---:|
| ![Постраничное чтение](docs/screenshots/reader-paged.png) | ![Импорт и бэкап](docs/screenshots/transfer.png) |

---

## Скачать

Готовые APK публикуются в разделе **[Releases](../../releases/latest)** этого репозитория.

- Последняя версия в исходниках: **1.0.2** (`versionCode 3`).
- APK для GitHub Releases собирается автоматически при отправке тега вида `v1.0.2` (workflow `.github/workflows/release.yml`).
- Это **debug-сборка**, подписанная отладочным ключом: она устанавливается на устройство вручную и подходит для тестирования и распространения через GitHub Releases. Для Google Play / RuStore нужна отдельная release-подпись.

Установка вручную:

```bash
adb install -r FanLit-v1.0.2-debug.apk
```

---

## Технологии

| Компонент | Версия |
|---|---|
| Язык | Kotlin 2.5.0 |
| UI | Jetpack Compose 1.10.0, Material 3 1.4.0 |
| Платформа | `compileSdk = 36`, `targetSdk = 36`, `minSdk = 26` (Android 8.0+) |
| Сборка | Gradle 9.6.0, Android Gradle Plugin 9.5.3 |
| База данных | Room 2.8.5 (KSP 2.3.16) |
| Настройки | DataStore Preferences 1.3.0 |
| Навигация | Navigation Compose 2.9.8 |
| Жизненный цикл | Lifecycle 2.9.4, Activity Compose 1.11.0 |
| Парсинг EPUB | Jsoup 1.24.1 |
| Тесты | JUnit 4, 16 unit-тестов |

Версии Compose, Lifecycle, Navigation и Core подобраны совместимыми с `compileSdk = 36`: более новые релизы AndroidX требуют перехода на `compileSdk 37`.

---

## Сборка и запуск

### Требования

- JDK 17;
- Android SDK Platform 36 и Build-Tools 36.0.0;
- переменная окружения `ANDROID_HOME` или файл `local.properties` с `sdk.dir=/путь/к/Android/Sdk` (файл исключён из Git).

### Команды

```bash
# Linux / macOS
./gradlew :app:assembleDebug          # debug APK
./gradlew :app:testDebugUnitTest      # unit-тесты
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

```powershell
# Windows
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

Готовый APK появится в `app/build/outputs/apk/debug/app-debug.apk`.

> В `gradle.properties` уже включён `android.overridePathCheck=true`, чтобы проект собирался и в путях с кириллицей на Windows. В `app/build.gradle.kts` есть обходной путь для unit-тестов AGP 9.5 с встроенной поддержкой Kotlin: каталог классов тестов явно добавляется в classpath, а при не-ASCII пути во временном каталоге создаётся ASCII-зеркало.

---

## Структура проекта

```text
.
├── .github/workflows/          # GitHub Actions: CI и релиз APK по тегам
├── app/
│   ├── build.gradle.kts
│   ├── schemas/                # экспортированная схема Room
│   └── src/
│       ├── main/
│       │   ├── assets/seed/    # обложка и иллюстрации «Империи из пепла»
│       │   ├── java/ru/fanlit/app/
│       │   │   ├── data/       # Room, DataStore, импорт, экспорт, бэкап, сидер
│       │   │   ├── ui/         # Compose-экраны, ViewModel, темы, компоненты
│       │   │   ├── util/       # разметка, статистика, ссылки на иллюстрации
│       │   │   ├── FanLitApplication.kt
│       │   │   └── MainActivity.kt
│       │   └── res/            # манифест, темы, иконки
│       └── test/               # unit-тесты
├── docs/
│   ├── PUBLISHING.md           # пошаговая публикация на GitHub
│   └── screenshots/
├── gradle/libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew / gradlew.bat
├── LICENSE
└── README.md
```

Ключевые файлы:

- `data/local/` — сущности Room, DAO, база и связи;
- `data/importer/` — импорт TXT, FB2, EPUB и Markdown;
- `data/transfer/` — экспорт TXT/EPUB/PDF, бэкап JSON/ZIP, хранилища обложек и иллюстраций;
- `data/seed/DefaultLibrarySeeder.kt` — одноразовая предзагрузка «Империи из пепла»;
- `ui/screens/` — библиотека, мастерская, редактор, читалка, импорт и бэкап;
- `ui/viewmodel/` — ViewModel на Coroutines и StateFlow;
- `ui/components/AnimatedWelcomeLoader.kt` — анимированный экран запуска.

---

## Офлайн и конфиденциальность

- В `AndroidManifest.xml` не запрашивается разрешение `INTERNET` и какие-либо dangerous-разрешения.
- Нет сетевых запросов, аналитики, рекламы и облачной синхронизации.
- `android:allowBackup="false"` и правила `data_extraction_rules.xml` исключают автоматическое облачное резервное копирование.
- Обложки и иллюстрации копируются во внутреннее хранилище приложения (`files/covers`, `files/chapter_images`).
- Пользовательские резервные копии создаются только по явному действию через системный проводник.

---

## GitHub Actions и релизы

- **`.github/workflows/android-ci.yml`** — на каждый push в `main` и pull request: установка JDK 17 и Android SDK 36, запуск unit-тестов, сборка debug APK и загрузка артефактов.
- **`.github/workflows/release.yml`** — при push тега `v*`: тесты, сборка debug APK и публикация GitHub Release с файлом `FanLit-<тег>-debug.apk`.

Чтобы выпустить релиз:

```bash
git tag -a v1.0.2 -m "FanLit 1.0.2"
git push origin v1.0.2
```

Через несколько минут APK появится в разделе Releases.

---

## Публикация на GitHub

Пошаговая инструкция для Windows, GitHub CLI и веб-интерфейса — в [`docs/PUBLISHING.md`](docs/PUBLISHING.md).

Кратко, если установлен Git и GitHub CLI:

```bash
git init -b main
git add .
git commit -m "Initial commit: FanLit 1.0.2"
gh repo create FanLit --public --source=. --remote=origin --push
git tag -a v1.0.2 -m "FanLit 1.0.2"
git push origin v1.0.2
```

---

## Лицензия

Проект распространяется по лицензии [MIT](LICENSE).
