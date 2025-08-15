# BILLZ ↔ amoCRM (Free-tier) Scaffold

Готовый минимальный шаблон интеграции для бесплатных площадок (Render / Railway).

## 📦 Что внутри
- Node.js + Express сервер
- OAuth2 поток для amoCRM (`/auth/amo/start` → `/auth/amo/callback`)
- Хранилище токенов на SQLite (файл `data.sqlite`)
- Пример вызова amoCRM (`POST /demo/create-lead`)
- Заготовка клиента для BILLZ (`billzApi()`), базовый URL: `https://api-admin.billz.ai`

> Внимание: на бесплатных тарифах Render/Railway файловая система может пересоздаваться при деплое. Для надёжного хранения токенов рассмотрите бесплатную БД (например, бесплатный Postgres-аддон на платформе) и замените SQLite на Postgres.

## 🔧 Локальный запуск
1. Установите Node.js 18+.
2. Скопируйте `.env.example` → `.env` и заполните переменные.
3. Установите зависимости и запустите:
   ```bash
   npm install
   npm start
   ```
4. Откройте `http://localhost:$PORT/health` (по умолчанию `:3000`).

## 🔑 Настройка amoCRM (OAuth2)
1. В amoCRM создайте **Интеграцию** (Настройки → Интеграции → Создать).
2. Укажите **Redirect URI**: `https://<ваш-домен>/auth/amo/callback` (или локально `http://localhost:3000/auth/amo/callback`).
3. Скопируйте `client_id`, `client_secret`.
4. В `.env` заполните:
   - `AMO_BASE_URL` (пример: `https://mycompany.amocrm.ru`)
   - `AMO_CLIENT_ID`, `AMO_CLIENT_SECRET`, `AMO_REDIRECT_URI`

Авторизация:
- Перейдите по `GET /auth/amo/start` → вы попадёте на amoCRM, подтвердите доступ.
- После редиректа сервер сохранит токены в SQLite.

## 🔐 BILLZ
- Укажите `BILLZ_API_KEY` в `.env`.
- Вызов тестового роута (после замены пути на реальный из документации): `GET /demo/billz/ping`

## 🚀 Деплой на Render (Free)
1. Залейте этот проект в GitHub репозиторий.
2. Войдите в Render → **New +** → **Web Service** → выберите репозиторий.
3. Build Command: `npm install`
4. Start Command: `npm start`
5. В **Environment** добавьте переменные из `.env`.
6. Дождитесь статуса **Live**, откройте URL сервиса:
   - Проверьте `/health`
   - Пройдите `/auth/amo/start`

### Поддержка "онлайн" работы и CRON
- На бесплатном плане можно использовать внешний планировщик (например, cron-job.org) → раз в 15–30 минут бить `POST /jobs/refresh` с заголовком `x-cron-secret: <CRON_SECRET>`.
- Для того, чтобы приложение не "засыпало", используйте внешний "пингер" (например, UptimeRobot) и раз в 5 минут пингуйте `/health`.

## 🚀 Деплой на Railway (Free-ish)
1. Импортируйте репозиторий в Railway → **New Project** → **Deploy from GitHub repo**.
2. В **Variables** добавьте переменные окружения.
3. (Опционально) Добавьте **PostgreSQL** плагин и перепишите хранение токенов на Postgres.
4. Откройте сервисный домен → проверьте `/health`, затем `/auth/amo/start`.

## 🧪 Быстрые проверки
- `GET /health` → `{ ok: true }`
- Авторизуйтесь в amoCRM, затем:
  ```bash
  curl -X POST https://<ваш-домен>/demo/create-lead -H "Content-Type: application/json" -d '{ "name": "Test lead", "price": 1000 }'
  ```

## 🗺️ Как развивать дальше
- Добавить реальные эндпоинты BILLZ (заказы/остатки/товары) в `billzApi()`.
- Настроить вебхуки (Создание заказа в BILLZ → сделка в amoCRM).
- Реализовать маппинг полей.
- Перенести хранилище токенов в внешнюю БД (Postgres/Redis).

## ⚠️ Примечания
- Хранение токенов в файле подходит для прототипа. Для продакшена используйте БД.
- Бесплатные тарифы часто "усыпляют" сервисы. Включите внешние пинги/CRON.
- Никому не передавайте `.env`. В репозиторий загружайте только `.env.example`.
