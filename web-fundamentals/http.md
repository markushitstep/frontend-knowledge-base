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
