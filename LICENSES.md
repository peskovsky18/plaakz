# Лицензии и сторонние компоненты (LICENSES) — plaakz

*Статус документа: техническая инвентаризация компонентов. Юридическая применимость и достаточность уведомлений требуют оценки юриста.*

## Сайт `plaakz.peskovskii.com`

- Разметка, стили и скрипты (`index.html`, `styles.css`, `app.js`) и иконки `plaakz`: Александр Песковский (`work@peskovskii.com`).
- Внешние шрифты на сайт не загружаются; используются системные шрифты операционной системы (`-apple-system`, `Helvetica Neue`, `ui-monospace`).

## Встроенные компоненты приложения `plaakz.app`

1. **yt-dlp** (`Contents/Resources/engine/yt-dlp`)
   - Лицензия: **The Unlicense** (Public Domain).
   - Источник: https://github.com/yt-dlp/yt-dlp

2. **Deno** (`Contents/MacOS/bin/deno`)
   - Лицензия: **MIT License**.
   - Источник: https://github.com/denoland/deno

3. **FFmpeg** (`Contents/MacOS/bin/ffmpeg`)
   - Лицензия: **LGPL v2.1+** (пересобрано для Apple Silicon без `--enable-gpl` и `--enable-nonfree`, с поддержкой системных `VideoToolbox`, `AudioToolbox`, `SecureTransport`).
   - Исходный код FFmpeg: https://ffmpeg.org/download.html

4. **LAME (libmp3lame)** (статически в составе LGPL-сборки `ffmpeg` для кодирования MP3)
   - Лицензия: **LGPL v2.0+**.
   - Исходный код LAME: https://lame.sourceforge.io/
