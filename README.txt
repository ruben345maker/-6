Как получить APK (нужен бесплатный аккаунт на github.com)

1. На github.com нажмите New repository, назовите его, например, raspisanie, создайте.
2. Нажмите "uploading an existing file" и перетащите в окно ВСЁ содержимое этой папки:
   папки www и .github, файлы package.json и capacitor.config.json.
   Нажмите Commit changes.
3. Откройте вкладку Actions. Сборка Build APK запустится сама (или нажмите Run workflow).
4. Через 5-8 минут откройте завершённую сборку, внизу в Artifacts скачайте raspisanie-apk.
5. Распакуйте архив, в нём app-debug.apk. Скопируйте на телефон и откройте.
   Android попросит разрешить установку из неизвестных источников.

Расписание лежит в www/index.html, при желании его можно править.
