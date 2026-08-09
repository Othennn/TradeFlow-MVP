# TradeFlow MVP

Криптотрейдингова веб-станція на React + Vite. Використовує публічний Binance API, Lightweight Charts та локальне збереження налаштувань.

```bash
npm install
npm run dev
```

AI працює у fallback-режимі без ключа. Для моделі вкажіть `VITE_AI_PROXY_URL` у `.env.local`: ключ OpenAI має залишатися на сервері proxy.

Це MVP для paper trading. Реальні ордери не надсилаються, backtest не враховує комісії та прослизання. NFA — Not Financial Advice.
