# Lighthouse & Core Web Vitals

# Lighthouse

Lighthouse — инструмент Google для анализа качества веб-приложения.

Запуск:

```txt
Chrome DevTools
↓
Lighthouse
↓
Generate Report
```

---

## Lighthouse Checks

### Performance

Производительность приложения.

Проверяет:

- скорость загрузки
- скорость рендера
- оптимизацию ресурсов

---

### Accessibility

Доступность приложения.

Проверяет:

- alt для изображений
- aria атрибуты
- контрастность
- навигацию с клавиатуры

---

### Best Practices

Лучшие практики разработки.

Проверяет:

- HTTPS
- ошибки в консоли
- безопасность

---

### SEO

Базовая SEO оптимизация.

Проверяет:

- title
- meta description
- robots
- индексируемость страницы

---

# Core Web Vitals

Core Web Vitals — набор метрик производительности от Google.
Используются для оценки пользовательского опыта.

---

# LCP

Largest Contentful Paint
Показывает время загрузки самого большого видимого элемента страницы.

Примеры:

- Hero Image
- Большой заголовок
- Баннер

Хорошо:

```txt
≤ 2.5s
```

Плохо:

```txt
> 4s
```

---

## Как улучшить LCP

- CDN
- оптимизация изображений
- lazy loading
- уменьшение размера JS
- SSR / SSG

---

# CLS

Cumulative Layout Shift

Показывает насколько сильно прыгает интерфейс во время загрузки.

Пример:

Пользователь нажал кнопку.
В этот момент загрузилась реклама.
Кнопка сместилась.
Получили CLS.

---

## Как улучшить CLS

Указывать размеры:

```html
<img width="300" height="200" />
```

Резервировать место под:

- изображения
- рекламу
- динамический контент

---

# INP

Interaction to Next Paint
Показывает насколько быстро приложение реагирует на действия пользователя.
Пример:

```txt
Click
↓
Обработка
↓
Обновление UI
```

Хорошо:

```txt
≤ 200ms
```

---

## Как улучшить INP

- уменьшать тяжелые вычисления
- мемоизация
- code splitting
- virtualization

---

# Common Optimizations

## Lazy Loading

Загружать ресурсы только когда они нужны.

```html
<img loading="lazy" />
```

---

## Code Splitting

Разделение JS на чанки.

React:

```js
const Page = lazy(() => import("./Page"));
```

---

## Tree Shaking

Удаление неиспользуемого кода из bundle.

---

## Image Optimization

Использовать:

- WebP
- AVIF

Сжимать изображения.

---

## CDN

Раздавать статические файлы через CDN.

---

# Interview Questions

- Что такое Lighthouse?
- Что такое Core Web Vitals?
- Что измеряет LCP?
- Что измеряет CLS?
- Что измеряет INP?
- Как уменьшить размер bundle?
- Что такое Lazy Loading?
- Что такое Code Splitting?
- Как улучшить производительность React приложения?
