# AGENTS.md — Сайт клінінгу з фото «до і після» і цінами

Завдання DevGuide: https://devguide.com.ua/practice/cleaning-before-after-slider · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `sliders`: Три незалежні повзунки працюють мишею, пальцем і клавіатурою.
- `pairs`: Зображення до і після однакової композиції, підписи не змінюють місце.
- `prices`: Три пакети й мінімальне замовлення відповідають джерелу.
- `booking`: Кнопка заявки відкриває лише локальне повідомлення.
- `layout`: На 375px немає зайвого скролу; картинки не стрибають.
- `honesty`: Усі приклади підписані як навчальні, без вигаданих відгуків та сертифікатів.

Паспорт: `task.slug` = `cleaning-before-after-slider`, `task.version` = `1.0.0`.
