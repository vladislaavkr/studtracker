# Правила оформлення коду проєкту «СтудТрекер»

1. **Назви файлів і папок:** пишемо малими латинськими літерами через дефіс (`index.html`, `tasks.html`, `add-task.html`, `task-details.html`, `group-overview.html`, `css/style.css`, `tests/testcases.md`).
2. **CSS-класи та стани:** використовуємо нижній регістр і дефіси (наприклад, `.task-card`, `.deadline-badge`, `.filters-bar`), а стани позначаємо префіксом `is-` (`.is-active`, `.is-urgent`, `.is-soon`).
3. **Відступи в коді:** 2 пробіли на рівень вкладеності в HTML і CSS.
4. **Кольори та базові стилі:** основні кольори та поверхні зберігаємо у змінних `:root` у `css/style.css` (`--bg-page`, `--bg-surface`, `--text-main`, `--accent-primary`, `--border-color`), використовуємо `box-sizing: border-box`.
5. **Структура сторінок:** використовуємо семантичні теги (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) та єдиний контейнер `.container`.