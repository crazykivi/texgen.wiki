# Quick Start

## Сборка

```bash
go mod init texgen    # один раз, если ещё нет go.mod
go build -o texgen .  # на Windows получится texgen.exe
```

Запускать нужно весь пакет (`go run .`), а не `go run main.go`:
проект состоит из двух файлов, `main.go` и `cube.go`.

## Первая текстура из картинки

```bash
./texgen -colors 4 photo.jpg          # -> photo.svg, сетка 16x16
./texgen -nearest -colors 64 art.png  # пиксель-арт: без квантования, побайтово
```

Коротко о флагах режима: `-w -h` сетка, `-colors` потолок палитры,
`-px` экранный размер пикселя, `-nearest` сэмплинг, `-bright` яркость,
`-out` имя вывода. Полные таблицы — в README.

## Первая грань из куба

```bash
./texgen cube -face right render.png   # -> render_right.svg
```

Грани: `top | left | right`. Если рендер jpg с однотонным фоном —
фон определится по цвету угла с допуском `-tol` (по умолчанию 12).

## Drag & drop на Windows

Положи рядом с `texgen.exe` файл `convert.bat`:

```bat
@texgen.exe -colors 6 %1
```

Перетаскивай картинку на батник — SVG ляжет рядом с ней.

## Куда дальше

- [[Cube Mode]] — как выбрать грань и не получить мыло;
- [[Recipes]] — готовые команды под типовые задачи;
- если что-то пошло не так — [[Troubleshooting]].