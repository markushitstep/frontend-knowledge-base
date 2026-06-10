# Cookies, LocalStorage, SessionStorage

Браузер предоставляет несколько способов хранения данных на стороне клиента.

Основные:

- Cookies
- LocalStorage
- SessionStorage

# Cookies

Cookie — небольшие данные, которые браузер хранит и автоматически отправляет серверу при каждом запросе.

Пример:

```http
Set-Cookie: session=123
```

Следующий запрос:

```http
GET /profile HTTP/1.1

Cookie: session=123
```

## Cookie Limits

- Размер одной cookie ≈ 4 KB
- Ограничено количество cookie на домен

## Cookie Lifetime

### Session Cookie

Удаляется после закрытия браузера.

```http
Set-Cookie: session=123
```

### Persistent Cookie

Живет до указанного срока.

```http
Set-Cookie: session=123; Max-Age=3600
```

или

```http
Set-Cookie: session=123; Expires=Wed, 11 Jun 2026 12:00:00 GMT
```

## Cookie Flags

### HttpOnly

Запрещает доступ к cookie через JavaScript.

```js
document.cookie;
```

не сможет прочитать такую cookie.
Используется для защиты от XSS.

---

### Secure

Cookie передается только по HTTPS.

```http
Set-Cookie: session=123; Secure
```

---

### SameSite

Контролирует передачу cookie между разными сайтами.

Варианты:

- Strict
- Lax
- None

## Main Purpose

Чаще всего используются для:

- Авторизации
- Сессий
- Refresh Token

---

# LocalStorage

Хранилище данных в браузере.
Данные сохраняются даже после закрытия браузера.

Пример:

```js
localStorage.setItem("theme", "dark");

const theme = localStorage.getItem("theme");
```

## Lifetime

Хранится бессрочно пока:

- не вызвать removeItem
- не вызвать clear
- пользователь не очистит данные сайта

## Limits

Обычно:

```txt
5-10 MB
```

## Main Purpose

- Тема сайта
- Настройки пользователя
- Корзина
- Черновики
- UI состояние

---

# SessionStorage

Похож на LocalStorage.

Главное отличие:
Данные существуют только пока открыта вкладка браузера.
После закрытия вкладки удаляются.

Пример:

```js
sessionStorage.setItem("currentStep", "2");
```

## Main Purpose

- Многошаговые формы
- Временное состояние страницы
- Данные одной вкладки

---

# Security

## HTTPS

HTTPS использует TLS шифрование.
Защищает данные во время передачи по сети.

Шифруются:

- Cookie
- Пароли
- Headers
- Body запросов

HTTPS не защищает от:

- XSS
- Вирусов
- Вредоносных расширений

---

## XSS

XSS (Cross-Site Scripting) — выполнение чужого JavaScript на странице сайта.

Основная угроза:

- чтение LocalStorage
- чтение SessionStorage
- выполнение действий от имени пользователя

### Protection

- не использовать innerHTML без необходимости
- осторожно использовать dangerouslySetInnerHTML
- валидировать пользовательский ввод

---

## Why HttpOnly Cookie

LocalStorage и SessionStorage доступны любому JavaScript на странице.

При XSS злоумышленник может прочитать:

```js
localStorage.getItem("token");
sessionStorage.getItem("token");
```

HttpOnly Cookie недоступны для JavaScript.
Поэтому для чувствительных данных считаются более безопасными.
