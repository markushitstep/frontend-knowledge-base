# CORS

CORS (Cross-Origin Resource Sharing) — механизм, который контролирует доступ к ресурсам между разными Origin.

## What is Origin

Origin состоит из:

- Protocol
- Host
- Port

Примеры:

```txt
https://site.com
https://api.site.com
```

Разные Origin, потому что отличается host.

```txt
https://site.com
http://site.com
```

Разные Origin, потому что отличается protocol.

```txt
https://site.com:3000
https://site.com:5000
```

Разные Origin, потому что отличается port.

## Why CORS Exists

Без CORS любой сайт мог бы отправлять запросы от имени пользователя на другие сайты и получать ответы.
CORS является механизмом безопасности браузера.

Важно:

- CORS проверяет браузер.
- Сервер-сервер запросы не ограничиваются CORS.
- Postman не ограничивается CORS.

## Simple Request

Пример:

```js
fetch("https://api.site.com/users");
```

Браузер автоматически добавляет:

```http
Origin: https://site.com
```

Сервер отвечает:

```http
Access-Control-Allow-Origin: https://site.com
```

После этого браузер разрешает доступ к ответу.

## Preflight Request

Для некоторых запросов браузер сначала отправляет OPTIONS запрос.
Пример:

```js
fetch("https://api.site.com/users", {
  method: "POST",
  headers: {
    Authorization: "Bearer token",
  },
});
```

Сначала браузер отправляет:

```http
OPTIONS /users HTTP/1.1

Origin: https://site.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Authorization
```

Сервер отвечает:

```http
Access-Control-Allow-Origin: https://site.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Authorization
```

После этого отправляется основной POST запрос.

## Important Headers

### Access-Control-Allow-Origin

Разрешенный Origin.

```http
Access-Control-Allow-Origin: https://site.com
```

или

```http
Access-Control-Allow-Origin: *
```

---

### Access-Control-Allow-Methods

Разрешенные методы.

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

---

### Access-Control-Allow-Headers

Разрешенные заголовки.

```http
Access-Control-Allow-Headers: Authorization, Content-Type
```

---

### Access-Control-Allow-Credentials

Разрешает передачу cookies.

```http
Access-Control-Allow-Credentials: true
```

## Cookies and CORS

Для передачи cookies нужны оба условия:
С клиента:

```js
fetch(url, {
  credentials: "include",
});
```

С сервера:

```http
Access-Control-Allow-Credentials: true
```

При этом нельзя использовать:

```http
Access-Control-Allow-Origin: *
```
