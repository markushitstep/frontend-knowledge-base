# DNS, CDN, Hosting, Domains

# Domain

Домен — человекочитаемый адрес сайта.

Примеры:

```txt
google.com
facebook.com
electroperedachi.com
```

Домен нужен для того, чтобы не запоминать IP адреса серверов.

Например:

```txt
142.250.74.78
```

гораздо сложнее запомнить чем:

```txt
google.com
```

---

# DNS

DNS (Domain Name System) — система преобразования доменного имени в IP адрес.

Пример:

```txt
google.com
↓
142.250.74.78
```

## How DNS Works

Пользователь вводит:

```txt
https://google.com
```

Браузер обращается к DNS серверу.

DNS сервер отвечает:

```txt
google.com → 142.250.74.78
```

После этого браузер знает куда отправлять запрос.

---

# DNS Records

## A Record

Связывает домен с IPv4 адресом.

```txt
google.com → 142.250.74.78
```

## AAAA Record

Связывает домен с IPv6 адресом.

## CNAME Record

Создает алиас для другого домена.

Пример:

```txt
www.site.com
↓
site.com
```

## MX Record

Используется для почты.

Пример:

```txt
mail.google.com
```

---

# Hosting

Хостинг — сервер, на котором размещено приложение.

На хостинге находятся:

- Frontend
- Backend
- Database
- Файлы проекта

Примеры:

- VPS
- Dedicated Server
- Cloud Hosting

Популярные платформы:

- Vercel
- Netlify
- AWS
- DigitalOcean
- Render

---

# CDN

CDN (Content Delivery Network) — сеть серверов расположенных в разных странах.

Используется для быстрой доставки статических файлов.

Например:

- CSS
- JS
- Images
- Videos

---

## CDN Example

Сайт расположен в Германии.

Пользователь открывает сайт из Украины.

Без CDN:

```txt
User
↓
Germany Server
```

С CDN:

```txt
User
↓
CDN Node Kyiv
↓
Germany Server (при необходимости)
```

Пользователь получает файл от ближайшего сервера.

---

## CDN Benefits

- Быстрее загрузка сайта
- Меньше нагрузка на основной сервер
- Глобальное масштабирование
- Защита от DDoS

---

# What Happens After Entering URL

Пользователь вводит:

```txt
https://google.com
```

1. DNS Lookup

```txt
google.com → IP address
```

2. TCP Connection

Устанавливается соединение с сервером.

3. TLS Handshake

Если используется HTTPS.

4. HTTP Request

Браузер отправляет запрос.

5. HTTP Response

Сервер отправляет ответ.

6. Browser Parsing

Браузер парсит HTML.

7. Resource Loading

Загружаются:

- CSS
- JS
- Images

8. Rendering

Страница отображается пользователю.

---

# Interview Questions

- Что такое DNS?
- Что делает DNS сервер?
- Что такое CDN?
- Зачем нужен CDN?
- Что такое Hosting?
- Чем домен отличается от хостинга?
- Что такое A Record?
- Что такое CNAME?
- Что происходит после ввода URL в браузере?
