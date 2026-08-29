# RE:FIX CRM v5 — PostgreSQL / Render Ready

CRM сервисного центра с заказами, ролями сотрудников, процентами мастеров, кассой и журналом действий.

## Роли

- **MANAGER / Руководитель** — полный доступ, касса, списания, команда, создание администраторов/старших мастеров/мастеров.
- **ADMIN / Администратор** — работа с заявками и создание обычных мастеров в рамках разрешений.
- **SENIOR_MASTER / Старший мастер** — видит только назначенные ему заявки.
- **MASTER / Мастер** — видит только назначенные ему заявки.

## Проценты мастеров

- до 3 500 ₽ — 30%;
- 3 501–8 000 ₽ — 40%;
- 8 001–11 999 ₽ — 45%;
- от 12 000 ₽ — 50%.

Запчасти учитываются отдельно от выплаты мастеру.

## Production-архитектура

```text
Пользователь
    ↓ HTTPS
Render Web Service (Next.js)
    ↓ Prisma
Render PostgreSQL
```

В этой версии SQLite удалён из production-конфигурации.

## Быстрый deploy

Подробная инструкция: [`RENDER_DEPLOY_RU.md`](./RENDER_DEPLOY_RU.md).

Коротко:

1. загрузить проект в GitHub;
2. Render → **New → Blueprint**;
3. выбрать репозиторий;
4. заполнить имя, телефон и пароль первого руководителя;
5. Deploy Blueprint;
6. открыть полученный `*.onrender.com` адрес.

`render.yaml` автоматически создаёт web service и PostgreSQL, связывает `DATABASE_URL` и генерирует `JWT_SECRET`.

## Команды

```bash
npm install
npm run dev
npm run build
npm run check
npm run db:migrate
npm run db:seed
npm run db:status
npm run start:render
```

Для локальных Prisma-команд нужен PostgreSQL `DATABASE_URL`.

## Health check

```text
GET /api/health
```

Успешный ответ:

```json
{"ok":true,"database":"connected"}
```

## Безопасность

- production требует `DATABASE_URL`;
- production требует `JWT_SECRET`;
- сессионная cookie `HttpOnly`, `SameSite=Lax`, а в production также `Secure`;
- seed не перезаписывает существующего руководителя;
- повышенные роли защищены серверными проверками;
- мастер получает только собственные заявки на уровне API.

## Free Render

`render.yaml` использует Free-планы только для первого тестового запуска. Бесплатная PostgreSQL Render истекает через 30 дней, поэтому для постоянной эксплуатации базу нужно перевести на постоянный тариф до истечения этого срока.
