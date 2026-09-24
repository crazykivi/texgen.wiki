# Quick Start

## Сначала определись с веткой

| | `main` | `legacy` |
| --- | --- | --- |
| Интерфейс | CLI + GUI | только CLI |
| Зависимости | Fyne + CGO (gcc) | только stdlib Go |
| Файлы пакета | `main.go`, `cube.go`, `gui.go` | `main.go`, `cube.go` |

CLI-команды и флаги **одинаковые в обеих ветках** — различается только способ сборки
и наличие GUI. Разделы ниже помечены, где что применимо.

## Сборка

### legacy — без зависимостей

```bash
git checkout legacy
go build -o texgen .        # на Windows получится texgen.exe
```

Собирается мгновенно, работает везде, где есть Go. Никаких компиляторов C не нужно.

### main — с GUI

```bash
go mod tidy
go build -o texgen.exe .
```

Нужен C-компилятор (CGO для OpenGL-бэкенда Fyne):
- **Windows**: [WinLibs](https://winlibs.com/) **x86_64** (не i686!), `C:\mingw64\bin` в `PATH`;
- **Debian/Ubuntu**: `sudo apt install gcc libgl1-mesa-dev xorg-dev`;
- **macOS**: `xcode-select --install`.

Проверка: `gcc -dumpmachine` → `x86_64-w64-mingw32`, `go env CGO_ENABLED` → `1`.

Первая сборка занимает 5–15 минут (Fyne компилирует весь свой C-код), дальше — секунды.
Финальный exe без чёрного окна консоли:

```bash
go build -ldflags="-H=windowsgui -s -w" -o texgen.exe .
```

Запускать нужно весь пакет (`go run .`), а не `go run main.go`:
в `main` проект состоит из трёх файлов, в `legacy` — из двух.

## Первая текстура из картинки (CLI, обе ветки)

```bash
./texgen -colors 4 photo.jpg          # -> photo.svg, сетка 16x16
./texgen -nearest -colors 64 art.png  # пиксель-арт: без квантования, побайтово
```

Коротко о флагах режима: `-w -h` сетка, `-colors` потолок палитры,
`-px` экранный размер пикселя, `-nearest` сэмплинг, `-bright` яркость,
`-out` имя вывода. Полные таблицы — в README.

## Первая грань из куба (CLI, обе ветки)

```bash
./texgen cube -face right render.png   # -> render_right.svg
```

Грани: `top | left | right`. Если рендер jpg с однотонным фоном —
фон определится по цвету угла с допуском `-tol` (по умолчанию 12).

## Первая текстура через GUI (только main)

```bash
./texgen.exe gui
```

1. Перетащи картинку из проводника прямо в окно (или нажми «Обзор»).
2. Крути параметры стрелочками ▲▼ — превью пересчитывается само,
   с задержкой 300 мс, чтобы не дёргаться на каждом символе.
3. «Сохранить SVG»: напиши `stone` — получишь `stone.svg`, расширение добавится само.

Наборы параметров сохраняются пресетами (вкладка «Пресеты») и живут между запусками.
Подробности — на странице [[GUI]].

## Drag & drop на Windows (CLI)

Положи рядом с `texgen.exe` файл `convert.bat`:

```bat
@texgen.exe -colors 6 %1
```

Перетаскивай картинку на батник — SVG ляжет рядом с ней.
(В GUI этот батник не нужен: дроп работает прямо в окно.)
