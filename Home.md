<!-- Generated from docs/ by tools/make_wiki.py. Do not edit in the wiki. -->

<p align="center"><img src="images/logo.png" width="96" alt="CactusPlot logo"/></p>

<p align="center"><b>Beautiful, fast 2D scientific plotting &mdash; a modern successor to XMGrace.</b><br/>
Windows · macOS · Linux (X11 and Wayland) · GPL-2.0-or-later · <a href="https://github.com/StochasticCactus/CactusPlot/releases">Download</a></p>

CactusPlot is a 2D plotting program for scientists and engineers. It runs natively on Windows, macOS
and Linux. It follows the way xmgrace works: projects, batch scripts and command lines written for
Grace keep working. What it adds is a modern finish: figures look good without tweaking, everything
can be undone, and you get a large colour library.

![CactusPlot main window](images/screenshot-light.png)

## Start here

| If you want to… | Read |
|---|---|
| Install CactusPlot | [Installation](Installation) |
| Make your first plot in five minutes | [Tutorial](Tutorial) |
| Plot GROMACS `.xvg` output | [GROMACS files](GROMACS-xvg-files) |
| Move over from xmgrace | [Coming from Grace](Coming-from-Grace) |
| Script figures from a terminal or a cluster | [Command line](Command-line-options) and [Command language](Command-language) |

## User guide

1. [The main window](The-main-window): the plot, the button column, the menus and the separate windows
2. [Getting data in](Getting-data-in): data files, the import dialog, the clipboard and the set editor
3. [GROMACS `.xvg` files](GROMACS-xvg-files)
4. [Graphs and sets](Graphs-and-sets): set types, graph types, several graphs, insets
5. [Changing the appearance](Changing-the-appearance): the Appearance window, page by page
6. [Styles and colours](Styles-and-colours): style presets, palettes, colormaps, the colour picker
7. [Axes and ticks](Axes-and-ticks): scales, tick spacing, label formats, dates
8. [Text and math](Text-and-math): `$TeX$` and Grace escapes
9. [Annotations and regions](Annotations-and-regions)
10. [Data analysis](Data-analysis): expressions, transformations, curve fitting, statistics
11. [Exporting and printing](Exporting-and-printing)

## Reference

- [Command-line options](Command-line-options)
- [Command language](Command-language)
- [Functions in expressions](Functions)
- [Set types, symbols and lines](Set-types-symbols-and-lines)
- [File formats](File-formats)
- [Mouse and keyboard](Mouse-and-keyboard)

## More

- [Frequently asked questions and troubleshooting](FAQ)
- [Building, architecture and contributing](Development)

## Words used in this documentation

A **project** is one **page**. A page holds one or more **graphs**, and each graph holds **sets**.
A set is a table of columns (X, Y, and maybe error bars or other values); its **set type** says how
the columns are used. **World** coordinates are data values. **Viewport** coordinates place
things on the page: the shorter side of the page has length 1. These are Grace's terms. They are
explained further in [Graphs and sets](Graphs-and-sets).
