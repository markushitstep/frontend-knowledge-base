# 02 Layouts & Pages

# Page

## Что такое page.tsx

`page.tsx` — это специальный файл App Router, интерфейс который является точкой входа для конкретного маршрута и отвечает за отображение пользовательского ui.
Без файла `page.tsx` маршрут не существует.

Пример:

```text
app/
├── page.tsx
├── dashboard/
│   └── page.tsx
└── blog/
    └── page.tsx
```

Маршруты:

```
/
/dashboard
/blog
```

---

## Как создается маршрут

Папки определяют сегменты URL.

Маршрут появляется только тогда, когда внутри сегмента существует:

- `page.tsx`
- или `route.ts` (для API)

Например:

```text
app/
└── products/
```

маршрута нет.

Но

```text
app/
└── products/
    └── page.tsx
```

создает маршрут

```
/products
```

---

# Layout

## Что такое layout.tsx

`layout.tsx` — это общий интерфейс (обертка) для группы страниц.
Layout используется всеми дочерними маршрутами и **не размонтируется при переходах между ними**, благодаря чему сохраняет свое состояние.

Например:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── users/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

Маршруты:

```
/dashboard
/dashboard/users
/dashboard/settings
```

Во всех трех страницах используется один и тот же `dashboard/layout.tsx`.
При переходах между ними Layout не пересоздается.

---

## Root Layout

Корневой Layout находится в

```text
app/layout.tsx
```

Он является обязательным и оборачивает всё приложение.

Именно здесь обычно располагаются:

- `<html>`
- `<body>`
- Header
- Footer
- Providers
- Theme
- Context

---

## Nested Layout

Layout можно создавать на любом уровне.

Например

```text
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    └── settings/
        └── page.tsx
```

При открытии

```
/dashboard/settings
```

дерево будет выглядеть так:

```
Root Layout
    ↓
Dashboard Layout
    ↓
Settings Page
```

---

# Вложенные маршруты (Nested Routes)

Вложенный маршрут — это маршрут, расположенный внутри другого маршрута.

Пример:

```text
app/
└── blog/
    ├── page.tsx
    └── authors/
        └── page.tsx
```

Маршруты:

```
/blog
/blog/authors
```

Все маршруты статические.

---

# Динамические маршруты (Dynamic Routes)

Динамический маршрут создается при помощи папки в квадратных скобках.

Например

```text
app/
└── blog/
    └── [slug]/
        └── page.tsx
```

Маршруты:

```
/blog/react
/blog/next
/blog/javascript
```

`slug` — это имя параметра.

В компоненте страницы он будет доступен через

```tsx
export default async function Page({ params }) {
  const { slug } = await params;
}
```

---

## [slug] и [id]

Разницы для Next.js практически нет.

Это только название параметра.

```
[id]
```

↓

```tsx
params.id;
```

```
[slug]
```

↓

```tsx
params.slug;
```

Обычно:

`id`

```
/products/15
/users/42
```

`slug`

```
/blog/react-hooks
/events/vice-city-2026
```

---

## Кто определяет значение slug?

Next.js не генерирует значение динамического сегмента самостоятельно.

Папка

```
[slug]
```

лишь говорит, что этот участок URL является переменным.

Конкретное значение появляется:

- из ссылки (`<Link />`)
- после `router.push()`
- после редиректа
- либо пользователь вводит URL вручную.

Например

```tsx
<Link href="/blog/react-hooks" />
```

↓

```
params.slug === "react-hooks"
```

---

## Nested Route ≠ Dynamic Route

Это разные понятия.

### Nested Route

```
/blog/authors
```

Один маршрут находится внутри другого.

---

### Dynamic Route

```
/blog/[slug]
```

Часть URL неизвестна заранее.

---

### Они могут сочетаться

```text
app/
└── blog/
    ├── page.tsx
    └── [slug]/
        └── page.tsx
```

Маршруты:

```
/blog
/blog/react
```

Это вложенный динамический маршрут.

---

# Search Params

Search Params — это параметры строки запроса URL.

Например

```
/products?page=2&category=phone
```

где

```
page=2
category=phone
```

являются Search Params.

---

## Server Component

В Server Components параметры приходят через props.

```tsx
export default async function Page({ searchParams }) {
  const params = await searchParams;
}
```

Используются, когда параметры нужны для загрузки данных на сервере.

Например:

- пагинация;
- фильтрация;
- поиск;
- сортировка.

Использование `searchParams` делает страницу динамической, так как серверу необходимо дождаться входящего HTTP-запроса.

---

## Client Component

В Client Components используется

```tsx
const searchParams = useSearchParams();
```

Используется, когда параметры нужны только для работы интерфейса.

Например:

- переключение вкладок;
- открытие модального окна;
- локальная фильтрация уже загруженных данных.

---

## Что использовать

Server Component

```
searchParams
```

Client Component

```
useSearchParams()
```

---

# Навигация

Для переходов между страницами Next.js предоставляет компонент

```tsx
<Link href="/dashboard" />
```

Для программной навигации используется

```tsx
router.push("/dashboard");
```

---

# Важные замечания

- Маршрут появляется только при наличии `page.tsx` или `route.ts`.
- Layout не размонтируется между переходами внутри своего сегмента маршрута.
- `page.tsx` по умолчанию является Server Component.
- `searchParams` доступны в Server Components через props.
- `useSearchParams()` работает только в Client Components.
- Динамический маршрут и вложенный маршрут — это разные понятия.

---

# Частые вопросы на собеседовании

- Что такое `page.tsx`?
- Что такое `layout.tsx`?
- Чем Root Layout отличается от Nested Layout?
- Когда Layout размонтируется?
- Чем Dynamic Route отличается от Nested Route?
- Что такое `searchParams`?
- Когда использовать `useSearchParams()`?
- Кто определяет значение `slug`?
- Чем `[id]` отличается от `[slug]`?

---

# Идеальный ответ для интервью

> `page.tsx` — это точка входа конкретного маршрута в App Router. Маршрут появляется только при наличии `page.tsx` или `route.ts`. `layout.tsx` представляет собой общую оболочку для группы страниц и сохраняется между переходами внутри своего сегмента маршрута. Динамические маршруты создаются с помощью папок в квадратных скобках (`[id]`, `[slug]`), при этом значение параметра определяется URL и доступно через `params`. Для чтения query-параметров на сервере используется `searchParams`, а в клиентских компонентах — хук `useSearchParams()`.
