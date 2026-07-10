# Next.js — Data Fetching

# Что такое Data Fetching

Data Fetching — это получение данных для отображения интерфейса.

Например:

- список товаров;
- карточка товара;
- профиль пользователя;
- каталог машин;
- категории;
- новости;
- комментарии.

Главный вопрос в Next.js:

```
Где получать данные?

Server Component?

Client Component?

Через fetch?

Через TanStack Query?

Через Route Handler?

Или напрямую из базы?
```

Ответ зависит от архитектуры проекта.

---

# Две основные архитектуры

В Next.js чаще всего встречаются 2 варианта.

---

# 1. Next.js + внешний Backend API

Это частый вариант для Frontend-разработчика.

Есть отдельный backend:

```
api.site.com
```

И есть Next.js frontend:

```
site.com
```

Схема:

```
Browser
    ↓
Next.js
    ↓ fetch()
External Backend API
    ↓
Database
```

В этом варианте Next.js НЕ подключен к базе напрямую.

Он получает данные через HTTP-запросы к backend API.

Пример:

```tsx
const res = await fetch(`${process.env.SERVER_URL}/api/cars`);
const cars = await res.json();
```

Важно:

```
fetch("https://api.site.com/cars")
```

это запрос НЕ в базу напрямую.

Это запрос во внешний backend API.

А уже backend API внутри себя обращается к базе данных.

---

# 2. Fullstack Next.js

Это вариант, когда Next.js сам является и frontend, и backend.

Схема:

```
Browser
    ↓
Next.js
    ↓
Database
```

В этом варианте Next.js подключен к базе данных напрямую.

Например:

```tsx
const cars = await db.car.findMany();
```

или

```tsx
const users = await prisma.user.findMany();
```

Здесь `fetch()` не нужен, потому что Server Component уже выполняется на сервере и может обратиться к базе напрямую.

---

# Архитектура 1 — внешний Backend API

# Внешний Backend API + Server Component

Используется, когда данные нужны сразу при открытии страницы.

Например:

- каталог;
- карточка товара;
- страница новости;
- главная страница;
- SEO-страница.

Схема:

```
Browser
    ↓
Next.js Server Component
    ↓ fetch()
External Backend API
    ↓
Database
```

Пример:

```tsx
// app/catalog/page.tsx

async function getCars() {
  const res = await fetch(`${process.env.SERVER_URL}/api/cars`);

  return res.json();
}

export default async function CatalogPage() {
  const cars = await getCars();

  return <CarsList cars={cars} />;
}
```

Использовать если:

- данные нужны для первого рендера;
- важно SEO;
- страница должна прийти уже с контентом;
- backend находится отдельно;
- Next.js не имеет прямого доступа к базе.

---

# Внешний Backend API + Client Component

Используется, когда данные нужны после открытия страницы.

Например:

- пользователь нажал кнопку;
- ввел текст в поиск;
- выбрал фильтр;
- переключил страницу пагинации;
- открыл модалку;
- нажал "Показать еще".

Схема:

```
Browser
    ↓
Client Component
    ↓ fetch()
External Backend API
    ↓
Database
```

Пример:

```tsx
"use client";

useEffect(() => {
  fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/api/cars`)
    .then((res) => res.json())
    .then(setCars);
}, []);
```

Использовать если:

- данные не нужны для первого HTML;
- SEO не критично для этих данных;
- запрос зависит от действия пользователя;
- нужна интерактивность.

---

# Внешний Backend API + TanStack Query / RTK Query

TanStack Query и RTK Query используются только в Client Components.

Они не заменяют backend и не обращаются к базе напрямую.

Они управляют клиентскими запросами.

Схема:

```
Browser
    ↓
Client Component
    ↓ TanStack Query / RTK Query
    ↓ fetch()
External Backend API
    ↓
Database
```

Пример:

```tsx
"use client";

const { data, isLoading, error } = useQuery({
  queryKey: ["cars"],
  queryFn: async () => {
    const res = await fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/api/cars`);

    return res.json();
  },
});
```

Использовать если нужны:

- loading;
- error;
- refetch;
- client cache;
- pagination;
- infinite scroll;
- optimistic update;
- переиспользование одних данных в разных компонентах.

Примеры:

- поиск;
- фильтры;
- сортировка;
- лайки;
- избранное;
- личный кабинет;
- динамический каталог после первого рендера.

---

# Архитектура 2 — Fullstack Next.js

# Fullstack Next.js + Server Component

Используется, когда данные нужны сразу, а Next.js имеет доступ к базе.

Схема:

```
Browser
    ↓
Next.js Server Component
    ↓
Database
```

Пример:

```tsx
// app/catalog/page.tsx

async function getCars() {
  return db.car.findMany();
}

export default async function CatalogPage() {
  const cars = await getCars();

  return <CarsList cars={cars} />;
}
```

Использовать если:

- Next.js подключен к базе данных;
- данные нужны сразу;
- важно SEO;
- нужен быстрый первый рендер;
- не нужен отдельный HTTP API.

Важно:

В этом случае не нужно делать так:

```tsx
await fetch("http://localhost:3000/api/cars");
```

Потому что это означает, что Next.js делает HTTP-запрос сам в себя.

Лишняя цепочка:

```
Server Component
    ↓ fetch("/api/cars")
Route Handler
    ↓
Database
```

Лучше сразу:

```
Server Component
    ↓
Database
```

---

# Fullstack Next.js + Client Component

Client Component не может обратиться к базе данных напрямую.

Нельзя:

```tsx
"use client";

const cars = await db.car.findMany();
```

Почему?

Client Component выполняется в браузере.

Браузер не должен иметь доступ к базе данных, секретам и серверному коду.

Поэтому нужен Route Handler.

Схема:

```
Browser
    ↓
Client Component
    ↓ fetch("/api/cars")
Next.js Route Handler
    ↓
Database
```

Route Handler:

```tsx
// app/api/cars/route.ts

export async function GET() {
  const cars = await db.car.findMany();

  return Response.json(cars);
}
```

Client Component:

```tsx
"use client";

useEffect(() => {
  fetch("/api/cars")
    .then((res) => res.json())
    .then(setCars);
}, []);
```

Использовать если:

- данные нужны после открытия страницы;
- запрос зависит от действия пользователя;
- нужен useState / useEffect / onClick;
- Next.js подключен к базе;
- клиенту нужен безопасный путь к данным через API.

---

# Fullstack Next.js + Client Component + TanStack Query

Используется, когда данные нужны на клиенте и нужно удобно управлять состоянием запроса.

Схема:

```
Browser
    ↓
Client Component
    ↓ TanStack Query / RTK Query
    ↓ fetch("/api/cars")
Next.js Route Handler
    ↓
Database
```

Пример:

```tsx
"use client";

const { data, isLoading, error } = useQuery({
  queryKey: ["cars"],
  queryFn: async () => {
    const res = await fetch("/api/cars");

    return res.json();
  },
});
```

Использовать если нужны:

- loading;
- error;
- refetch;
- client cache;
- фильтры;
- поиск;
- пагинация;
- синхронизация данных между компонентами.

---

# Route Handler

Route Handler — это HTTP endpoint внутри Next.js.

Файл:

```text
app/api/cars/route.ts
```

Пример:

```tsx
export async function GET() {
  const cars = await db.car.findMany();

  return Response.json(cars);
}
```

Route Handler нужен если:

- Client Component должен получить данные из базы;
- нужен обычный HTTP API;
- API используют мобильное приложение;
- API используют внешние сервисы;
- нужен webhook;
- нельзя обращаться к базе напрямую из клиента.

Route Handler НЕ обязателен, если данные получает Server Component и Next.js уже имеет доступ к базе.

---

# Что выбрать

| Ситуация                                                    | Что использовать                                                 |
| ----------------------------------------------------------- | ---------------------------------------------------------------- |
| Внешний backend, данные нужны сразу                         | Server Component + fetch к backend API                           |
| Внешний backend, данные нужны после действия                | Client Component + fetch                                         |
| Внешний backend, сложное клиентское состояние               | Client Component + TanStack Query / RTK Query                    |
| Fullstack Next.js, данные нужны сразу                       | Server Component + прямой запрос к БД                            |
| Fullstack Next.js, данные нужны после действия              | Client Component + fetch("/api/...") + Route Handler             |
| Fullstack Next.js, сложное клиентское состояние             | Client Component + TanStack Query + Route Handler                |
| Client Component хочет данные из базы                       | Только через Route Handler / API                                 |
| Server Component хочет данные из базы                       | Можно напрямую к БД                                              |
| Server Component делает fetch("/api/...") в этом же проекте | Обычно лишнее                                                    |
| Каталог с SEO и фильтрами                                   | Первый список Server Component, фильтры Client Component + Query |

---

# Каталог — правильная схема

Каталог обычно лучше строить гибридно.

Первый рендер:

```
Server Component
    ↓
получает первый список машин
    ↓
отдает HTML уже с контентом
```

После открытия страницы:

```
Client Component
    ↓
фильтры / поиск / пагинация
    ↓
TanStack Query или fetch
```

Пример:

```tsx
// app/catalog/page.tsx

export default async function CatalogPage() {
  const initialCars = await getCars();

  return <CatalogClient initialCars={initialCars} />;
}
```

```tsx
"use client";

export default function CatalogClient({ initialCars }) {
  const [cars, setCars] = useState(initialCars);

  // дальше фильтры, поиск, пагинация
}
```

Идея:

```
первый список — сервер

дальнейшие действия — клиент
```

---

# Когда данные нужны сразу

Данные считаются нужными сразу, если они нужны для первого отображения конкретной страницы.

Важно:
Если пользователь был на `/home`, а потом перешел на `/catalog`, то для страницы `/catalog` данные каталога все равно нужны сразу.
Потому что `/catalog` — это новый route segment и первый рендер этой страницы.

---

# Когда данные НЕ нужны сразу

Данные не нужны сразу, если они появляются после действия пользователя.

Например:

- поиск после ввода текста;
- фильтр после выбора чекбокса;
- открытие модалки;
- кнопка "Показать еще";
- refetch по кнопке;
- live-обновления;
- данные, которые не важны для SEO.

---

# Главное правило

```
Server Component
    ↓
лучше для первого рендера, SEO и данных, которые нужны сразу

Client Component
    ↓
лучше для интерактивности и данных после действий пользователя

fetch()
    ↓
когда нужен HTTP-запрос

TanStack Query / RTK Query
    ↓
когда нужны client cache, loading, error, refetch

Route Handler
    ↓
когда Client Component должен безопасно получить данные через Next.js API

Прямой запрос к БД
    ↓
когда Server Component выполняется в Fullstack Next.js
```

---

# Последовательная выборка данных

Последовательная выборка — это когда один запрос зависит от результата другого.

Например:

```tsx
const user = await getUser();

const posts = await getPosts(user.id);
```

Схема:

```
getUser()
    ↓
получили user.id
    ↓
getPosts(user.id)
```

Такой подход нужен, когда второй запрос невозможен без данных из первого.

Пример:

```tsx
export default async function ProfilePage() {
  const user = await getUser();

  const posts = await getPosts(user.id);

  return <Profile user={user} posts={posts} />;
}
```

Минус:

```
общее время = время первого запроса + время второго запроса
```

Если каждый запрос длится 500ms, итог будет примерно 1000ms.

---

# Параллельная выборка данных

Параллельная выборка — это когда запросы не зависят друг от друга.

Например:

```tsx
const productsPromise = getProducts();
const categoriesPromise = getCategories();

const [products, categories] = await Promise.all([
  productsPromise,
  categoriesPromise,
]);
```

Схема:

```
getProducts()
getCategories()
    ↓
ожидаем оба результата
```

Если запросы независимы, лучше запускать их параллельно.

Пример:

```tsx
export default async function CatalogPage() {
  const productsPromise = getProducts();
  const categoriesPromise = getCategories();

  const [products, categories] = await Promise.all([
    productsPromise,
    categoriesPromise,
  ]);

  return <Catalog products={products} categories={categories} />;
}
```

Плюс:

```
общее время ≈ время самого долгого запроса
```

Если каждый запрос длится 500ms, итог будет примерно 500ms, а не 1000ms.

---

# Когда последовательная, а когда параллельная

## Последовательная

Используется если второй запрос зависит от первого.

```tsx
const user = await getUser();
const orders = await getOrders(user.id);
```

---

## Параллельная

Используется если запросы независимы.

```tsx
const [products, categories] = await Promise.all([
  getProducts(),
  getCategories(),
]);
```

---

# Request Waterfall

Request Waterfall — ситуация, когда запросы выполняются один за другим без необходимости.

Плохо:

```tsx
const products = await getProducts();
const categories = await getCategories();
const brands = await getBrands();
```

Если эти запросы независимы, это лишнее ожидание.

Лучше:

```tsx
const [products, categories, brands] = await Promise.all([
  getProducts(),
  getCategories(),
  getBrands(),
]);
```

---

# Передача данных через props

Самый простой способ передать данные из Server Component в Client Component — через props.

```tsx
// Server Component

export default async function Page() {
  const products = await getProducts();

  return <ProductsList products={products} />;
}
```

```tsx
"use client";

export default function ProductsList({ products }) {
    return ...
}
```

Это нормальный и рекомендуемый подход.

---

# Обмен данными между Server Components

В Server Components нельзя использовать обычный React Context для серверных данных так же, как в Client Components.

Часто используют обычные функции.

Например:

```tsx
// lib/data.ts

export async function getProducts() {
  const res = await fetch("https://api.shop.com/products");

  return res.json();
}
```

Потом вызывают эту функцию в разных Server Components.

```tsx
export default async function Page() {
  const products = await getProducts();

  return <Products products={products} />;
}
```

---

# Дедупликация fetch-запросов

В Server Components Next.js может дедуплицировать одинаковые `fetch` запросы.

Если один и тот же запрос вызывается несколько раз во время одного рендера, Next может выполнить его один раз и переиспользовать результат.

Пример:

```tsx
async function getUser() {
  const res = await fetch("https://api.site.com/user");

  return res.json();
}
```

```tsx
const user1 = await getUser();
const user2 = await getUser();
```

Если запросы одинаковые, Next может не отправлять два одинаковых HTTP-запроса.

Это помогает, когда разные Server Components нуждаются в одних и тех же данных.

---

# cache() для серверных функций

Если данные получаются не через `fetch`, а через прямой запрос к базе, можно использовать `cache` из React.

Пример:

```tsx
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({
    where: { id },
  });
});
```

Зачем:

- избежать повторного одинакового запроса в рамках одного рендера;
- переиспользовать результат между Server Components;
- сделать поведение похожим на dedupe у fetch.

---

# Streaming в Server Components

Streaming позволяет не ждать, пока все данные страницы будут готовы.

Страница может отправляться частями.

Например:

```tsx
export default function Page() {
  return (
    <>
      <Header />
      <Suspense fallback={<p>Loading comments...</p>}>
        <Comments />
      </Suspense>
    </>
  );
}
```

```tsx
async function Comments() {
  const comments = await getComments();

  return <CommentsList comments={comments} />;
}
```

Схема:

```
Header отображается сразу
Comments еще грузятся
пользователь видит fallback
Comments готовы
fallback заменяется на Comments
```

Streaming полезен, когда часть страницы грузится долго.

---

# loading.tsx

`loading.tsx` — специальный файл Next.js для отображения fallback во время загрузки route segment.

Пример:

```
app/catalog/loading.tsx
```

```tsx
export default function Loading() {
  return <p>Loading catalog...</p>;
}
```

Когда пользователь переходит на `/catalog`, Next может сразу показать `loading.tsx`, пока данные страницы загружаются.

---

# Suspense vs loading.tsx

## loading.tsx

Работает на уровне route segment.

```
app/catalog/loading.tsx
```

Показывается при загрузке страницы или сегмента.

---

## Suspense

Работает точечно внутри компонента.

```tsx
<Suspense fallback={<CommentsSkeleton />}>
  <Comments />
</Suspense>
```

Используется если нужно загрузить только часть страницы отдельно.

---

# Потоковая передача данных в Client Component через use()

В Next.js можно передать Promise из Server Component в Client Component и прочитать его через `use()`.

Server Component:

```tsx
import Comments from "./Comments";

export default function Page() {
  const commentsPromise = getComments();

  return <Comments commentsPromise={commentsPromise} />;
}
```

Client Component:

```tsx
"use client";

import { use } from "react";

export default function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);

  return (
    <ul>
      {comments.map((comment) => (
        <li key={comment.id}>{comment.text}</li>
      ))}
    </ul>
  );
}
```

Важно:

- Promise создается на сервере;
- Client Component получает Promise через props;
- `use()` читает результат Promise;
- компонент должен быть обернут в `Suspense`.

Пример:

```tsx
<Suspense fallback={<p>Loading comments...</p>}>
  <Comments commentsPromise={commentsPromise} />
</Suspense>
```

Используется когда нужно начать загрузку данных на сервере, но отрисовать результат внутри клиентского компонента.

---

# Важное правило про use()

`use()` в Client Component не заменяет TanStack Query.

`use()` подходит когда:

- Promise создан на сервере;
- данные нужны для первичного рендера;
- нужно использовать их внутри Client Component;
- есть Suspense.

TanStack Query подходит когда:

- данные меняются после действий пользователя;
- нужен refetch;
- нужен client cache;
- нужен loading/error;
- есть фильтры, поиск, пагинация.

---

# Пример полной схемы каталога

```tsx
// app/catalog/page.tsx

import { Suspense } from "react";
import CatalogClient from "./CatalogClient";
import Filters from "./Filters";

export default async function CatalogPage() {
  const productsPromise = getProducts();
  const categoriesPromise = getCategories();

  const categories = await categoriesPromise;

  return (
    <>
      <Filters categories={categories} />

      <Suspense fallback={<p>Loading products...</p>}>
        <CatalogClient productsPromise={productsPromise} />
      </Suspense>
    </>
  );
}
```

```tsx
"use client";

import { use } from "react";

export default function CatalogClient({ productsPromise }) {
  const products = use(productsPromise);

  return <ProductsList products={products} />;
}
```

Здесь:

- `getProducts()` стартует на сервере;
- `getCategories()` стартует на сервере;
- категории нужны сразу для фильтров;
- продукты передаются Promise-ом в Client Component;
- Client Component читает Promise через `use()`;
- Suspense показывает fallback, пока products не готовы.

---

# Что важно сказать на собеседовании

- Если запросы независимы, лучше запускать их параллельно.
- Если один запрос зависит от другого, используется последовательная выборка.
- Нельзя без причины создавать Request Waterfall.
- Данные из Server Component обычно передаются в Client Component через props.
- Для одинаковых fetch-запросов Next может делать dedupe.
- Для прямых DB-запросов можно использовать `cache()`.
- Streaming позволяет отдавать страницу частями.
- `loading.tsx` работает на уровне route segment.
- `Suspense` работает точечно вокруг части UI.
- `use()` может читать Promise в Client Component, если Promise передан с сервера.
- `use()` не заменяет TanStack Query.
