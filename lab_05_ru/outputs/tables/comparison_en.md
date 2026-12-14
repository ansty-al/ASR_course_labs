| Модель / ревизия | WER | CER | Аудио, с | Инференс, с | RTF | Устройство / точность | Параметры декодирования | Статус |
|---|---:|---:|---:|---:|---:|---|---|---|
| large-v3-turbo / default | 0.0517 | 0.0222 | 6387.90 | 472.49 | 0.0740 | cuda / float16 | `{"beam_size": 5, "language": "en"}` | завершён |
| nvidia/nemotron-3.5-asr-streaming-0.6b / default | 0.1132 | 0.0631 | 6387.90 | 355.27 | 0.0556 | cuda / float16 | `{"mode": "offline", "target_lang": "en-US"}` | завершён |
| ai-sage/GigaAM-v4 / rnnt | 0.0840 | 0.0481 | 6387.90 | 251.32 | 0.0393 | cuda / float16 | `{"language": "en", "revision": "rnnt"}` | завершён |
