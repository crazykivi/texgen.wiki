# Recipes

Готовые команды под типовые задачи. Везде `texgen` можно заменить на `go run .`.
В начале — сводная таблица, ниже — детали по каждому рецепту.

| Задача | Команда |
| --- | --- |
| Блок из wiki-рендера | `texgen cube -face top -colors 6 -out stone.svg Stone.png` |
| Deepslate-версия текстуры | `texgen cube -face top -colors 6 -bright 0.55 -out deepslate.svg Stone.png` |
| Затенённые бока из плоской базы | `texgen -nearest -colors 64 -bright 0.8 -out side_l.svg base.png` |
| 32×32 для хай-рез пака | `texgen -w 32 -h 32 -colors 8 -px 2 big.jpg` |
| Лосслесс пиксель-арт | `texgen -nearest -colors 64 original.png` |
| Тёмный фон под текст (UI) | `texgen -colors 5 -bright 0.6 photo.jpg` |
| Пакетная обработка | `texgen cube -face right a.png b.png c.png` |

## 1. Камень и любой блок из рендера Wiki

```bash
texgen cube -face top -colors 6 -out stone.svg Stone_JE2_BE2.png
```

`top` удобен тем, что это эталонная грань для unshade (коэффициент x1.00):
ничего не домножается, палитра остаётся «как в игре». Для блоков с одинаковыми
гранями (камень, земля, руды) разницы с `left`/`right` после unshade не будет,
но `top` дешевле по сюрпризам.

## 2. Deepslate-версия той же текстуры

```bash
texgen cube -face top -colors 6 -bright 0.55 -out dirt_deep.svg Dirt_JE2_BE2.png
```

Отдельный deepslate-рендер искать не нужно: deepslate — это та же текстура,
затемнённая примерно на 45%. `-bright` применяется до палитры, так что hex в
SVG сразу будут «глубинные».

## 3. Затенённые бока для своего рендера куба

Если рисуешь собственные изо-рендеры и хочешь грани «как в MC»
(верх светлый, левый бок темнее, правый ещё темнее):

```bash
# вариант А: снять с рендера, сохранив авторское затенение
texgen cube -face left  -unshade=false -out block_left.svg  my_render.png
texgen cube -face right -unshade=false -out block_right.svg my_render.png

# вариант Б: собрать из плоской базы
texgen -nearest -colors 64 -bright 0.8 -out side_l.svg base.png
texgen -nearest -colors 64 -bright 0.6 -out side_r.svg base.png
```

В варианте А unshade **выключен** намеренно: здесь затенение — фича, а не дефект.
В варианте Б `-nearest -colors 64` сохраняет исходную палитру побайтово,
а `-bright` только умножает яркость.

## 4. 32×32 для хай-рез ресурс-пака

```bash
texgen -w 32 -h 32 -colors 8 -px 2 big.jpg
```

`-px 2` держит размер файла в разумных рамках: width SVG = 32·2 = 64.
Для 16×16 по умолчанию px=4 (width 64) — те же экранные пропорции.

## 5. Лосслесс пиксель-арт

```bash
texgen -nearest -colors 64 original.png
```

Если в исходнике ≤ 64 цветов (любой игровой PNG), квантование не включается
вообще: палитра берётся как есть, конвертация побайтово точная.
`-nearest` вместо усреднения гарантирует, что ни один пиксель не «поплывёт».

## 6. Тёмная текстура-фон под текст (UI, темы сайта)

```bash
texgen -colors 5 -bright 0.6 photo.jpg
```

Мало цветов + затемнение = фактура, которая не спорит с текстом поверх.
Дальше SVG кладётся в CSS как есть:

```css
background-image: url('/dirt.svg');
background-size: 192px 192px;   /* 16 texel × 12 экранных px */
image-rendering: pixelated;
```

Именно так земля и камень лежат в фонах Minecraft-темы этого сайта.

## 7. Земля и камень одной пачкой

```bash
texgen cube -face right -colors 5 -out dirt.svg  Dirt_JE2_BE2.png
texgen cube -face top   -colors 6 -out stone.svg Stone_JE2_BE2.png
```

## 8. Пакетная обработка

```bash
texgen cube -face right a.png b.png c.png
```

Один вызов — все файлы, у каждого свой вывод `имя_грань.svg`.
Нюанс: в Windows `cmd` не раскрывает `*` — перечисляй файлы явно
или запускай из PowerShell/Git Bash.

См. также: [[Cube Mode]] — что значат флаги и как работает unshade;
[[Troubleshooting]] — таблица симптомов и лечений.