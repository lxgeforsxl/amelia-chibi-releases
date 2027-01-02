# Amelia Chibi Overlay v1.3.1 — Установка / Installation

## 🇷🇺 Русский

### Важно
Для **новой установки** скачивайте полный архив **`AmeliaChibi_v1.3.1.zip`**, а **не** одиночный файл `AmeliaChibiOverlay.exe`.
Отдельный `.exe` нужен только для встроенного автообновления (или ручной замены в уже распакованной папке).

### Быстрый старт
1. Скачайте `AmeliaChibi_v1.3.1.zip` со страницы релиза на GitHub.
2. Распакуйте архив целиком в любую удобную папку (например, `C:\AmeliaChibi\`).
3. Запустите `AmeliaChibiOverlay.exe`.
4. При первом запуске откроется проверка среды и создастся `first_run.ok`.
5. Подробное описание настроек и горячих клавиш доступно в `ИНСТРУКЦИЯ.html` и `README_OVERLAY.md`.

### Как добавить свою музыку (новое в v1.3.1)
1. Откройте папку с музыкой одним из способов:
   - Иконка в трее → **«Музыка»** → **«Открыть папку с музыкой…»**
   - Радиальное меню → **«Общение»** → **«Музыка»** → **«Папка с музыкой»**
2. Положите файлы `.mp3` или `.wav` в подпапки настроений (`music\upbeat\`, `music\newyear\`, `music\chill\`) или прямо в корень `music\`.
3. Перезапускать программу не нужно.

### Обновление с предыдущей версии
- При включённом `autoCheckUpdates: true` программа сама предложит обновиться до `1.3.1` (или вручную: меню трея → **«Проверить обновления…»**).
- Также можно вручную заменить `AmeliaChibiOverlay.exe` в вашей текущей папке, сохранив `dialog_config.json`, `dialog_history.json` и папки с музыкой/ассетами.

### Проверка целостности (SHA-256)
```text
DD4A0D7939E69D01E2D961933D0DE8D8A3BF1BAA06E06EAE255B412A3093BE0F  AmeliaChibiOverlay.exe
```

### Требования
- Windows 10 / 11 (x64)
- .NET Framework 4.x (обычно уже встроен в Windows)

---

## 🇬🇧 English

### Important
For a **fresh installation**, download the full **`AmeliaChibi_v1.3.1.zip`** archive, **not** the standalone `AmeliaChibiOverlay.exe`.
The standalone `.exe` is intended only for the built-in auto-updater (or manual replacement inside an existing installation folder).

### Quick Start
1. Download `AmeliaChibi_v1.3.1.zip` from the GitHub Releases page.
2. Extract the entire archive into any folder (e.g., `C:\AmeliaChibi\`).
3. Run `AmeliaChibiOverlay.exe`.
4. On first launch, an environment check runs and creates `first_run.ok`.
5. Refer to `README_OVERLAY.md` and `ИНСТРУКЦИЯ.html` for full configuration and hotkey documentation.

### Adding Local Music (New in v1.3.1)
1. Open the local `music\` folder via:
   - System tray icon → **«Музыка»** → **«Открыть папку с музыкой…»**
   - Radial menu → **«Общение»** → **«Музыка»** → **«Папка с музыкой»**
2. Drop `.mp3` or `.wav` files into mood subfolders (`music\upbeat\`, `music\newyear\`, `music\chill\`) or directly into `music\`.
3. No restart required.

### Updating from an Earlier Version
- With `autoCheckUpdates: true`, the overlay notifies you automatically (or trigger manually via tray menu → **«Проверить обновления…»**).
- You can also manually replace `AmeliaChibiOverlay.exe` inside your existing folder while keeping your `dialog_config.json`, `dialog_history.json`, and media folders.

### Integrity Check (SHA-256)
```text
DD4A0D7939E69D01E2D961933D0DE8D8A3BF1BAA06E06EAE255B412A3093BE0F  AmeliaChibiOverlay.exe
```

### Requirements
- Windows 10 / 11 (x64)
- .NET Framework 4.x (built into Windows)
