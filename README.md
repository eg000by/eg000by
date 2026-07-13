# Hi, I'm Egor 👋

**English** · [Русский ниже](#привет-я-егор-)

I build practical web products end-to-end — from the booking form a student taps on
their phone to the payment webhook and the daily cron behind it.

## Featured project

### [zapis](https://github.com/eg000by/zapis) — tutoring bookings & CRM

A production service running daily with real students and real payments:

- 📅 **Google Calendar as the schedule's source of truth** — recurring bookings are
  `RRULE` events; cancellations, reschedules and payment-status colors are done with
  exception instances and `extendedProperties`, no duplicated scheduler state.
- 🤖 **The whole business is run from a Telegram bot** — confirmations with inline
  buttons, a full CRM (students, invoices, notes), morning digests, and opt-in service
  notifications for students.
- 💳 **Money done carefully** — integer kopecks, a pure "balance walk" that derives
  debt / paid-until / credit from one computation, idempotent auto-invoicing, and a
  YooKassa webhook that re-fetches payment status instead of trusting the notification.
- ✅ **141 scenario tests** over the real route handlers, powered by an in-memory fake
  of the Google Calendar API (recurrence expansion, `EXDATE`, exception semantics).

**Stack:** TypeScript · Next.js 14 (App Router) · PostgreSQL + Drizzle ORM ·
Telegram Bot API · Google Calendar API · YooKassa · Vitest · Vercel

---

# Привет, я Егор 👋

Делаю практичные веб-продукты целиком — от формы записи, которую ученик открывает с
телефона, до платёжного вебхука и утреннего крона за ней.

## Главный проект

### [zapis](https://github.com/eg000by/zapis) — запись на занятия и CRM репетитора

Боевой сервис, который каждый день работает с реальными учениками и оплатами:

- 📅 **Google Calendar — источник правды расписания**: повторяющиеся брони — события с
  `RRULE`; отмены, переносы и цвета оплат — инстансы-исключения и `extendedProperties`,
  без дублирующего состояния планировщика.
- 🤖 **Всё управление — из Telegram-бота**: подтверждения inline-кнопками, полная CRM
  (ученики, счета, заметки), утренние дайджесты и сервисные уведомления ученикам.
- 💳 **Аккуратные деньги**: целые копейки, «балансовый проход», из которого одним
  вычислением получаются долг / «оплачено до» / остаток, идемпотентные автосчета и
  вебхук ЮKassa, который перечитывает статус платежа вместо доверия уведомлению.
- ✅ **141 сценарный тест** поверх настоящих роутов на in-memory фейке Google Calendar
  API (развёртка повторов, `EXDATE`, семантика исключений).

**Стек:** TypeScript · Next.js 14 (App Router) · PostgreSQL + Drizzle ORM ·
Telegram Bot API · Google Calendar API · ЮKassa · Vitest · Vercel
