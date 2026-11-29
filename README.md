# Bang & Olufsen Landing

Адаптивний лендінг за макетом Figma «v2 B&O» (320 / 744 / 1260). Збірка: Vite + Pug + SCSS, без JavaScript.

## Команди

| Команда           | Що робить                                                        |
| ----------------- | ---------------------------------------------------------------- |
| `npm install`     | встановлює залежності                                            |
| `npm run dev`     | запускає dev-сервер Vite                                         |
| `npm run build`   | збирає сайт у `dist/`                                            |
| `npm run preview` | локально показує зібраний `dist/`                                |
| `npm run images`  | генерує AVIF, WebP і JPEG з `images-src/` у `src/assets/images/` |
| `npm run lint`    | Stylelint + Prettier                                             |

## Модульна сітка

| Ширина | Колонки | Колонка | Gutter | Margin |
| ------ | ------- | ------- | ------ | ------ |
| 320    | 2       | 130px   | 20px   | 20px   |
| 744    | 6       | 80px    | 24px   | 72px   |
| 1260   | 12      | 63px    | 24px   | 120px  |

Контент на 1260 — 1020px (`--container-max-width`). Значення живуть у `abstracts/_tokens.scss` (map `$layout`) і виводяться в `:root` як CSS custom properties.

## Дизайн-токени

Усі токени — у `src/styles/abstracts/_tokens.scss`: кольори (`$colors`), шрифт Manrope 400/700 (`$fonts`), радіуси (`$radii`), адаптивні розміри (`$layout`), брейкпоінти 744 / 1260 (`_breakpoints.scss`). Значення з позначкою (?) звіряються в Figma Inspect.

## Методологія: BEM + SMACSS

Стилі розкладені за категоріями SMACSS, класи іменуються за BEM (`block__element--modifier`, перевіряє Stylelint):

| SMACSS    | Папка                | Приклади                                 |
| --------- | -------------------- | ---------------------------------------- |
| Base      | `styles/base/`       | `:root`-токени, reset, типографіка       |
| Layout    | `styles/layout/`     | `.l-container`, `.l-grid` (префікс `l-`) |
| Module    | `styles/components/` | BEM-блоки (нижче)                        |
| State     | `styles/state/`      | `.is-open`, `.is-active`                 |
| Utilities | `styles/utilities/`  | `.visually-hidden`                       |

## Декомпозиція на БЕМ-блоки

- `header` — `__logo`, `__actions`; містить `icon-button` (телефон, бургер)
- `icon-button` — `--phone` (номер з'являється при hover), `--burger`, `--close`
- `menu` — оверлей: `__list`, `__item`, `__link`, `__phone`, `__cta`
- `hero` — `__image`, `__title`
- `section-title` — заголовок секції (Recommended, Contact us тощо)
- `product-card` — `__image`, `__name`, `__text`, `__price` (3 однакові картки)
- `category` — `__image` (×2), `__title` (Portable speakers, Earphones, Smart Home)
- `button` — `--primary`; стани default / hover / pressed
- `feature` — блок «Timeless…»: фон, `__title`, `__text`
- `form` — `__field`, `__submit`
- `field` — `--textarea`; стани default / hover / focus / filled
- `contacts` — `__item`, `__label`, `__value`
- `picture` — обгортка адаптивного зображення (AVIF / WebP / JPEG)

Однакові за виглядом елементи — один блок із модифікаторами, а не окремі блоки.

## Структура

```
src/
├── assets/{images,icons}/  # зображення (після npm run images), SVG
├── components/             # Pug-блоки
├── data/                   # дані (site, ...)
├── includes/               # meta, fonts
├── layouts/main.pug
├── mixins/                 # +picture, ...
├── pages/index.pug
└── styles/{base,layout,components,state,utilities,abstracts}/
```
