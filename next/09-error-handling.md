# Next.js — Error Handling

# Виды ошибок

В Next.js существует два вида ошибок:

- Expected Errors (ожидаемые ошибки)
- Uncaught Exceptions (необработанные исключения)

Главная идея Next.js:

- ожидаемые ошибки являются частью бизнес-логики приложения;
- неожиданные ошибки означают, что приложение оказалось в аварийном состоянии.

---

# Expected Errors

Expected Errors — это ошибки, которые могут регулярно происходить во время работы приложения.

Например

- пользователь не заполнил форму;
- неверный пароль;
- пользователь уже существует;
- товар закончился;
- товар не найден;
- пользователь не авторизован;
- недостаточно прав;
- API вернул 400/401/403/404/409.

Такие ошибки НЕ означают, что приложение сломалось. Их необходимо отображать как обычное состояние интерфейса.

---

# Server Functions (Server Actions)

Для ожидаемых ошибок рекомендуется возвращать данные.

Например

```tsx
"use server";

export async function createUser(prevState, formData) {
  const email = formData.get("email");

  if (!email) {
    return {
      error: "Введите email",
    };
  }

  return {
    success: true,
  };
}
```

На клиенте используется

```tsx
useActionState();
```

```tsx
const [state, action] = useActionState(createUser, {});
```

```tsx
{
  state.error && <p>{state.error}</p>;
}
```

---

# Почему не throw

Плохо

```tsx
if (!email) {
  throw new Error("Введите email");
}
```

Потому что это обычная бизнес-логика.

Правильно

```tsx
if (!email) {
  return {
    error: "Введите email",
  };
}
```

---

# try/catch в Server Functions

При работе с

- базой данных;
- внешним API;
- файловой системой;
- любыми внешними сервисами;

рекомендуется использовать try/catch.

Причина простая:

Мы никогда заранее не знаем, когда может произойти неожиданное исключение.

Например

- база данных перестала отвечать;
- backend упал;
- отсутствует интернет;
- произошла ошибка библиотеки;
- response.json() выбросил исключение.

Поэтому нормальная практика — весь запрос помещать в try/catch.

Например

```tsx
"use server";

export async function createUser(prevState, formData) {

    try {

        const response = await fetch(...);

        if (response.status === 409) {
            return {
                error: "Пользователь уже существует"
            };
        }

        if (!response.ok) {
            return {
                error: "Не удалось создать пользователя"
            };
        }

        return {
            success: true
        };

    } catch {

        return {
            error: "Сервис временно недоступен"
        };

    }

}

```

Если необходимо показать резервный интерфейс

```tsx
catch(error) {
    throw error;
}
```

↓

```
error.tsx
```

---

# Server Components

Логика абсолютно такая же. При работе с fetch или базой данных также рекомендуется использовать try/catch.

Например

```tsx
export default async function Page() {

    try {

        const response = await fetch(...);

        if (response.status === 401) {
            redirect("/login");
        }

        if (response.status === 404) {
            notFound();
        }

        if (!response.ok) {
            return <ErrorMessage />;
        }

        const data = await response.json();

        return <Products data={data} />;

    } catch {

        return <ErrorMessage />;

    }

}
```

Получается

```
Ожидаемая ошибка

↓

return

↓

локальный UI
```

```
Неожиданное исключение

↓

catch

↓

локальный UI
```

Если необходимо показать резервный интерфейс

```tsx
catch(error) {
    throw error;
}
```

↓

```
error.tsx
```

---

# Когда использовать throw

throw используется только тогда, когда продолжать работу страницы невозможно.

Например

- неожиданно упала база данных;
- ошибка библиотеки;
- невозможно продолжить рендер;
- критическая ошибка приложения.

```
throw

↓

error.tsx
```

---

# notFound()

Если данные отсутствуют

```tsx
if (!product) {
  notFound();
}
```

Next автоматически покажет

```
not-found.tsx
```

---

# redirect()

Если необходимо перейти на другой маршрут

```tsx
if (!user) {
  redirect("/login");
}
```

---

# Uncaught Exceptions

Это неожиданные ошибки приложения.

Например

- база данных перестала работать;
- ошибка в коде;
- undefined;
- ошибка библиотеки;
- невозможное состояние приложения.

Такие ошибки рекомендуется выбрасывать

```tsx
throw new Error(...)
```

если локально обработать их невозможно.

---

# error.tsx

Для обработки необработанных исключений используется

```
error.tsx
```

Он автоматически становится React Error Boundary для текущего Route Segment. Если ошибка дошла до него — текущий сегмент полностью заменяется резервным интерфейсом.

# Вложенные Error Boundary

Ошибки всегда поднимаются вверх до ближайшей родительской границы.

Например

```
app
│
├── error.tsx
│
└── dashboard
    │
    ├── error.tsx
    │
    └── settings
        │
        ├── error.tsx
        │
        └── page.tsx
```

Ошибка внутри

```
settings/page.tsx
```

сначала попадет в

```
settings/error.tsx
```

Если его нет

↓

```
dashboard/error.tsx
```

Если и его нет

↓

```
app/error.tsx
```

---

# global-error.tsx

Если ошибка произошла в

```
app/layout.tsx
```

обычный

```
error.tsx
```

не сможет ее обработать.

Для этого используется

```
global-error.tsx
```

Он полностью заменяет Root Layout. Поэтому внутри обязательно должны быть

```tsx
<html>
<body>
```

---

# Custom Error Boundary

Кроме

```
error.tsx
```

можно создать собственный Error Boundary.

Например

```tsx
<CustomErrorBoundary fallback={<ChartError />}>
  <Chart />
</CustomErrorBoundary>
```

Если ошибка возникнет внутри графика заменится только график. Остальная страница продолжит работать.

---

# Ошибки в обработчиках событий

Обычные Error Boundary НЕ перехватывают ошибки

- onClick;
- setTimeout;
- Promise;
- async/await после завершения рендера.

Например

```tsx
async function handleClick() {

    try {

        await fetch(...);

    } catch {

        setError("Ошибка");

    }

}
```

Обычно используется

```tsx
useState();
```

или

```tsx
useReducer();
```

Получается

```
try

↓

catch

↓

setError()

↓

повторный рендер

↓

отображение ошибки
```

---

# startTransition

Если необходимо передать ошибку из обработчика событий в Error Boundary

используется

```tsx
startTransition(() => {
  throw new Error();
});
```

В этом случае ошибка попадет в ближайший Error Boundary.
