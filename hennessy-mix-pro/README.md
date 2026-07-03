# Hennessy Mix Pro

3D фестивальная игра «собери коктейль по пропорциям». Работает в браузере (десктоп и мобильный).

## Запуск локально
Просто откройте `index.html` в браузере — сервер не обязателен.

## Деплой на Railway

### Способ 1: через GitHub (проще всего)
1. Создайте новый репозиторий на github.com и загрузите туда эти файлы (Add file → Upload files)
2. На railway.com: **New Project → Deploy from GitHub repo** → выберите репозиторий
3. Railway сам определит Node.js и запустит `npm start`
4. В настройках сервиса: **Settings → Networking → Generate Domain** — получите публичную ссылку

### Способ 2: через Railway CLI
```
npm i -g @railway/cli
railway login
cd hennessy-mix-pro
railway init
railway up
railway domain
```
