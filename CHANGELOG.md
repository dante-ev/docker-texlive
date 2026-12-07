# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project cannot adhere to [Semantic Versioning](https://semver.org/), because it builds on TeXLive, which introduces breaking changes now and then.
Thus, each new version would lead to a new major version.
Instead, we version `YYYY-R`, where `YYYY` is TeXLive version this image is based on and `R` is numbering different releases in that cycle using characters.
E.g., `2021-A`, `2021-B`, ...
We use letters instead of numbers to avoid confusion with the automatic builds such as `2021-05-15`.

## Versions

- [edge](#edge)
- [TeXLive 2026](#texlive-2026)
- [TeXLive 2025](#texlive-2025)
- [TeXLive 2024](#texlive-2024)
- [TeXLive 2023](#texlive-2023)
- [TeXLive 2021](#texlive-2021)
- [TeXLive 2020](#texlive-2020)
- [TeXLive 2019](#texlive-2019)
- [TeXLive 2018 and before](#texlive-2018-and-before)

## [edge]

Note that this version is continuously built based on [texlive/texlive](https://gitlab.com/islandoftex/images/texlive).

## TeXLive 2026

### [2026-E] &ndash; 2026-12-07

#### Changed

- Updated the TeX Live base image to `TL2026-2026-12-06-full`.
- Updated [TikZ-UML](https://plmlab.math.cnrs.fr/tikzuml/tikzuml) from 1.0 to 2.0a. Version 2 renames some commands, e.g., `\umlvirt` is now `\umlvirtual`.

### [2026-D] &ndash; 2026-12-01

#### Changed

- Updated the TeX Live base image to `TL2026-2026-11-29-full`.
- Updated `pandoc` to [3.14](https://github.com/jgm/pandoc/releases/tag/3.14)
- Updated `plantuml` to [v1.2026.10](https://github.com/plantuml/plantuml/releases/tag/v1.2026.10)
- Updated `@mermaid-js/mermaid-cli` to [12.2.0](https://github.com/mermaid-js/mermaid-cli/releases/tag/12.2.0)

### [2026-C] &ndash; 2026-10-18

#### Added

- Added [GNU Aspell](https://github.com/GNUAspell/aspell) (`aspell`) with English and German dictionaries.

#### Changed

- Updated the TeX Live base image to `TL2026-2026-10-18-full`.

### [2026-B] &ndash; 2026-10-15

#### Added

- Added [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) (`mmdc`) 12.0.0 with Node.js and Chromium, so that `ltmermaid`/`mermaid.sty` work with `--shell-escape`.
- Added [TikZ-UML](https://perso.ensta.fr/~kielbasi/tikzuml/) (`tikz-uml.sty`), which is not part of TeX Live.
- Added [TeXtidote](https://github.com/sylvainhalle/textidote) (`textidote`) 0.9.
- Added a `plantuml` command wrapping `$PLANTUML_JAR`.
- Added [panflute](https://scorreia.com/software/panflute/index.html) to ease writing Pandoc filters in Python. [#62](https://github.com/dante-ev/docker-texlive/pull/62)

#### Fixed

- The `plantuml` LaTeX package works again; its sample is compiled in CI again.
- Pre-generated luaotfload's font caches and added `/etc/latexmkrc`, so `latexmk -pdflua` no longer reruns `lualatex` in every fresh container. [#51](https://github.com/dante-ev/docker-texlive/issues/51)

#### Changed

- The release pins the upstream image to `TL2026-2026-10-11-full` for reproducible builds.
- Updated `pandoc` to [3.12.1](https://github.com/jgm/pandoc/releases/tag/3.12.1)
- Updated `plantuml` to [v1.2026.8](https://github.com/plantuml/plantuml/releases/tag/v1.2026.8)

#### Removed

- Removed `tlcockpit`, which bundles `jackson-databind` 2.9.4 with known critical CVEs. [#60](https://github.com/dante-ev/docker-texlive/issues/60)

### [2026-A] &ndash; 2026-06-28

#### Added

- Added the [Dependency Printer for TeX Live](https://gitlab.com/islandoftex/texmf/depp).

#### Changed

- Based on TeX Live 2026. The release pins the upstream image to `TL2026-2026-06-26-full` for reproducible builds.
- Updated `plantuml` to [v1.2026.6](https://github.com/plantuml/plantuml/releases/tag/v1.2026.6)

#### Fixed

- PlantUML is now stored as the runnable jar at `$PLANTUML_JAR` instead of being unpacked into `/home`, so `plantuml` works again.

## TeXLive 2025

### [2025-A] &ndash; 2025-05-10

#### Added

- Added `less`

#### Changed

- Updated `pandoc` to [3.6.4](https://pandoc.org/releases.html#pandoc-3.6.4-2025-03-16)
- Updated `plantuml` to [v1.2025.2](https://github.com/plantuml/plantuml/releases/tag/v1.2025.2)
- Removed packages already available upstream (`git`, ...)

## TeXLive 2024

### [2024-B] &ndash; 2025-02-13

### Removed

- Removed `pkgcheck` as it is used seldom - and codeberg is restrictive in providing downloads.

### [2024-A] &ndash; 2025-02-13

#### Added

- Support for arm64. [#54](https://github.com/dante-ev/docker-texlive/pull/54)

#### Changed

- Updated PlantUML
- Updated pandoc

#### Removed

- IBM Plex is removed as this is their corporate design.
- Remoed luximono

## TeXLive 2023

### [2023-A] &ndash; 2023-05-12

#### Fixed

- Fixed build (`wget` was not available any more)

#### Changed

- Switch back to `latest` of the [upstream texlive image](https://gitlab.com/islandoftex/images/texlive)

#### Removed

- [git-latexdiff](https://gitlab.com/git-latexdiff/git-latexdiff) removed
- Removed luximono installation (currently does not work)

## TeXLive 2021

### [2021-D] &ndash; 2021-09-19

#### Changed

- Uses tag `TL2021-2021-08-01-04-07` of the [upstream texlive image](https://gitlab.com/islandoftex/images/texlive)

### [2021-C] &ndash; 2021-08-03

#### Changed

- Uses tag `TL2021-2021-08-01-04-07` of the [upstream texlive image](https://gitlab.com/islandoftex/images/texlive)

### [2021-B] &ndash; 2021-06-11

#### Added

- Added support for luximono
- `pip3` [#37](https://github.com/dante-ev/docker-texlive/issues/37)

### [2021-A] &ndash; 2021-05-17

#### Fixed

- Fixed support of [`latexindent`](https://ctan.org/pkg/latexindent)
- Fixed support of `xindy`

#### Changed

- Switch upstream image to [Island of TeX's texlive image](https://gitlab.com/islandoftex/images/texlive)
- Switch to TeX Live 2021
- Update pandoc to 2.12.1
- The working directory for LaTeX compilation is now `/workdir` instead of `/home`. `/home` is kept for plantuml.jar and other local packages.

#### Removed

- Remove support of [pax](https://ctan.org/pkg/pax), because there is [newpax](https://ctan.org/pkg/newpax)
- Remove pdftk and ghostscript. Seems to be used only in rare cases.

## TeXLive 2020

### [2020-A] &ndash; 2021-09-18

#### Changed

- Uses tag `TL2020-historic` of the [upstream texlive image](https://gitlab.com/islandoftex/images/texlive)

### [2020] &ndash; 2020-06-23

#### Added

- Added support for [pkgcheck](https://ctan.org/pkg/pkgcheck)
- Added support for [fig2dev](https://linux.die.net/man/1/fig2dev)
- Added support for [pandoc](https://pandoc.org/)
- Remove more space after installing debian packages
- Added support for [git-latexdiff](https://gitlab.com/git-latexdiff/git-latexdiff)

#### Changed

- Update to TeX Live 2020
- Update to Debian testing
- Update to Python 3 variant of pygments, python-docx, and pyparsing
- Update IBM's OpenType plex from 1.2.3 to 5.0.0
- Update pandoc to 2.9.2
- Always load latest plantuml.jar when building the Docker image
- Change versioning theme to `YYYY-RR`, where `YYYY` is the TeXLive version this image is based on and `RR` is numbering different releases in that cycle.

#### Removed

- Remove all -doc packages (and thus saving nearly 1,7TB of space)

## TeXLive 2019

### [2019-A] &ndash; 2021-09-15

#### Changed

- Uses tag `TL2019-historic` of the [upstream texlive image](https://gitlab.com/islandoftex/images/texlive)

## TeXLive 2018 and before

## [v1.6.0] &ndash; 2018-06-19

> When using this version, you have to run `texindy` with the parameter `-C utf8`.
> See <https://bugs.launchpad.net/ubuntu/+source/xindy/+bug/1735439> for details.

### Added

- Support for [Google's Inconsolata font](https://fonts.google.com/specimen/Inconsolata)
- Support for [IBM Plex™](https://github.com/IBM/plex/)
- Tag version 1.6.0 as `TL2017` as TeX Live 2017 is frozen

### Changed

- Use [Ubuntu Bionics's texlive-all](https://packages.ubuntu.com/bionic/texlive-full) instead of self-installed texlive.
  We cannot use Debian/sid or a later Ubuntu, because of <https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=901761>.
- Ensure that Git and SSH are installed
- Install [LaTeXML](https://dlmf.nist.gov/LaTeXML/) as Debian package and not directly from source
- New home at [DANTE e.V.](https://www.dante.de/): <https://github.com/dante-ev/docker-texlive>

## [v1.5.0] &ndash; 2018-03-20

### Added

- Added `plantuml.jar` and environment variable `PLANTUML_JAR` to enable usage of the [plantuml package](https://www.ctan.org/plantuml).
- Added `graphviz` and `inkscape` for the plantuml package.
- Added `pandoc` to be able to convert `md` to `pdf`.

### Fixed

- `latexmk` is not installed using `apt-get` anymore, because it is already by the parent image.

## [v1.4.1] &ndash; 2018-06-03

### Changed

- Rebuilt due to freeze of TeXLive 2017.

## [v1.4.0] &ndash; 2018-02-13

### Added

- Added [pygments](https://pygments.org/) package to enable [minted](https://github.com/gpoore/minted).
- Added [bundler](https://bundler.io/) to enable testing via [RSpec](https://rspec.info/).

## [v1.3.0] &ndash; 2018-01-10

### Added

- Added [MADR ADRs](https://adr.github.io/madr/).

### Changed

- New base image [sumdoc/texlive-2017](https://hub.docker.com/r/sumdoc/texlive-2017/).
- `WORKDIR` is now `/home` instead of `/var/texlive`.

## [v1.2.0] &ndash; 2017-09-02

### Added

- Ghostscript

## [v1.1.0] &ndash; 2017-09-02

### Added

- packages `python2.7`, `python-pip`, `pyparsing`, and `python-docx` to enable execution of helper scripts
- packages `openjdk-8-jre-headless` and `libfile-which-perl` to enable execution of [pax](https://ctan.org/pkg/pax)
- package [pdftk](https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/)

## v1.0.0 &ndash; 2017-08-03

Initial release

[edge]: https://github.com/koppor/docker-texlive/compare/2026-E...HEAD
[2026-E]: https://github.com/koppor/docker-texlive/compare/2026-D...2026-E
[2026-D]: https://github.com/koppor/docker-texlive/compare/2026-C...2026-D
[2026-C]: https://github.com/koppor/docker-texlive/compare/2026-B...2026-C
[2026-B]: https://github.com/koppor/docker-texlive/compare/2026-A...2026-B
[2026-A]: https://github.com/koppor/docker-texlive/compare/2025-A...2026-A
[2025-A]: https://github.com/koppor/docker-texlive/compare/2024-B...2025-A
[2024-B]: https://github.com/koppor/docker-texlive/compare/2024-A...2024-B
[2024-A]: https://github.com/koppor/docker-texlive/compare/2023-A...2024-A
[2023-A]: https://github.com/koppor/docker-texlive/compare/2021-D...2023-A
[2021-D]: https://github.com/koppor/docker-texlive/compare/2021-C...2021-D
[2021-C]: https://github.com/koppor/docker-texlive/compare/2021-B...2021-C
[2021-B]: https://github.com/koppor/docker-texlive/compare/2021-A...2021-B
[2021-A]: https://github.com/koppor/docker-texlive/compare/2020...2021-A
[2020]: https://github.com/koppor/docker-texlive/compare/v1.6.0...2020
[2020-A]: https://github.com/koppor/docker-texlive/compare/2019-A...2020-A
[2019-A]: https://github.com/koppor/docker-texlive/compare/2021-B...2019-A
[v1.6.0]: https://github.com/koppor/docker-texlive/compare/v1.5.1...v1.6.0
[v1.5.0]: https://github.com/koppor/docker-texlive/compare/v1.4.1...v1.5.0
[v1.4.1]: https://github.com/koppor/docker-texlive/compare/v1.4.0...v1.4.1
[v1.4.0]: https://github.com/koppor/docker-texlive/compare/v1.3.0...v1.4.0
[v1.3.0]: https://github.com/koppor/docker-texlive/compare/v1.2.0...v1.3.0
[v1.2.0]: https://github.com/koppor/docker-texlive/compare/v1.1.0...v1.2.0
[v1.1.0]: https://github.com/koppor/docker-texlive/compare/v1.0.0...v1.1.0

<!-- markdownlint-disable-file MD001 MD024 -->
