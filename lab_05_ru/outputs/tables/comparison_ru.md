| Модель / ревизия | WER | CER | Аудио, с | Инференс, с | RTF | Устройство / точность | Параметры декодирования | Статус |
|---|---:|---:|---:|---:|---:|---|---|---|
| large-v3-turbo / default | 0.0529 | 0.0144 | 8993.82 | 635.60 | 0.0707 | cuda / float16 | `{"beam_size": 5, "language": "ru"}` | завершён |
| nvidia/nemotron-3.5-asr-streaming-0.6b / default | 0.1378 | 0.0562 | 8993.82 | 656.80 | 0.0730 | cuda / float16 | `{"mode": "offline", "target_lang": "ru-RU"}` | завершён |
| ai-sage/GigaAM-v4 / rnnt | 0.0803 | 0.0441 | 8993.82 | 349.92 | 0.0389 | cuda / float16 | `{"language": "ru", "revision": "rnnt"}` | завершён |
