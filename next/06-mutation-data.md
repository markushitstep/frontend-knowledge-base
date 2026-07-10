# Next.js — Mutations

# Что такое Mutation

Mutation — это любое изменение данных.

Например:

- создать запись;
- обновить запись;
- удалить запись;
- поставить лайк;
- отправить форму;
- login;
- logout.

В отличие от Data Fetching, где мы получаем данные, Mutation изменяет состояние приложения.

---

# Что используется для мутаций

В Next.js используются:

- Server Function
- Server Action
- fetch()
- Route Handler
- TanStack Mutation

Какой способ выбрать зависит от

- где находится база данных;
- кто вызывает изменение (Server или Client).

---

# Server Function

Server Function — асинхронная функция, которая всегда выполняется на сервере.

Для объявления используется директива

```tsx
"use server";
```

Server Function может

- обращаться к базе данных;
- выполнять fetch();
- работать с cookies();
- работать с headers();
- использовать секретные ключи;
- выполнять серверную бизнес-логику.

---

# Server Action

Server Action — это Server Function, которая вызывается из Client Component.

Например

```tsx
<form action={createPost}>
```

или

```tsx
<button formAction={deletePost}>
```

или

```tsx
onClick(async () => {
  await createPost();
});
```

Server Action всегда выполняется на сервере.

---

# fetch()

fetch() — обычный HTTP-запрос.

Сам fetch ничего не изменяет.

Он только отправляет HTTP-запрос на сервер.

Мутация происходит уже на сервере.

---

# Route Handler

Route Handler — HTTP API внутри Next.js.

Файл

```
app/api/.../route.ts
```

Используется когда Client Component необходимо обратиться к серверу через HTTP.

---

# TanStack Mutation

TanStack Mutation — инструмент для выполнения клиентских мутаций.

Сам ничего не изменяет.

Внутри чаще всего использует обычный fetch().

Предоставляет

- loading;
- error;
- retry;
- optimistic update;
- invalidateQueries();
- refetch.

---

# Client Component — получение данных

## Внешний Backend API

```
Client Component

↓

fetch()
```

или

```
Client Component

↓

TanStack Query
```

---

## Fullstack Next.js

```
Client Component

↓

fetch()

↓

Route Handler

↓

Database
```

или

```
Client Component

↓

TanStack Query

↓

Route Handler

↓

Database
```

Client Component не может обращаться к базе данных напрямую.

---

# Client Component — мутации

## Внешний Backend API

```
Client Component

↓

fetch()

↓

External Backend

↓

Database
```

или

```
Client Component

↓

TanStack Mutation

↓

fetch()

↓

External Backend

↓

Database
```

Используется если backend отдельный.

---

## Fullstack Next.js

### Рекомендуемый способ

```
Client Component

↓

Server Action

↓

Database
```

Используется если

- формы;
- create;
- update;
- delete;
- login;
- logout;
- не нужен публичный HTTP API.

---

### Через Route Handler

```
Client Component

↓

fetch()

↓

Route Handler

↓

Database
```

или

```
Client Component

↓

TanStack Mutation

↓

fetch()

↓

Route Handler

↓

Database
```

Используется если

- нужен обычный HTTP API;
- API использует мобильное приложение;
- API используют внешние сервисы;
- используется webhook.

---

# Server Component — мутации

## Внешний Backend API

```
Server Component

↓

Server Function

↓

fetch()

↓

External Backend

↓

Database
```

---

## Fullstack Next.js

```
Server Component

↓

Server Function

↓

Database
```

Server Component может обращаться к базе данных напрямую.

---

# Что выбрать

## Client Component

### Получение данных

| Архитектура       | Что использовать                                       |
| ----------------- | ------------------------------------------------------ |
| Внешний Backend   | fetch / TanStack Query                                 |
| Fullstack Next.js | fetch + Route Handler / TanStack Query + Route Handler |

---

### Мутации

| Архитектура                                         | Что использовать                  |
| --------------------------------------------------- | --------------------------------- |
| Внешний Backend                                     | fetch / TanStack Mutation         |
| Fullstack Next.js                                   | Server Action (рекомендуется)     |
| Fullstack Next.js + нужен HTTP API                  | fetch + Route Handler             |
| Fullstack Next.js + loading/cache/optimistic update | TanStack Mutation + Route Handler |

---

## Server Component

### Получение данных

| Архитектура       | Что использовать     |
| ----------------- | -------------------- |
| Внешний Backend   | fetch                |
| Fullstack Next.js | Прямой запрос к базе |

---

### Мутации

| Архитектура       | Что использовать                       |
| ----------------- | -------------------------------------- |
| Внешний Backend   | Server Function + fetch                |
| Fullstack Next.js | Server Function + прямой запрос к базе |

---

# После успешной мутации

После изменения данных интерфейс необходимо обновить.

Для этого используются

```tsx
revalidatePath();
```

или

```tsx
revalidateTag();
```

Также можно выполнить

```tsx
redirect();
```

---

# useActionState()

Используется вместе с Server Action.

Позволяет получать

- loading;
- ошибки;
- результат выполнения действия.

Чаще всего используется с формами.

---

# Главная шпаргалка

```
CLIENT COMPONENT

Получение данных

Внешний Backend
↓

fetch
или
TanStack Query

--------------------------------

Fullstack Next
↓

fetch
↓

Route Handler

или

TanStack Query
↓

Route Handler

========================================

CLIENT COMPONENT

Мутации

Внешний Backend
↓

fetch

или

TanStack Mutation

--------------------------------

Fullstack Next
↓

Server Action ✅

или

fetch
↓

Route Handler

или

TanStack Mutation
↓

Route Handler

========================================

SERVER COMPONENT

Получение данных

Внешний Backend
↓

fetch

--------------------------------

Fullstack Next
↓

Database

========================================

SERVER COMPONENT

Мутации

Внешний Backend
↓

Server Function
↓

fetch

--------------------------------

Fullstack Next
↓

Server Function
↓

Database
```

---

# Частые вопросы на собеседовании

- Что такое Mutation?
- Что такое Server Function?
- Что такое Server Action?
- Чем Server Function отличается от Server Action?
- Когда использовать Server Action?
- Когда использовать Route Handler?
- Почему Client Component не может обратиться к базе данных напрямую?
- Когда использовать TanStack Mutation?
- Когда использовать fetch()?
- Что делает useActionState()?
- Для чего нужны revalidatePath() и revalidateTag()?
