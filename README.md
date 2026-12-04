# Really Music

**All your music. One place.**

- **Разработчик / Developer:** VizarT
- **Версия / Version:** `0.1.0 Alpha`
- **Package Name:** `com.vizart.reallymusic`
- **Платформа / Platform:** Android 12 – 16 (Kotlin, Jetpack Compose, Material 3, Media3 ExoPlayer, Room)
- **Языки / Languages:** Русский, English, Қазақша

---

## О приложении / About

**Really Music** — самостоятельный офлайн-ориентированный музыкальный плеер без рекламы, регистрации, подписок и привязки сторонних аккаунтов. Приложение сочетает эстетику **Quiet Luxury**, современный европейский минимализм, типографику **Manrope** и **Inter**, эффекты матового стекла **Liquid Glass** и аудиодвижок на базе Jetpack Media3.

### Основные возможности
- **Дизайн Quiet Luxury:** благородная природная палитра (`Midnight Navy #101C2C`, `Deep Ocean #1C2E40`, `Ivory #F5F0E1`, `Olive Green #818C63`, `Champagne Gold #C5AD83`, `Slate Blue #8394A6`), **AMOLED**-тема, светлая тема Ivory, настраиваемые акценты, матовое стекло **Liquid Glass**, плавающая полупрозрачная панель навигации, динамический фон обложки, плавные пружинные анимации и тактильная обратная связь.
- **Главный экран:** логотип Really Music, быстрый поиск, интерактивная карточка **«Моя волна»** (Баланс / Открытия / Любимое), Недавно прослушанное, Музыка под настроение, Персональные подборки, Карточки плейлистов, Любимые композиции, Рекомендации, Альбомы и исполнители.
- **Полноэкранный плеер (Media3 + ExoPlayer):** обложка со свайпом для переключения треков, живой аудиоспектральный анализатор (на базе PCM `TeeAudioProcessor` без лишних разрешений), фоновое воспроизведение (`MediaSessionService`), управление с экрана блокировки и Bluetooth-наушников, очередь с изменением порядка, повтор/перемешивание, таймер сна, встроенный **5-полосный эквалайзер + Bass Boost**, поддержка встроенных и `.lrc` текстов песен.
- **Медиатека (Room Database):** сканирование локального аудио, импорт файлов (`MP3`, `FLAC`, `WAV`, `AAC`, `OGG`, `M4A`) и папок через системный SAF-выборщик, избранное, история прослушивания, создание/редактирование/удаление плейлистов, сортировка.
- **Быстрый поиск и модульность:** мгновенный поиск по трекам, исполнителям, альбомам и плейлистам + архитектура `MusicCatalogProvider` для будущего подключения лицензированных источников.

---

## Установка на телефон без компьютера и USB-кабеля

1. Откройте вкладку **Releases** в репозитории `really-music` прямо в браузере на вашем Android-смартфоне.
2. Нажмите на файл `ReallyMusic-*.apk` в последнем релизе и дождитесь загрузки.
3. Откройте загруженный APK-файл из уведомления или «Файлов».
4. Если Android запросит разрешение на установку из браузера/файлового менеджера, включите **«Разрешить установку из этого источника»**.
5. Подтвердите установку и запустите **Really Music**.

### Обновление приложения
Внутри приложения перейдите в **Настройки → О Really Music → Проверить GitHub Releases**. Приложение сравнит текущую версию `0.1.0 Alpha` с последним релизом в репозитории и откроет страницу загрузки нового APK.

---

## Публикация на GitHub и цифровая подпись Release APK

### 1. Создание репозитория `really-music`
```bash
git init
git add .
git commit -m "Release 0.1.0 Alpha: Quiet Luxury edition"
git branch -M main
git remote add origin https://github.com/VizarT/really-music.git
git push -u origin main
```

### 2. Генерация собственного Release Keystore (цифровая подпись)
Чтобы обновлять установленный APK без переустановки и с постоянной подписью **VizarT**, создайте ключ подписи:
```bash
keytool -genkeypair -v \
  -keystore my-upload-key.jks \
  -alias upload \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```
Закодируйте файл ключа в Base64 (без переносов строк):
- **Linux/macOS:** `base64 -w 0 my-upload-key.jks` (или `base64 -i my-upload-key.jks | tr -d '\n'`)
- **Windows (PowerShell):** `[Convert]::ToBase64String([IO.File]::ReadAllBytes("my-upload-key.jks"))`

Добавьте в **GitHub → Settings → Secrets and variables → Actions** следующие секреты:
- `KEYSTORE_BASE64` — строка Base64 из `my-upload-key.jks`
- `STORE_PASSWORD` — пароль хранилища ключей
- `KEY_PASSWORD` — пароль ключа `upload`

*(Не добавляйте `.jks`-файл в git-репозиторий!)* Если секреты не заданы, workflow соберёт готовый к установке APK с тестовой подписью.

### 3. Автоматический выпуск релиза с APK
Workflow `.github/workflows/android-release.yml` использует `./gradlew`, прогоняет unit-тесты и публикует APK в **GitHub Releases** при создании тега (или ручном запуске `workflow_dispatch`):
```bash
git tag v0.1.0-alpha
git push origin v0.1.0-alpha
```

---

## Локальная сборка / Build Locally

```bash
chmod +x gradlew
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
```

Для локальной релизной сборки с вашим ключом:
```bash
KEYSTORE_PATH=/path/to/my-upload-key.jks STORE_PASSWORD=... KEY_PASSWORD=... ./gradlew :app:assembleRelease
```
