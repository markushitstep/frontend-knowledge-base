# Next.js — Metadata & SEO (App Router)

# Что такое Metadata

Metadata — это данные **о странице**, а не ее содержимое.

Они помогают:

- поисковым системам понять содержимое страницы;
- браузеру правильно отобразить страницу;
- социальным сетям создать красивую карточку ссылки;
- роботам понять, можно ли индексировать страницу.

Metadata преобразуются Next.js в HTML-теги внутри

```html
<head></head>
```

Например

```html
<title>BMW X5</title>

<meta name="description" content="Buy BMW X5 with worldwide delivery" />
```

---

# Что Next.js добавляет автоматически

В App Router не нужно вручную писать

```html
<meta charset="utf-8" />

<meta name="viewport" content="width=device-width, initial-scale=1" />
```

Next.js добавляет эти теги автоматически.
Если необходимо изменить настройки viewport, используется

```tsx
export const viewport = {
  themeColor: "white",
};
```

---

# Metadata API

Metadata API — встроенный механизм Next.js для генерации содержимого тега

```html
<head></head>
```

Вместо ручного написания

```html
<title>...</title>

<meta ... />
```

мы экспортируем специальные объекты или функции. Next.js самостоятельно генерирует необходимые HTML-теги.

---

# Какие специальные exports знает Next.js

Next автоматически ищет

```tsx
export const metadata;
```

```tsx
export async function generateMetadata();
```

```tsx
export const viewport;
```

```tsx
export function generateViewport();
```

Именно по этим export Next понимает, какие метаданные необходимо добавить. Ничего импортировать вручную не нужно.

---

# Как работает Metadata API

Когда пользователь открывает страницу

```
/catalog
```

Next начинает строить маршрут.

Например

```
app
│
layout.tsx
│
catalog
    │
    page.tsx
```

Последовательность

```
Пользователь

↓

GET /catalog

↓

Next ищет Root Layout

↓

Next ищет вложенные Layout

↓

Next ищет Page

↓

ищет специальные exports

metadata

generateMetadata

viewport

↓

объединяет их

↓

создает <head>

↓

рендерит HTML

↓

отправляет браузеру
```

Metadata не импортируются вручную. Next автоматически обнаруживает специальные exports и использует их.

---

# Статические Metadata

Статические Metadata известны заранее.

Например

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Catalog",
  description: "Luxury cars catalog",
};

export default function Page() {
  return <h1>Catalog</h1>;
}
```

Next автоматически создаст

```html
<title>Catalog</title>

<meta name="description" content="Luxury cars catalog" />
```

---

# Динамические Metadata

Используются когда значения нельзя узнать заранее.

Например

```
/cars/15
```

Название зависит от машины.

Используется

```tsx
generateMetadata();
```

Пример

```tsx
export async function generateMetadata({ params }) {
  const car = await getCar(params.id);

  return {
    title: `${car.brand} ${car.model}`,
    description: car.description,
  };
}
```

После выполнения функции Next создаст

```html
<title>BMW X5</title>

<meta name="description" content="..." />
```

---

# Где использовать Metadata

Metadata можно объявлять

- в layout.tsx;
- в page.tsx.

Нет правила

```
static → layout

dynamic → page
```

Использовать можно в обоих местах. Разница только в области действия.

---

# Metadata в Layout

Metadata применяется ко всем страницам внутри данного Layout.

Например

```
app
│
layout.tsx
│
blog
    │
    layout.tsx
    │
    page.tsx
    │
    [slug]
        page.tsx
```

```tsx
export const metadata = {
  title: "Blog",
};
```

Получат

```
/blog

/blog/post-1

/blog/post-2
```

---

# Metadata в Page

Metadata применяется только к данной странице.

```tsx
export const metadata = {
  title: "About",
};
```

Получит только

```
/about
```

Если Layout отсутствует — Metadata спокойно объявляются внутри Page.

---

# Наследование Metadata

Metadata наследуются сверху вниз.

```
Root Layout

↓

Nested Layout

↓

Page
```

Например

Root Layout

```tsx
export const metadata = {
  description: "Luxury marketplace",
};
```

Page

```tsx
export const metadata = {
  title: "Catalog",
};
```

Результат

```html
<title>Catalog</title>

<meta name="description" content="Luxury marketplace" />
```

Page переопределяет свои поля. Остальные наследуются.

---

# generateMetadata() - Используется когда данные необходимо сначала получить.

Например

```
/products/[id]
```

Сначала выполняется

```
fetch()

или

запрос к базе данных
```

После чего возвращается объект Metadata.

Пример

```tsx
export async function generateMetadata({ params }) {
  const product = await getProduct(params.id);

  return {
    title: product.title,
    description: product.description,
  };
}
```

---

# Повторный запрос данных

Часто возникает ситуация

```
generateMetadata()

↓

получает Product

-------------------------

Page

↓

получает Product
```

На первый взгляд получается два одинаковых запроса. Для одинаковых запросов через `fetch()` Next.js автоматически выполняет Request Memoization в рамках одного серверного рендера. Если используется не `fetch()`, а собственная функция (например запрос к БД), можно использовать

```tsx
import { cache } from "react";
```

Пример

```tsx
import { cache } from "react";

export const getProduct = cache(async (id: string) => {
  return db.product.findUnique({
    where: { id },
  });
});
```

Теперь

```
generateMetadata()

↓

getProduct()

---------------------

Page

↓

getProduct()
```

будет использовать один результат.

---

# Streaming Metadata

Если generateMetadata() выполняется долго, Next может не ждать завершения получения Metadata.

Последовательность

```
Server

↓

начинает рендерить страницу

↓

пользователь уже получает UI

↓

generateMetadata завершилась

↓

Next добавляет Metadata
```

Таким образом Metadata не блокируют отображение интерфейса.

---

# Почему Streaming отключается для ботов

Некоторые поисковые роботы и сервисы

- Twitter
- Slack
- Bing

ожидают получить готовые Metadata сразу внутри

```html
<head></head>
```

Поэтому Next определяет User-Agent. Если это бот, Next сначала полностью вычисляет Metadata, и только потом отправляет HTML.

---

# htmlLimitedBots

Можно изменить список ботов, для которых Streaming Metadata отключается.

Настройка находится

```
next.config.ts
```

В большинстве проектов менять ничего не требуется.

---

# Предварительно отрисованные страницы

Если страница была сгенерирована заранее, Streaming Metadata не используется.

Во время Build уже существует

- HTML;
- Metadata.

Поэтому браузер сразу получает готовый результат.

---

# Viewport

Viewport управляет отображением страницы на мобильных устройствах.

Пример

```tsx
export const viewport = {
  themeColor: "white",
};
```

Next автоматически создаст необходимые meta-теги.

---

# File-based Metadata

Помимо Metadata API Next.js поддерживает File-based Metadata — специальные файлы (favicon.ico, robots.txt, sitemap.xml, opengraph-image.jpg и др.), которые Next автоматически обнаруживает и использует вместе с Metadata API.

Например

```
app
│
favicon.ico

icon.png

apple-icon.png

opengraph-image.jpg

twitter-image.jpg

robots.txt

sitemap.xml
```

Next автоматически обнаруживает эти файлы и использует их.

---

# favicon

Используется для вкладки браузера.

```
app/favicon.ico
```

Next автоматически подключит

```html
<link rel="icon" ... />
```

---

# icon

Дополнительные иконки приложения.

```
app/icon.png
```

или

```
app/dashboard/icon.png
```

---

# apple-icon

Используется устройствами Apple.

```
app/apple-icon.png
```

---

# Open Graph Image

Используется при отправке ссылки

- Telegram;
- Facebook;
- Discord;
- Slack.

```
app/opengraph-image.jpg
```

Next автоматически создаст

```html
<meta property="og:image" ... />
```

---

# Twitter Image

Используется карточками Twitter(X).

```
app/twitter-image.jpg
```

---

# robots.txt

Определяет, какие страницы разрешено индексировать поисковым роботам.

Можно

- создать обычный файл

или

- сгенерировать программно.

---

# sitemap.xml

Содержит список страниц сайта. Помогает поисковым системам быстрее находить страницы.

Можно

- создать статический XML;

или

- генерировать автоматически.

---

# Статические и динамические файлы Metadata

Практически все File Metadata могут быть

статическими

```
opengraph-image.jpg
```

или

динамическими

```
opengraph-image.tsx
```

Во втором случае изображение генерируется программно.

Например

```
BMW X5

↓

генерируется собственная OG-картинка
```

для каждой машины.

---

# Что относится к Metadata

Metadata бывают нескольких типов

- title;
- description;
- viewport;
- robots;
- Open Graph;
- Twitter Card;
- favicon;
- icons;
- sitemap;
- robots.txt;
- Structured Data (JSON-LD).

---

# Главное запомнить

```
Metadata

↓

данные о странице

↓

Next автоматически создает <head>

----------------------------------

metadata

↓

статические данные

----------------------------------

generateMetadata()

↓

динамические данные

----------------------------------

layout.tsx

↓

общие Metadata

----------------------------------

page.tsx

↓

Metadata конкретной страницы

----------------------------------

Metadata наследуются

Root Layout

↓

Nested Layout

↓

Page

----------------------------------

Ничего импортировать вручную не нужно. Next сам обнаруживает специальные exports.

----------------------------------

File Metadata

favicon.ico

icon.png

apple-icon.png

opengraph-image.jpg

twitter-image.jpg

robots.txt

sitemap.xml

↓

Next автоматически подключает их.
```

---

# Частые вопросы на собеседовании

- Что такое Metadata API?
- Чем metadata отличается от generateMetadata()?
- Где лучше объявлять Metadata — в layout или page?
- Как работает наследование Metadata?
- Как Next.js формирует `<head>`?
- Что такое Streaming Metadata?
- Почему Streaming Metadata отключается для поисковых роботов?
- Что такое Request Memoization при generateMetadata()?
- Для чего нужны favicon, Open Graph Image и Twitter Image?
- Что такое File-based Metadata?

```

```
