# Downloads / Установка

[Official Google Drive folder](https://drive.google.com/drive/folders/1nYiUypaL3fJm9beJsvKc8KoW8FbCUWUk) · [GitHub release](https://github.com/Khach70/Constitution-AI/releases/tag/v2.0.16)

Access to installer files is controlled by the owner. Request access through the folder interface if needed.

1. Download Setup.exe, all seven BIN files and SHA256SUMS.txt into one directory.
2. Verify each file against SHA256SUMS.txt using `Get-FileHash -Algorithm SHA256` in PowerShell.
3. Keep the parts together and run the Setup.exe file. Google Chrome is preferred. Microsoft Edge is the fallback.
4. Launch from the installed shortcut. Use the application's shutdown button.

Скачайте установщик, семь частей BIN и SHA256SUMS.txt в одну папку. Сверьте SHA-256 каждого файла. Запустите Setup.exe. Chrome предпочтителен, Edge служит резервным браузером. Для завершения используйте кнопку приложения.

[Руководство пользователя](../docs/USER_MANUAL_RU.pdf)

## Скачивание большого установочного комплекта

Официальный каталог:

[Google Drive — Constitution AI 2.0 GLOBAL](https://drive.google.com/drive/folders/1nYiUypaL3fJm9beJsvKc8KoW8FbCUWUk)

Общий размер установочных файлов составляет
11 920 259 942 байта (около 11,92 ГБ).

Скачайте EXE, семь файлов BIN и SHA256SUMS.txt
в одну папку.

В зависимости от скорости соединения скачивание
может занять от нескольких десятков минут
до нескольких часов.

При прерывании соединения:

1. Не удаляйте успешно скачанные файлы.
2. Продолжите передачу, если используемый инструмент
   поддерживает возобновление.
3. При необходимости повторно скачайте только
   незавершённые или повреждённые файлы.
4. Проверьте SHA-256 всех восьми установочных файлов
   по SHA256SUMS.txt.
5. Запускайте EXE только после успешной проверки.

### Альтернативное скачивание через Rclone

Rclone может использоваться для передачи больших
файлов Google Drive при наличии настроенного
подключения и разрешения владельца.

Официальный сайт: https://rclone.org/

При повторном копировании с проверкой контрольных
сумм корректно скачанные файлы можно пропустить.
Возобновление передачи отдельного незавершённого
файла зависит от инструмента и протокола.

При загрузке исследовательских материалов объёмом
447,86 МБ через Rclone была получена средняя
скорость около 3,60 МБ/с.

Это измерение исходящей передачи, а не гарантия
скорости скачивания установщика.

После установки приложение предназначено для
автономной работы.

## Large installer downloads — English

Download the EXE, all seven BIN files and SHA256SUMS.txt
into the same directory.

Keep completed files if a transfer is interrupted.
Resume incomplete transfers when supported, or
download incomplete files again.

Verify all eight installer files against SHA256SUMS.txt
before running the EXE.

Rclone is an optional transfer tool for users with
authorized Google Drive access. Download speed and
partial-file resume support are not guaranteed.

