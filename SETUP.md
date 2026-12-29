# Настройка / Setup

## Подключение к своему Dot

1. В ChatGPT проверьте, что вашему персональному Dot доступна [почта Dotmail](https://learn.chatgpt.com/docs/dots/channels#email-your-dot). Проверьте отправку обычного тестового письма со своего подтверждённого адреса.
2. В Dot Voice укажите **свой** адрес Dotmail. Имя помощника и команды можно менять.
3. Для отправки команд нужен индивидуальный HTTPS Google Apps Script, который запускается от владельца его почтового аккаунта, отправляет письма только на фиксированный адрес Dotmail и требует подписи запросов. При настройке не давайте приложению пароль Gmail, ChatGPT, широкий доступ к почте или существующие секреты. Скопируйте случайный ключ сопряжения из приложения непосредственно в свойства своего скрипта, не в чат и не в публичный репозиторий.
4. Проверьте мост кнопкой «Проверить мост без отправки письма», затем выполните ручной тест, чтобы убедиться, что ответ появился у вашего Dot.
5. Включите голосовое ожидание и разрешите микрофон. Произнесите имя и команду, дождитесь распознавания и подтвердите отправку.

На текущем этапе настройка личного моста требует помощи вашего Dot или разработчика; единого общего сервера нет. Не копируйте чужую конфигурацию. Если Dotmail не доступен, голосовые команды не могут быть автоматически доставлены.

## Bridge protocol for developers and agents

Build and deploy **one private owner-specific bridge**, not a shared relay. The app accepts an HTTPS Apps Script deployment URL matching the /macros/s/…/exec route; use a fixed recipient owned by the user. The bridge accepts JSON via POST: v (1), ts (Unix seconds), nonce (UUID), op ("ping" or "send"), command (empty for ping), sig (lowercase hex HMAC-SHA256). The canonical string is the newline-separated sequence v, ts, nonce, op, command, with no trailing separator. Sign with the 64-character random hex pairing key as UTF-8 text. Verify constant-time, reject expired timestamps (>90s), check nonces and enforce rate limits (3 sends/minute, 30/day in prototype). Limit the command to 2000 characters. After acceptance, return JSON {"ok":true,"code":"pong"} for ping or {"ok":true,"code":"accepted"} for mail. For failure, return {"ok":false,"code":"unauthorized"} or an appropriate non-sensitive code. Use MailApp.sendEmail with the fixed recipient and a send-only scope; do not grant access to inbox contents. Do not log keys, transcripts or request bodies. Mail is sent only after valid authentication and explicit app confirmation.

Never paste the pairing key into a public issue, repository, chat, or another person's bridge. The user must personally authorize and configure their deployment. Reply delivery is handled by their Dot, not by the Android app. There is no official general-purpose personal Dot API assumed by this project.

## Models / Модели

Starting with v0.1.5, choose and download models separately. Standard Vosk is about 46 MB to download; GigaAM accurate mode uses both Vosk for the wake gate and GigaAM for refinement (approximately 242 MB). Previously installed models are reused. Manual input mode requires no speech model. A matching model ZIP can also be imported. A custom trusted Vosk/Kaldi ZIP must contain the required acoustic model, config and graph and fit the 512 MiB expanded-size limit. Arbitrary ONNX models are not supported. The first pass remains lightweight; the optional second pass can verify a narrowly gated uncertain wake candidate, but it must match an approved name and action before confirmation. Microphone data is not sent to the model provider.
