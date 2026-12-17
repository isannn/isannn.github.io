# Сессия 2026-10-21: Rebrain webinar 1909 — скачивание, транскрибация, самари

## Что сделано

- Скачан защищённый вебинар `my.rebrainme.com/video/1909` (Hermes как личный инструмент, 1:27:52, 1080p)
- Скачана презентация спикера (PDF, 27 слайдов)
- Два полных транскрипта: Whisper large-v3 и GigaAM v3
- Собрана визуальная сводка `summary/index.html` (слайды + кадры из видео, TOC, лайтбокс)

## Извлечение видео (что сработало)

1. `PUT https://my.rebrainme.com/api/v2/auth` → Bearer-токен
2. `GET /api/v2/videos/1909` → плеер `play.rebrainme.com/scD0FNVZ` (Boomstream, HLS + AES-128)
3. В `window.boomstreamConfig` — `EXT-X-MEDIA-READY`, через XOR с `bla_bla_bla` получается endpoint, отдающий ключ+IV
4. Плейлист: 880 сегментов по ~6 с, AES-128-CBC
5. Скачал и расшифровал каждый `.ts` питоном (`cryptography`), склеил, remux ffmpeg → `rebrain_1909.mp4`

### Не сработало
- `yt-dlp` на Boomstream — нет экстрактора, generic не берёт
- `ffmpeg -i chunklist_fixed.m3u8` с локальным ключом — «Invalid data» (ffmpeg не разобрал локальный m3u8+crypto); ручное AES-дешифрование надёжнее

## Транскрибация — главный блок

### Whisper (faster-whisper large-v3) — сработало

- venv `hermes-agent` (`C:\Users\isan\AppData\Local\hermes\hermes-agent\venv`), faster-whisper 1.2.1
- **Грабля**: `cublas64_12.dll not found` — ctranslate2 4.8 требует CUDA 12. На машине её несёт Ollama (`...cuda_v12` lib dir). Решение: прописать этот каталог в `PATH` процесса (не `os.add_dll_directory` — не сработало)
- GPU RTX 3080: ~7.4× realtime, 88 мин аудио ≈ 12 мин
- `language="ru"` обязателен — без него Whisper иногда «слышит» английский и пишет глоссолалию
- Результат: `rebrain_1909_transcript.txt`, 1532 сегмента
- Слабости: почти без пунктуации; теряет дроби/единицы («0.9 млрд»→«9 миллиард», «1.86»→«186»); англ. термины фонетизирует («Markdown»→«макдаун», «llama.cpp»→«LAMA CVP», «OvisOCR2»→«OVSCR»)

### GigaAM v3 (ai-sage/GigaAM-v3, e2e_rnnt) — сработало, и быстро

- Системный Python 3.11, CPU only. 240M параметров, MIT
- Загрузка: `AutoModel.from_pretrained("ai-sage/GigaAM-v3", revision="e2e_rnnt", trust_remote_code=True)`, затем `model.transcribe(wav)`
- **~13× realtime на CPU** — весь ролик за ~400 с, с пунктуацией и нормализацией текста
- Сильнее Whisper на цифрах/единицах («0,9 млрд», «906 МБ», «ноль и 69 тысячных» — всё верно), слабее на англ. базвордах («McDoun», «lama CB», «MVike» — фонетизирует агрессивнее)
- Вывод: для русской техречи хорош, для жаргон-нагруженного контента — лучше прогонять обе модели и сверять

### Грабли GigaAM (важно для переиспользования)

- `model.transcribe()` ест только ≤25 с аудио (`LONGFORM_THRESHOLD`)
- `transcribe_longform()` требует `HF_TOKEN` (тянет гейтованную `pyannote/segmentation-3.0`) — токен пользователя работает
- `torchaudio 2.1` несовместима с `torch 2.10` (DLL) → обновил до `torchaudio==2.10.0` с pytorch cpu index
- `torchcodec 0.17` тоже несовместим с torch 2.10 (`libtorchcodec_image.dll` не грузится) → **обход**: не передавать путь к файлу, а давать pyannote waveform в памяти `{"waveform": t, "sample_rate": 16000}`; wav читать через `scipy.io.wavfile`
- Рабочий скрипт longform: `_gigaam_longform.py` (своя сборка чанков из VAD-регионов, 663 региона → 302 чанка)
- Без pyannote работает нарезка по тишине через `ffmpeg silencedetect` (скрипт `_gigaam_full.py`) — качество текста идентичное, границы чуть грубее

## TelePilot (devin_main_bot)

- Бот не завис — завис **prompt-turn** внутри живого `devin.exe acp` (PID был жив, дочерних процессов нет). Watchdog смотрит heartbeat event-loop'а → такое зависание не ловит. Лечится `/cancel` + повтор
- Бот дошёл до HLS+ключа сам, упал на кривой командной строке ffmpeg

## Артефакты (всё в `downloads\`)

| Файл | Что |
|---|---|
| `rebrain_1909.mp4` | полное видео, 234 МБ |
| `rebrain_1909_16k.wav` | аудио 16k mono для ASR |
| `rebrain_1909_slides.pdf` | презентация |
| `rebrain_1909_transcript.txt` | Whisper large-v3 |
| `rebrain_1909_transcript_gigaam_lf.txt` | GigaAM v3 + pyannote VAD (основной для сверки) |
| `rebrain_1909_transcript_gigaam.txt` | GigaAM v3, нарезка по тишине |
| `summary/index.html` | итоговая визуальная сводка |
| `summary/slides/` | 27 PNG слайдов |
| `summary/frame_*.jpg` | кадры из видео (демо сайта, спикер) |
| `_gigaam_test.py`, `_gigaam_full.py`, `_gigaam_longform.py` | рабочие скрипты транскрибации |
