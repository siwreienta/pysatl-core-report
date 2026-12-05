# Учебная работа по PySATL Core, epic #128

Проект: https://github.com/PySATL/pysatl-core
Исходное задание: https://github.com/PySATL/pysatl-core/issues/128

Этот репозиторий хранит учебный отчёт и исследовательские материалы отдельно от исходного кода PySATL Core.

## Сборка

Основной документ — `report/main.tex`. Для локальной сборки нужен XeLaTeX и шрифты DejaVu Serif в `report/fonts/` (`DejaVuSerif.ttf`, `DejaVuSerif-Bold.ttf`, `DejaVuSerif-Italic.ttf`, `DejaVuSerif-BoldItalic.ttf`). Шрифты не входят в репозиторий.

```sh
cd report
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```
