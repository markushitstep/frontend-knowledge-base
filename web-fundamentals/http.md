# HTTP

HTTP (HyperText Transfer Protocol) — клиент-серверный протокол передачи данных. Используется для обмена данными между клиентом и сервером.

HTTP состоит из двух типов сообщений:

## HTTP Request (Запрос)

Состоит из:

- Method
- URL
- Headers
- Body (обычно GET-запросы не содержат body)

### Пример запроса

```http
POST /login HTTP/1.1
Host: site.com
Content-Type: application/json

{
  "email": "test@test.com",
  "password": "123456"
}
```

## HTTP Response (Ответ)

Состоит из:

- HTTP Version
- Status Code
- Headers
- Body

### Пример ответа

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "token": "jwt_token"
}
```

## HTTP vs HTTPS

HTTP передает данные в открытом виде.
HTTPS использует TLS/SSL шифрование и защищает данные при передаче.

### Что даёт HTTPS?

1. Шифрование (Confidentiality) - Никто между клиентом и сервером не может прочитать данные. Например в HTTP провайдер или злоумышленник в сети может увидеть payload body, В HTTPS увидит только зашифрованный набор байтов.

2. Целостность данных - Никто не может незаметно изменить данные по пути.

3. Аутентификация - Браузер проверяет сертификат и убеждается, что общается именно с нужным сервером. Например, что это действительно сайт банка, а не поддельный сервер.

## HTTP Methods

### GET - Получение данных.

### POST - Создание данных.

### PUT - Полная замена ресурса.

### PATCH - Частичное обновление ресурса.

### DELETE - Удаление ресурса.

### OPTIONS - Запрос поддерживаемых методов и настроек CORS.

## Popular Status Codes

### 200 OK - Успешный запрос.

### 201 Created - Ресурс создан.

### 204 No Content - Успех без тела ответа.

### 301 Moved Permanently - Постоянный редирект.

### 302 Found - Временный редирект.

### 400 Bad Request - Некорректный запрос.

### 401 Unauthorized - Требуется авторизация.

### 403 Forbidden - Доступ запрещен.

### 404 Not Found - Ресурс не найден.

### 500 Internal Server Error - Ошибка сервера.

## Idempotent Methods

Идемпотентный запрос — запрос, который при многократном выполнении приводит к одному и тому же результату.

Идемпотентные:

- GET
- PUT
- DELETE
- OPTIONS

Неидемпотентные:

- POST

## HTTP Caching

HTTP Caching — механизм кеширования, работающий через HTTP-заголовки ответа сервера.

Позволяет браузеру и промежуточным серверам сохранять ответы и ресурсы, чтобы не выполнять повторные запросы к серверу.

Важно:

HTTP Cache настраивается сервером.

Если сервер не отправляет заголовки:

```http
Cache-Control
ETag
Last-Modified
```

то полноценное HTTP кеширование работать не будет.

---

## Преимущества

- уменьшение нагрузки на сервер
- уменьшение количества запросов
- ускорение загрузки страниц
- снижение сетевого трафика
- улучшение UX

---

## Основной заголовок

```http
Cache-Control
```

Через него сервер управляет правилами кеширования.

Пример:

```http
Cache-Control: public, max-age=3600
```

---

## Cache-Control Values

### public

Кешировать могут:

- Browser Cache
- CDN Cache

Пример:

```http
Cache-Control: public, max-age=3600
```

Подходит для:

```txt
CSS
JS
Fonts
Images
Public API Data
Countries
Categories
Blog Posts
```

---

### private

Кешировать может только браузер пользователя.

CDN кешировать не должен.

Пример:

```http
Cache-Control: private, max-age=300
```

Подходит для:

```txt
User Profile
User Settings
Orders
Notifications
```

---

### no-cache

Разрешено хранить в кеше.

Перед использованием необходимо проверить актуальность на сервере.

Пример:

```http
Cache-Control: no-cache
```

Подходит для:

```txt
Часто обновляемые данные
```

---

### no-store

Запрещает любое кеширование.

Пример:

```http
Cache-Control: no-store
```

Подходит для:

```txt
Платежи
Банковские данные
Одноразовые токены
```

---

### max-age

Время жизни кеша в секундах.

Пример:

```http
Cache-Control: max-age=3600
```

Означает:

```txt
Хранить 1 час
```

# Types Of Cache

## HTTP Cache

Настраивается сервером через:

```http
Cache-Control
ETag
Last-Modified
```

Работает на уровне:

```txt
Browser Cache
CDN Cache
```

---

## App Cache

Настраивается фронтендом.

Примеры:

```txt
TanStack Query
RTK Query
Redux Cache
```

Пример:

```js
useQuery({
  queryKey: ["users"],
  queryFn: getUsers,
  staleTime: 300000,
});
```

Сервер может вообще ничего не знать про кеширование.

---

## Server Cache

Кеширование на стороне сервера.

Пример Next.js:

```js
fetch(url, {
  next: {
    revalidate: 3600,
  },
});
```

или

```js
fetch(url, {
  cache: "force-cache",
});
```

Кеш хранится на сервере Next.js.

---

# What To Cache

## HTTP Cache

Лучше всего подходит для:

```txt
CSS
JS
Fonts
Images
Public API Data
```

---

## CDN Cache

Лучше всего подходит для:

```txt
CSS
JS
Fonts
Images
Videos
Public Content
```

---

## App Cache

Лучше всего подходит для:

```txt
User Profile
User Settings
User Notifications
User Orders
API Responses
```

---

## Server Cache (Next.js)

Лучше всего подходит для:

```txt
Public Pages
Blog Posts
Countries
Categories
SEO Pages
```

---

# Combining Cache Layers

Кеширование часто используется одновременно на нескольких уровнях.

Пример:

```txt
User
↓
Browser Cache
↓
CDN Cache
↓
Next.js Cache
↓
Database
```

---

Пример реального проекта:
logo.png

```txt
Browser Cache
+
CDN Cache
```

---

Countries API

```txt
HTTP Cache
+
CDN Cache
+
Next.js Cache
```

---

User Profile

```txt
React Query Cache
+
HTTP Private Cache
```

---

Важно:
HTTP Cache и App Cache не конкурируют друг с другом.
Очень часто они работают одновременно.

## Authentication vs Authorization

Authentication - кто ты?
Authorization - что тебе разрешено?

401 Unauthorized - не аутентифицирован
403 Forbidden - аутентифицирован, но нет прав

## Cookie Flags

HttpOnly

- запрещает доступ через JavaScript

Secure

- отправляется только по HTTPS

SameSite

- контролирует отправку cookie между сайтами
- Strict
- Lax
- None
