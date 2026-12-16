---
title: "Подготовка слайдов для защиты дипломных работ"
---

# Подготовка слайдов для защиты дипломных работ

Для презентаций с формулами удобно использовать класс [Beamer](https://ctan.org/pkg/beamer). Он входит в TeX Live и доступен в MiKTeX. Инструкции ниже рассчитаны на **pdfLaTeX** и исходники в **UTF-8**.

## Установка и сборка

Установите дистрибутив TeX, как описано на странице [про disser](disser.md#installation). В MiKTeX пакет `beamer` и его зависимости можно установить через **MiKTeX Console → Packages** или по запросу при сборке. В TeX Live с менеджером `tlmgr`:

```sh
tlmgr install beamer
```

Если TeX Live установлен пакетным менеджером Linux, используйте его же для установки дополнительных пакетов.

Сохраните следующий пример как `slides.tex` в UTF-8:

```latex
\documentclass[aspectratio=169]{beamer}
\usepackage[T2A]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[english,russian]{babel}
\usetheme{Madrid}

\title{Название работы}
\author{Имя Фамилия}
\institute{Санкт-Петербургский государственный университет}
\date{\today}

\begin{document}

\begin{frame}
  \titlepage
\end{frame}

\begin{frame}{Постановка задачи}
  \begin{itemize}
    \item Что исследуется?
    \item Какова цель работы?
  \end{itemize}
\end{frame}

\begin{frame}{Результат}
  Пример формулы:
  \[
    \widehat{\mu} = \frac{1}{n}\sum_{i=1}^{n} X_i.
  \]
\end{frame}

\end{document}
```

Соберите файл в редакторе с помощью pdfLaTeX или выполните:

```sh
pdflatex slides.tex
pdflatex slides.tex
```

Повторная сборка обновляет навигацию и ссылки. При установленном [latexmk](https://ctan.org/pkg/latexmk) можно использовать `latexmk -pdf slides.tex`. В MiKTeX для `latexmk` может потребоваться отдельно установленный Perl.

Готовый `slides.pdf` можно открыть в программе просмотра PDF с полноэкранным режимом. До защиты проверьте отображение формул, шрифтов и изображений на том компьютере, с которого будет идти показ.

## Оформление слайдов

- Выберите соотношение сторон под оборудование аудитории: `aspectratio=169` для 16:9 или `aspectratio=43` для 4:3.
- На каждом слайде выделяйте одну основную мысль; избегайте длинных абзацев и мелких подписей.
- Для графиков используйте PDF, для фотографий — JPEG, для скриншотов — PNG. Изображения вставляются командой `\includegraphics`; Beamer уже подключает необходимые средства.
- Анимацию и постепенное появление пунктов используйте там, где они помогают объяснению.

Руководство и примеры находятся на [странице Beamer в CTAN](https://ctan.org/pkg/beamer). Локальную документацию можно открыть командой `texdoc beamer`.

## Тема StatMod

Для защит на кафедре была подготовлена собственная тема:

- [Архив темы StatMod](../assets/latex/beamerstatmod.zip), тема 2007 года с исправлением совместимости с Beamer в 2026 году.
- [Пример использования](../assets/latex/beamerstatmodexample.zip), исходник и PDF.

Чтобы использовать тему только в своём проекте, скопируйте `.sty`-файлы из каталогов `theme`, `color`, `inner`, `outer` архива в каталог рядом с `slides.tex`. Туда же скопируйте каталог `outer/statmod` под именем `statmod`: он содержит изображения, к которым обращается тема.

Подключите тему вместо `Madrid`:

```latex
\usetheme[numbers,totalnumbers,compress]{Statmod}
```

Регистр букв в имени `Statmod` важен. Основные опции темы:

| Опция | Назначение |
| --- | --- |
| `compress` | Компактная шапка |
| `minimal` | Ещё более компактная шапка |
| `nonav` | Отключение навигационной полосы |
| `sand` | Песочный фон |
| `numbers` | Номер текущего слайда |
| `totalnumbers` | Общее число слайдов; используется вместе с `numbers` |

В теме исправлена устаревшая проверка версии Beamer. Оформление темы и исходный пример сохранены. В старом примере используется **CP1251**, поэтому его следует открывать в этой кодировке. При переводе примера в UTF-8 нужно также заменить `\usepackage[cp1251]{inputenc}` на `\usepackage[utf8]{inputenc}`. Перед подготовкой презентации соберите пример в своей установке TeX.

## Архивные примеры

Эти примеры показывают разные варианты оформления; при использовании проверяйте кодировку исходников и сообщения сборки:

- Простой стиль: [PDF](../assets/latex/beamer_slides_simple1_pdf.zip), [исходники](../assets/latex/beamer_slides_simple1_tex.zip).
- Тема Warsaw: [PDF](../assets/latex/beamer_slides_simple2_pdf.zip), [исходники](../assets/latex/beamer_slides_simple2_tex.zip).
- Тема Frankfurt, TikZ и оформление кода: [исходники и PDF](../assets/latex/syrcose.zip).
- [Пример с разделами и закладками](../assets/latex/beamer_ex_sections.zip).
- [Пример презентации с защиты 2007 года](../assets/latex/big_example.zip).
