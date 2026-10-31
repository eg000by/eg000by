# Hi, I'm Egor 👋

**English** · [Русский ниже](#привет-я-егор-)

I build web products end-to-end — frontend, backend, bots, payments, analytics — ship
them to production and keep them running for real users.

## Projects

- **[zapis](https://github.com/eg000by/zapis)** — tutoring bookings & CRM, in daily
  production use since July 2026 with real students and real payments. Google Calendar
  as the schedule's source of truth, the whole business run from a Telegram bot, group
  lessons with per-student billing, SBP/YooKassa payments with an idempotent webhook.
  441 Vitest tests (incl. property-based checks of the balance model) + 33 Playwright
  e2e, encrypted weekly DB backups in CI. Features are kept or cut by usage data.
  *Next.js · TypeScript · PostgreSQL · Drizzle*
- **[оГород / samara-go](https://github.com/eg000by/samara-go)** — location-based farm
  game on the real map of St. Petersburg: seeds spawn around you and are picked up
  Pokémon-GO-style, distance is verified server-side with PostGIS, every action feeds a
  BI dashboard (DataLens). Built around free-tier limits.
  [Play](https://samara-go.web.app). *React · FastAPI · PostGIS · Supabase*
- **[Egorii / music-quiz](https://github.com/eg000by/music-quiz)** — free real-time music
  quiz (guess the track and the year): solo, with friends or quick match, with no
  backend of its own — Firestore realtime, App Check, strict CSP.
  [egorii.fun](https://egorii.fun). *React · Firebase*
- **[muwa](https://github.com/eg000by/muwa)** — website for a Samara coffee shop: daily
  showcase, takeaway pre-orders with QR pickup, gift certificates, live stop-list sync
  with the POS. *Next.js · Tailwind*

**Stack:** TypeScript · React / Next.js · Node.js · Python (FastAPI) · PostgreSQL /
PostGIS · Drizzle / SQLAlchemy · Firebase / Supabase · Vitest / Playwright / pytest ·
Docker · GitHub Actions · Vercel / Render

---

# Привет, я Егор 👋

Делаю веб-продукты целиком — фронтенд, бэкенд, боты, оплаты, аналитика, — довожу их
до продакшена и поддерживаю для реальных пользователей.

## Проекты

- **[zapis](https://github.com/eg000by/zapis)** — запись на занятия и CRM репетитора,
  каждый день в бою с июля 2026 — с реальными учениками и оплатами. Google Calendar
  как источник правды расписания, весь бизнес — из Telegram-бота, групповые занятия с
  оплатой у каждого своей, СБП/ЮKassa с идемпотентным вебхуком. 441 тест Vitest (в том
  числе property-based проверки модели баланса) + 33 e2e на Playwright, шифрованные
  еженедельные бэкапы БД в CI. Функции остаются или уходят по данным использования.
  *Next.js · TypeScript · PostgreSQL · Drizzle*
- **[оГород / samara-go](https://github.com/eg000by/samara-go)** — геолокационная
  игра-ферма на реальной карте Санкт-Петербурга: семена собираются рядом с игроком
  (как в Pokémon GO), дистанцию проверяет сервер через PostGIS, каждое действие уходит
  в BI-дашборд (DataLens). Спроектирована вокруг ограничений бесплатных тарифов.
  [Играть](https://samara-go.web.app). *React · FastAPI · PostGIS · Supabase*
- **[Egorii / music-quiz](https://github.com/eg000by/music-quiz)** — бесплатная
  музыкальная викторина в реальном времени (угадай трек и год): соло, с друзьями или
  быстрый матч, без собственного бэкенда — Firestore realtime, App Check, строгий CSP.
  [egorii.fun](https://egorii.fun). *React · Firebase*
- **[muwa](https://github.com/eg000by/muwa)** — сайт самарской кофейни: витрина дня,
  предзаказ «с собой» с QR-получением, сертификаты, стоп-лист в реальном времени из
  кассовой системы. *Next.js · Tailwind*

**Стек:** TypeScript · React / Next.js · Node.js · Python (FastAPI) · PostgreSQL /
PostGIS · Drizzle / SQLAlchemy · Firebase / Supabase · Vitest / Playwright / pytest ·
Docker · GitHub Actions · Vercel / Render
