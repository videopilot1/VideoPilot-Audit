# AUDIT_HISTORY

## Хронология сохранённых проверок

### Предыдущая рабочая функциональность

- Пользователь подтвердил, что предыдущая локальная версия запускалась из
  PowerShell через проектное окружение.
- Предыдущая версия работала с DaVinci Resolve и передавала монтажный проект.
- Предыдущая основная проблема была связана с анализом видеоматериала.
- Предыдущая работа с Ollama требовала локальный сервер и обнаружение модели,
  но автоматический запуск сервера не является подтверждённым прежним поведением.

### История разработки

- Каталог, ffprobe metadata, technical analysis и cache были реализованы.
- Vision и Semantic добавлены с версионированными попытками и сохранением
  данных.
- Миграции 9 и 10 добавили attempt history для analysis и Semantic.
- Semantic current result не был стабильно подтверждён live.
- Unified search и montage plan были реализованы поверх существующей schema
  10 с synthetic test coverage.
- FCPXML Timeline и Bin/Subclips export были реализованы.
- Portable build был создан как отдельный артефакт и не является текущей
  целью локальной работы.

### Подтверждённые live-проверки

- Pilot clip: 300.842208 s, 31 frame, реальный FFmpeg extraction.
- Desktop offscreen/Qt playback проверял воспроизведение и seek.
- SQLite: integrity ok, foreign key check clean.
- Local Ollama tags и несколько установленных моделей были обнаружены.
- Resolve Studio 21.2.0.6 подключался через official API.
- Full suite ранее reported 169 passed.

### Неподтверждённые результаты

- Точный процесс реального открытия Desktop в текущем dirty state.
- Реальная проблема import selected file и disappearance tree.
- Реальная fresh-start SQLite initialization через Desktop.
- Фактический полный cycle technical -> Vision -> Semantic.
- Реальный import FCPXML и native `.drb`.
- Автоматическое lifecycle Ollama.
- Полная factual quality model output.
- Whisper.cpp live transcription.

### Известные возможные причины для полного аудита

- Пути и project root.
- SQLite startup.
- Difference ordinary Python versus PyInstaller.
- Qt signals/threads/model refresh.
- Модели данных и fingerprint.
- FFmpeg/ffprobe discovery.
- Resolve worker bridge.
- Изменения в desktop и catalogue architecture.

Эти пункты являются направлениями аудита, а не доказанными причинами.
