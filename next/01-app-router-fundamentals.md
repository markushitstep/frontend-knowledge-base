# 01. Next.js App Router Fundamentals

## Что такое Next.js

### Определение

Next.js — это React Framework, расширяет возможности React. Он добавляет файловую маршрутизацию, Server Components, серверный рендеринг (SSR), статическую генерацию (SSG), API Routes, кэширование, оптимизацию изображений и другие возможности.

### Для чего используется

- SSR
- SSG
- ISR
- SEO
- Fullstack React приложения
- Оптимизация производительности
- Удобная файловая архитектура

---

# Что такое App Router

App Router — система файловой маршрутизации Next.js, основанная на каталоге `app`.
Маршруты определяются структурой папок и специальными файлами.

App Router поддерживает современные возможности React:

- Server Components
- Streaming
- Suspense
- Server Actions
- Nested Layouts
- Route Groups

---

# Отличия App Router от Pages Router

Pages Router

```text
pages/about.tsx

↓

/about
```

App Router

```text
app/about/page.tsx

↓

/about
```

URL одинаковый.

Главное отличие заключается не в маршрутизации, а в архитектуре. Все компоненты в pages — Client Components.

App Router позволяет хранить рядом со страницей специальные файлы:

- layout.tsx
- template.tsx
- loading.tsx
- error.tsx
- not-found.tsx
- route.ts

Благодаря этому каждая страница может иметь собственный жизненный цикл и собственную инфраструктуру.

--

# Структура проекта

## app

Основной каталог App Router.

Именно здесь располагаются страницы приложения и специальные файлы маршрутизации.

---

## src

Необязательная папка.

Используется исключительно для организации исходного кода.

Работают одинаково:

```
app/
```

и

```
src/app/
```

---

## public

Хранилище статических файлов.

Например:

- favicon.ico
- robots.txt
- logo.png
- video.mp4

Файлы доступны напрямую по URL.

---

## next.config

Конфигурация самого Next.js.

Здесь настраиваются:

- redirects
- rewrites
- images
- headers
- experimental функции
- webpack/turbopack

---

## tsconfig

Настройки TypeScript.

Чаще всего используется для настройки абсолютных импортов.

---

## eslint

Настройки ESLint.

---

## env

Файлы переменных окружения.

---

# Специальные файлы App Router

page.tsx

Создает страницу.

---

layout.tsx

Создает Layout.

---

template.tsx

Создает Layout, который пересоздается при навигации.

---

loading.tsx

UI во время загрузки.

Работает через React Suspense.

---

error.tsx

UI при ошибке.

Работает через Error Boundary.

---

not-found.tsx

Отображается после вызова notFound() или отсутствии страницы.

---

route.ts

Создает API endpoint.

---

# Как появляются маршруты

Маршрут существует только если существует:

- page.tsx
  или
- route.ts

Например

```
app/dashboard/page.tsx
```

↓

```
/dashboard
```

или

```
app/api/posts/route.ts
```

↓

```
/api/posts
```

Если page.tsx отсутствует, папка не становится маршрутом.

---

# Вложенные маршруты

Каждая вложенная папка становится следующим сегментом URL.

```
app

blog

authors

page.tsx
```

↓

```
/blog/authors
```

---

# Dynamic Routes

```
[id]
```

↓

```
/users/15
/users/42
```

---

Catch All

```
[...slug]
```

↓

```
/shop/clothes/shirts
```

---

Optional Catch All

```
[[...slug]]
```

↓

```
/docs
/docs/layouts
/docs/layouts/pages
```

---

# Route Groups

Используются для организации проекта.

Папки в круглых скобках не попадают в URL.

```
(marketing)

about

page.tsx
```

↓

```
/about
```

а не

```
/marketing/about
```

---

# Иерархия компонентов

Для каждого сегмента маршрута Next строит дерево компонентов в следующем порядке:

```
Layout
    ↓
Template
    ↓
Error Boundary
    ↓
Suspense
    ↓
NotFound
    ↓
Page
```

При вложенных маршрутах эта схема повторяется рекурсивно.

Каждый дочерний Layout становится потомком родительского Layout.

---

# Multiple Root Layouts

Обычно приложение содержит один Root Layout.

Однако при использовании Route Groups можно удалить корневой layout и создать несколько независимых Root Layout.

Например

```
(marketing)/layout.tsx

(shop)/layout.tsx
```

Это позволяет полностью разделить различные части приложения (например магазин и админ-панель).

---

# Что важно запомнить

- App Router — современная система маршрутизации Next.js.
- URL определяются структурой папок.
- Маршрут появляется только при наличии page.tsx или route.ts.
- Остальные специальные файлы участвуют в построении интерфейса, но не создают URL.
- Каждый сегмент маршрута может иметь собственный Layout, Loading, Error и Template.
- Layout наследуется вниз по дереву маршрутов.

---

# Частые вопросы на собеседовании

- Что такое App Router?
- Чем App Router отличается от Pages Router?
- Когда создается маршрут?
- Для чего нужен page.tsx?
- Для чего нужен route.ts?
- Что такое Route Groups?
- Как работают Dynamic Routes?
- Почему App Router считается более гибким, чем Pages Router?

---

# Ответ для интервью

> App Router — это современная файловая система маршрутизации Next.js, основанная на каталоге `app`. Маршруты определяются структурой папок и специальными файлами. В отличие от Pages Router, App Router поддерживает Server Components, Nested Layouts, Streaming, Suspense, Server Actions и позволяет каждому сегменту маршрута иметь собственные Layout, Loading, Error и API Route.
