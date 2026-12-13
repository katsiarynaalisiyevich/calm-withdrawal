# Лендинг «Спокойный вывод» Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Собрать одностраничный лендинг `index.html` в папке `landing`, который за десять секунд объясняет, что такое «Спокойный вывод», для кого и зачем.

**Architecture:** Один файл `index.html`, стили в `<style>`, небольшой скрипт в `<script>` для кнопки-заглушки. Одна колонка, секции сверху вниз; каждая задача владеет своей секцией и своим блоком стилей, помеченным комментарием `/* === имя === */`.

**Tech Stack:** HTML, CSS, чуть-чуть JavaScript. Никаких библиотек, внешних шрифтов и картинок. Проверка: grep и Playwright MCP.

**Spec:** [2026-12-13-landing-design.md](../specs/2026-12-13-landing-design.md)

## Global Constraints

- Один файл `index.html` прямо в папке `landing`, стили внутри; ни одного запроса в сеть.
- Язык страницы русский, `<html lang="ru">`, обращение на «вы».
- Палитра: фон `#FFFFFF`, текст `#212322`, акцент `#1D705A`, мятный `#DFF6EB`, скругление `8px`, колонка не шире `720px`.
- Шрифты: заголовки `Georgia, serif` (вес 300–400), текст `system-ui, Arial, sans-serif`.
- Название биржи не пишем, только «наша биржа». Логотипа и картинок нет.
- Запрещено в тексте: «легально», «безопасно» как гарантия, «меньше налог», любые цифры налога и лимитов.
- Главное действие: кнопка «Сравнить пути вывода», пока заглушка.
- Каждая задача заканчивается коммитом; в сообщении коммита последняя строка `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.

## Review Focus

1. Экран 320–360 px: нет горизонтальной прокрутки, кнопка не вылезает (проверяется в задаче 5).
2. JavaScript выключен: страница читается целиком, заглушка не ломает текст (задача 4).
3. Увеличенный размер шрифта в браузере: заголовок не обрезается (задача 2).
4. Клавиатура: у кнопок виден фокус, кнопка нажимается Enter (задача 4).
5. Нет запросов наружу и нет запрещённых фраз (задача 5).

---

## Общий контракт (все задачи опираются на него)

Секции в `<body>`, в таком порядке:

| id | Тег | Владелец |
|---|---|---|
| `hero` | `<header>` | задача 2 |
| `how` | `<section>` | задача 3 |
| `cta` | `<section>` | задача 4 |
| `disclaimer` | `<footer>` | задача 4 |

CSS-переменные в `:root`: `--bg`, `--text`, `--accent`, `--mint`, `--radius`, `--maxw`.
Общие классы: `.wrap` (колонка, `max-width: var(--maxw)`, центр, боковые отступы 20px), `.btn` (кнопка-ссылка).
Кнопки «Сравнить пути вывода» помечены атрибутом `data-compare`.

---

### Task 1: Каркас и стили

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: каркас из контракта выше: `<!doctype html>`, `lang="ru"`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>Спокойный вывод</title>`, блок `:root` с переменными, базовые стили `body`, `h1`–`h3`, `.wrap`, `.btn`, `.btn:focus-visible`, и четыре пустые секции с id `hero`, `how`, `cta`, `disclaimer`. Блоки стилей помечены `/* === base === */`, `/* === hero === */`, `/* === how === */`, `/* === cta === */`, `/* === disclaimer === */`. Блоки `/* === hero === */` и далее пусты, их наполняют задачи 2–4. Перед `</body>` пустой `<script></script>`.

- [ ] **Step 1: Проверка до работы.** Run: `grep -c 'id="hero"' index.html`. Expected: ошибка «No such file».
- [ ] **Step 2: Создать `index.html`** по контракту. `.btn`: фон `--accent`, белый текст, `border-radius: var(--radius)`, padding не меньше 14px 24px, размер текста 18px, вес 500; на экране уже 600px кнопка во всю ширину колонки. `body`: цвет `--text`, фон `--bg`, `line-height: 1.5`, текст 16px.
- [ ] **Step 3: Проверить.** Run: `for id in hero how cta disclaimer; do grep -c "id=\"$id\"" index.html; done; grep -c 'lang="ru"' index.html; grep -c 'viewport' index.html`. Expected: шесть строк `1`.
- [ ] **Step 4: Коммит.** `git add index.html && git commit -m "Add page skeleton and base styles"` (+ строка Co-Authored-By).

### Task 2: Первый экран

**Files:**
- Modify: `index.html` (секция `#hero` и блок `/* === hero === */`)

**Interfaces:**
- Consumes: контракт, `.wrap`, `.btn`, переменные из задачи 1.
- Produces: в `#hero` заголовок `h1`, подзаголовок `p.lead`, кнопка `a.btn[data-compare][href="#cta"]`.

- [ ] **Step 1: Тест до работы.** Run: `grep -c 'Деньги пришли в крипте' index.html`. Expected: `0`.
- [ ] **Step 2: Наполнить `#hero`** точным текстом:
  - `h1`: «Деньги пришли в крипте. Давайте разберёмся спокойно.»
  - `p.lead`: «Для тех, кто из Беларуси работает на зарубежного заказчика и впервые выводит оплату из крипты в обычные деньги.»
  - кнопка: «Сравнить пути вывода».
  Стили: h1 с `Georgia`, вес 300, цвет `--accent`, размер `clamp(2rem, 7vw, 3.5rem)` (чтобы увеличенный шрифт не обрезался, без фиксированной высоты); у `#hero` большие верхний и нижний отступы; текст и кнопка помещаются на экране 360×640 без прокрутки.
- [ ] **Step 3: Проверить.** Run: `grep -c 'Деньги пришли в крипте. Давайте разберёмся спокойно.' index.html; grep -c 'data-compare' index.html`. Expected: `1` и `1`.
- [ ] **Step 4: Коммит.** `git add index.html && git commit -m "Add hero section"` (+ Co-Authored-By).

### Task 3: Блок «проблема → решение»

**Files:**
- Modify: `index.html` (секция `#how` и блок `/* === how === */`)

**Interfaces:**
- Consumes: контракт, `.wrap`, переменные.
- Produces: в `#how` три карточки `article.pair`; в каждой `h3.problem` и `p.solution`.

- [ ] **Step 1: Тест до работы.** Run: `grep -c 'class="pair"' index.html`. Expected: `0`.
- [ ] **Step 2: Наполнить `#how`.** Три `article.pair` с точным текстом:
  1. `h3.problem` «Непонятно, что можно и что нужно» / `p.solution` «Ясность: несколько вопросов о вашей ситуации и понятный ответ, на что обратить внимание.»
  2. «Страшно, что спросят, откуда деньги» / «Чек-лист документов: что собрать и как объяснить источник средств.»
  3. «Комиссии съедают деньги на каждом шаге» / «Честное сравнение путей: итоговая стоимость каждого, наша биржа один из вариантов.»
  Стили: фон секции `--mint`; на телефоне карточки друг под другом, перед `p.solution` стрелка `→` через `::before`; от 720px три карточки в ряд (`display: grid`, три колонки), карточки с белым фоном и `--radius`.
- [ ] **Step 3: Проверить.** Run: `grep -c 'class="pair"' index.html`. Expected: `3`.
- [ ] **Step 4: Коммит.** `git add index.html && git commit -m "Add problem-solution block"` (+ Co-Authored-By).

### Task 4: Призыв к действию и оговорка

**Files:**
- Modify: `index.html` (секции `#cta`, `#disclaimer`, блоки `/* === cta === */`, `/* === disclaimer === */`, и `<script>`)

**Interfaces:**
- Consumes: контракт, `.wrap`, `.btn`, атрибут `data-compare`.
- Produces: в `#cta` `h2`, кнопка `button.btn[data-compare]` и скрытый `p#soon[hidden]`; в `#disclaimer` один `p`. Функция `showSoon(): void` в `<script>`: показывает `#soon` (убирает `hidden`) и прокручивает к нему, вешается на click всех `[data-compare]`.

- [ ] **Step 1: Тест до работы.** Run: `grep -c 'id="soon"' index.html`. Expected: `0`.
- [ ] **Step 2: Наполнить `#cta`.** `h2` «Назовите сумму, и мы покажем, сколько стоит каждый путь»; `button.btn[data-compare]` с текстом «Сравнить пути вывода»; `p#soon` с `hidden` и текстом «Помощник пока в разработке». Если JavaScript выключен, страница остаётся читаемой, а скрытая строка просто не показывается.
- [ ] **Step 3: Наполнить `#disclaimer`.** Один `p`: «Это не юридическая и не налоговая консультация. Правила меняются. Там, где мы не уверены, так и скажем: проверьте у юриста или налогового консультанта.» Стили: размер 15–16px, цвет `--text`, не светло-серый, сверху тонкая линия.
- [ ] **Step 4: Написать `showSoon`** в `<script>`: обработчик на все `[data-compare]` (в том числе кнопку из `#hero`). Фокус-стиль кнопок из задачи 1 должен быть виден.
- [ ] **Step 5: Проверить.** Run через Playwright: открыть `file:///…/index.html`, нажать `[data-compare]`, убедиться, что `#soon` не `hidden`. Expected: текст «Помощник пока в разработке» виден. Дополнительно `grep -c 'Это не юридическая и не налоговая консультация' index.html`. Expected: `1`.
- [ ] **Step 6: Коммит.** `git add index.html && git commit -m "Add call to action, disclaimer and stub button"` (+ Co-Authored-By).

### Task 5: Финальная проверка с телефона

**Files:**
- Modify: `index.html` (только исправления по итогам проверки)

**Interfaces:**
- Consumes: готовая страница из задач 1–4.
- Produces: страница, прошедшая все пункты ниже; скриншоты не коммитятся.

- [ ] **Step 1: Размеры.** Через Playwright (`browser_resize`, затем `browser_evaluate`) для ширин 320, 360, 390, 1280 проверить `document.documentElement.scrollWidth <= window.innerWidth`. Expected: `true` на всех четырёх.
- [ ] **Step 2: Первый экран на 360×640.** Скриншот: виден заголовок, подзаголовок, кнопка без прокрутки. Expected: все три на экране.
- [ ] **Step 3: Сеть.** `browser_network_requests` после загрузки. Expected: ни одного запроса, кроме самого файла; в консоли нет ошибок.
- [ ] **Step 4: Запрещённые фразы.** Run: `grep -ciE 'легальн|безопасн|меньше налог|[0-9]+ ?%' index.html`. Expected: `0`. Заодно `grep -c 'Dzengi' index.html`. Expected: `0`, кроме комментариев в CSS.
- [ ] **Step 5: Клавиатура.** Tab до кнопки, Enter. Expected: фокус виден, появляется «Помощник пока в разработке».
- [ ] **Step 6: Исправить найденное.** Править только то, что не прошло, затем повторить упавший шаг.
- [ ] **Step 7: Коммит.** `git add index.html && git commit -m "Fix issues found in mobile check"` (+ Co-Authored-By). Если исправлений не было, коммит не нужен, сказать об этом.

---

## Self-review

- Покрытие дизайна: первый экран (2), три пары (3), призыв, заглушка, оговорка (4), вид и палитра (1), критерии готовности (5). Пробелов нет.
- Имена согласованы: `#hero`, `#how`, `#cta`, `#disclaimer`, `#soon`, `.pair`, `.btn`, `data-compare`, `showSoon`.
- Пропорция: план короче кода по смыслу, тексты даны только там, где дизайн фиксирует точные слова.
