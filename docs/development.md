# Запуск из исходников и сборка

[Вернуться на главную](../README.md) · [Настройки приложения](settings.md)

## Запуск из исходников

Нужны Windows 10/11 или Linux и Python 3.10+. Для уведомлений Linux требуется `notify-send` из `libnotify-bin`/`libnotify`, для трея — `tkinter`, GUI-сессия (`DISPLAY` или `WAYLAND_DISPLAY`) и поддерживаемое `pystray` окружение.

Команды выполняются из папки проекта. Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

В Debian/Ubuntu при необходимости установите системные зависимости:

```bash
sudo apt install python3-tk libnotify-bin
```

Для изменения стандартных настроек скопируйте `config.example.json` в `config.json`:

```powershell
Copy-Item config.example.json config.json
```

В Linux используется `cp config.example.json config.json`. Дополнительные режимы запуска:

```powershell
python main.py --no-tray
python main.py --once
python main.py --config C:\InternetChecker\config.json
```

`--no-tray` запускает мониторинг в терминале; `--once` выполняет один цикл и завершает работу. В Linux команды аналогичны, обычно через `python3`; для конфига укажите путь Linux. Перед диагностическим запуском завершите уже работающую копию через **«Выход»**. Защита от второй копии использует mutex в Windows и файл блокировки в Linux.

## Сборка и выпуск

Сборка самостоятельного EXE для Windows:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_exe.ps1
```

Результат — `dist\InternetChecker.exe`.

Процесс [release.yml](../.github/workflows/release.yml) в GitHub Actions собирает EXE и публикует его в GitHub Release при отправке тега вида `vX.Y.Z`. Выпуск можно запустить вручную через **Actions → Release → Run workflow**, указав тег.

## Установка в автозапуск через PowerShell

Запустите скрипт из корня проекта:

```powershell
powershell -ExecutionPolicy Bypass -File .\install_startup.ps1
```

По умолчанию скрипт берёт `dist\InternetChecker.exe`. Готовый скачанный файл можно указать через `-SourceExe`:

```powershell
powershell -ExecutionPolicy Bypass -File .\install_startup.ps1 -SourceExe "$env:USERPROFILE\Downloads\InternetChecker.exe"
```

Скрипт останавливает старый процесс из Startup, удаляет устаревший `InternetChecker.lnk`, копирует EXE в автозагрузку и запускает приложение. Он также копирует локальный `.env` в `%LOCALAPPDATA%\InternetChecker`; путь к исходному файлу ключа задаётся через `-SourceEnvFile`. `config.json` скрипт не переносит.
