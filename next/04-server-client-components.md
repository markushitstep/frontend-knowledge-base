# Next.js — Server Components & Client Components

# Что такое Server Components

Server Components — это React-компоненты, которые выполняются на сервере.
В App Router (`page.tsx`, `layout.tsx`) все компоненты по умолчанию являются Server Components.
Для работы Server Components React требует специальный серверный рендерер. В обычном React его необходимо настраивать самостоятельно, а Next.js уже предоставляет всю инфраструктуру "из коробки".

---

# Что такое Client Components

Client Component — обычный React-компонент, который выполняется в браузере.
Для объявления используется директива

```tsx
"use client";
```

После появления этой директивы весь файл становится клиентским компонентом.

---

# Когда использовать Server Components

Используются если необходимо

- получать данные из БД;
- выполнять запросы к API;
- использовать секретные ключи;
- использовать cookies() и headers();
- улучшить SEO;
- уменьшить размер JavaScript Bundle;
- ускорить первый рендер страницы.

---

# Когда использовать Client Components

Используются если необходимы

- useState;
- useReducer;
- useEffect;
- обработчики событий (onClick и т.д.);
- window;
- document;
- localStorage;
- sessionStorage;
- браузерные API;
- анимации;
- формы;
- drag & drop;
- интерактивность.

---

# Отличия

| Возможность    | Server | Client |
| -------------- | ------ | ------ |
| fetch()        | ✅     | ✅     |
| useState       | ❌     | ✅     |
| useEffect      | ❌     | ✅     |
| window         | ❌     | ✅     |
| localStorage   | ❌     | ✅     |
| cookies()      | ✅     | ❌     |
| headers()      | ✅     | ❌     |
| Event Handlers | ❌     | ✅     |

---

# Как работает первый рендер

## 1.

Пользователь открывает страницу.
Например

```
/
```

Браузер выполняет HTTP-запрос к Next.js серверу.

---

## 2.

Next определяет маршрут.
Например

```
app/layout.tsx
app/page.tsx
```

---

## 3.

Server Components выполняются.
React вызывает серверные компоненты как обычные функции.
Во время выполнения могут происходить

- fetch();
- запросы к базе данных;
- чтение cookies;
- чтение headers.

---

## 4.

React создает RSC Payload.
RSC Payload — специальное описание дерева React-компонентов.

Он содержит

- структуру дерева компонентов;
- props;
- информацию о Client Components;
- ссылки на JavaScript-модули клиентских компонентов.

---

## 5.

Next.js создает HTML.
HTML необходим для максимально быстрого первого отображения страницы.

---

## 6.

В браузер отправляется

- HTML;
- RSC Payload;
- JavaScript клиентских компонентов.

---

## 7.

Браузер сразу отображает HTML.
Пользователь уже видит страницу.

---

## 8.

React читает RSC Payload.

Он понимает

- где находятся Server Components;
- где находятся Client Components;
- какие props необходимо передать.

---

## 9.

Загружается JavaScript Client Components.

---

## 10.

Hydration.

React навешивает обработчики событий.

Страница становится интерактивной.

---

# Что такое RSC Payload

RSC Payload (React Server Component Payload) — специальный бинарный формат данных, содержащий описание дерева React-компонентов.
Он НЕ является HTML.

Он содержит

- дерево компонентов;
- props;
- ссылки на Client Components;
- информацию о необходимых JS-модулях.

React использует RSC Payload для построения дерева компонентов на клиенте.

---

# Hydration

Hydration — процесс, во время которого React делает уже отображенный HTML интерактивным.

Во время Hydration

- загружается JavaScript;
- создаются обработчики событий;
- активируются Client Components.

---

# Почему Server Components быстрее

- меньше JavaScript отправляется браузеру;
- меньше Hydration;
- быстрее First Contentful Paint;
- можно выполнять запросы к БД напрямую;
- лучше SEO.

---

# First Contentful Paint (FCP)

FCP — момент, когда пользователь впервые видит содержимое страницы.
Server Components позволяют получить готовый HTML еще до загрузки JavaScript, благодаря чему FCP значительно быстрее.

---

# Передача данных Server → Client

Server Components могут передавать данные Client Components через props.

```tsx
// Server Component

export default async function Page() {
  const posts = await getPosts();

  return <Posts posts={posts} />;
}
```

```tsx
"use client";

export default function Posts({ posts }) {
    const [list] = useState(posts);

    return ...
}
```

Это один из самых распространенных паттернов Next.js.

---

# Client-side Navigation

При переходе через

```tsx
<Link />
```

не происходит полной перезагрузки страницы.
Общие Layout сохраняются.
Меняется только новый Route Segment (`children`).

---

# Prefetch

При появлении

```tsx
<Link />
```

Next может заранее получить RSC Payload следующего маршрута
Полученный Payload помещается в Router Cache.
При клике переход происходит значительно быстрее.
Статические маршруты могут быть предварительно загружены полностью.
Для динамических маршрутов полный Prefetch часто невозможен.

Если существует

```
loading.tsx
```

Next заранее подготавливает fallback для быстрого перехода.

---

# Streaming

Streaming позволяет отправлять страницу частями.
Если сервер еще не закончил рендер нового сегмента
пользователь может увидеть

- loading.tsx
- либо Suspense fallback

после чего готовый UI постепенно заменяет fallback.

---

# Router Cache

Router Cache хранится в памяти браузера.
Он содержит RSC Payload ранее посещенных или предварительно загруженных маршрутов.
Благодаря этому повторные переходы происходят значительно быстрее.

---

# Импорт компонентов

Разрешено

```
Server → Server
Server → Client
Client → Client
```

Запрещено

```
Client → Server
```

Client Component не может импортировать Server Component.

---

# Сторонние библиотеки

Большинство сторонних UI-библиотек используют

- useState;
- useEffect;
- Context;
- обработчики событий.

Поэтому они являются Client Components.

Например

- MUI
- Chakra UI
- Ant Design
- Framer Motion
- React Hook Form
- TanStack Table

Чаще всего они используются внутри собственного Client Wrapper.

Пример

```tsx
// app/providers.tsx

"use client";

import { ThemeProvider } from "@mui/material";

export default function Providers({ children }) {
  return <ThemeProvider>{children}</ThemeProvider>;
}
```

---

# Context Providers

React Context использует состояние и подписки.

Поэтому Provider должен быть Client Component.

Рекомендуемый подход

```tsx
app/layout.tsx (Server)

↓

Providers.tsx ("use client")

↓

children
```

---

# Чередование Server и Client Components

Правильно

```
Server
    ↓
Client
        ↓
Client
```

или

```
Server
    ↓
Client
```

Нельзя

```
Client
    ↓
Server
```

Server Component не может быть импортирован внутрь Client Component.

---

# Как уменьшить Client Bundle

Неправильно

```tsx
"use client";

export default function Page() {
    ...
}
```

если интерактивна только одна кнопка.

Правильно

```tsx
// page.tsx (Server)

export default function Page() {
  return (
    <>
      <ProductInfo />
      <BuyButton />
    </>
  );
}
```

```tsx
"use client";

export default function BuyButton() {
    ...
}
```

Необходимо делать Client Components максимально маленькими.

---

# Частые вопросы на собеседовании

- Что такое Server Component?
- Что такое Client Component?
- Почему появились Server Components?
- Что такое RSC Payload?
- Что такое Hydration?
- Что такое Router Cache?
- Почему Server Components уменьшают Bundle?
- Почему Context Provider должен быть Client Component?
- Почему нельзя импортировать Server Component в Client Component?
- Когда использовать "use client"?
- Как уменьшить размер Client Bundle?
- Почему Server Components улучшают FCP?
