# Хрущёвки-85 — Android

Приложение — обёртка (WebView) вокруг игры из `app/src/main/assets`. Режим экрана — горизонтальный, полноэкранный.

## Способ 1: Android Studio
1. Откройте папку проекта в Android Studio (File → Open).
2. Дождитесь синхронизации Gradle.
3. Build → Build APK(s). Файл: `app/build/outputs/apk/debug/app-debug.apk`.
4. Скопируйте APK на телефон и установите (разрешите установку из неизвестных источников).

## Способ 2: GitHub Actions (без установки Android Studio)
1. Создайте репозиторий на GitHub и загрузите в него содержимое этой папки.
2. Откройте вкладку Actions → Build APK → дождитесь окончания.
3. Скачайте артефакт `khrushchevki85-apk` — внутри `app-debug.apk`.

Чтобы обновить игру, замените `index.html`, `style.css`, `script.js` в `app/src/main/assets`.
