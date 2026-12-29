# Dot Voice

**Голосовой вызов персонального ChatGPT Dot на Android / Hands-free voice commands for your personal ChatGPT Dot on Android**

Неофициальный проект, экспериментальная версия. Распознавание речи выполняется на телефоне; подтверждённые текстовые команды передаются вашему Dot через индивидуальный почтовый мост. Ответы остаются в личном ChatGPT.

[English](#english) · [Releases / Скачать](https://github.com/Epsiridan/dot-voice-releases/releases) · [Настройка / Setup](SETUP.md) · [Безопасность / Security](SECURITY.md) · [Изменения / Changelog](CHANGELOG.md)

### Что умеет
- Настраиваемое имя помощника, варианты произношения и калибровка.
- Локальное голосовое ожидание с видимым индикатором, подтверждение или отмена команды.
- Выбор и отдельная загрузка Vosk, точной GigaAM и импорт совместимых моделей Vosk.
- Ручной ввод и диагностика, проверка обновлений и скачивание подписанных APK.

### Установка

1. Скачайте подписанный APK из Releases. Поддерживаются Android 8+ и современные архитектуры ARM/x86; отдельные устройства ещё требуют проверки.
2. Установите приложение, выберите режим и загрузите нужные модели отдельно. Разрешите микрофон только для голосового режима.
3. Подключите **собственный** Dotmail и личный почтовый мост по инструкции [SETUP.md](SETUP.md).
4. Проверьте соединение, затем активируйте ожидание и подтвердите тестовую команду.

Обновления устанавливаются поверх предыдущей версии; подтверждение установки выполняет Android. Приложение не требует пароля или API-ключа ChatGPT, не заменяет официальный клиент и не читает историю переписок. Доступность Dotmail зависит от аккаунта. Это тестовые сборки: точность и скорость моделей зависят от устройства.

## English

Dot Voice is an independent Android companion for personal ChatGPT Dots. It recognizes speech on-device, defaults to explicit confirmation for each voice command (with opt-in immediate or notification-countdown modes) and relays validated text to the owner's Dotmail address through a personal bridge. Replies stay in ChatGPT. The optional GigaAM model runs locally; no audio is uploaded.

The Pocket Observatory interface has Air, Connection, and Settings. Version 0.1.9 fixes an Android 17 launch regression and retains the refactored architecture, safe model switching, optional automatic listening, three delivery modes, and encrypted last-five command history. It has been tested on a physical Android 17 device. Download the signed APK from [Releases](https://github.com/Epsiridan/dot-voice-releases/releases), then follow [Setup](SETUP.md). See [Security](SECURITY.md) and [Changelog](CHANGELOG.md). This repository hosts public test builds and documentation only; application source is not published here. Dot Voice is not affiliated with or endorsed by OpenAI.
