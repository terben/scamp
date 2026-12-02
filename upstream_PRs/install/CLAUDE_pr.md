# Übergabe: Pull Request „Installation unter Linux und macOS“ für astromatic/scamp

> **Seit 02.12.2026 liegt diese Datei (mit `PR.md`) dauerhaft in `upstream_PRs/install/` auf `master`** und
> wird nur noch hier fortgeschrieben. Im Branch `install_pr` gibt es sie nach dem Entfernen der
> Notiz-Commits nicht mehr; deren Historie bewahrt der lokale Tag `install_pr-notes` (`0542edc`).
> Die Hinweise unten zum „Entfernen vor dem Öffnen der PR“ beziehen sich auf die Kopie im Branch.

Diese Datei ist die Arbeitsgrundlage, um in einem neuen Chat nahtlos weiterzumachen.
**Sie und `PR.md` liegen nur vorübergehend im Branch `install_pr` und müssen vor dem Öffnen der PR wieder
entfernt werden** (siehe „Vor dem Öffnen der PR“).

## Rahmen und Gewohnheiten des Nutzers

- Kommunikation **auf Deutsch**. Commit-Messages, Doku-Texte und PR-Text für Upstream **auf Englisch**.
- Der Nutzer will alles selbst sichten, bevor es weitergeht: Schritt für Schritt arbeiten und **vor allen nach
  außen sichtbaren Aktionen (Push, Force-Push, PR öffnen) ausdrücklich fragen**.
- Sonstige SCAMP-Arbeiten werden in `report.md` auf `master` dokumentiert (Deutsch). Abschnitte 1–6 dort
  behandeln die Installation (Hintergrund, getestete Konfigurationen, Besonderheiten unter Linux/macOS).
- Ziel: eine PR an https://github.com/astromatic/scamp (Branch `master`), die **strikt nur** die
  Installation/das Build-System betrifft. Nicht hinein gehören: Quellcode-Fehlerkorrekturen,
  Warnungs-Aufräumarbeiten, Test-Korrekturen, Eigenbewegungs-Arbeiten, `report.md`, `linux.md`,
  `test_synthetic01`/`test_propmotion01`. Diese kommen ggf. später als eigene PRs.
  **Ausnahme:** der BMI2-Build-Fix in `src/chealpix.c` (Installationsblocker, siehe unten).

## Getroffene Entscheidungen

- **Eine PR** mit sauberen Einzelcommits (Upstream hat zuletzt squash-gemergt, z. B. `#43`).
- Die `Co-Authored-By: Claude …`-Zeilen in den Commit-Messages **bleiben**.
- Autor aller Commits: „Thomas Erben“ (die drei macOS-Commits hatten „terben“, per `--reset-author`
  umgestellt, Autorendatum erhalten).
- Branch-Name **`install_pr`** (mit Unterstrich).
- `b4409f7` (`int64_t` in `chealpixstore.c`) gehört **nicht** in die PR (nur Warnungen). Von `4e1dcb5`
  (macOS-Unit-Tests) ist nur der `libfits.a`-Link in `tests/Makefile.am` übernommen, weil `make check` auf dem
  Mac ohne ihn nicht linkt. `SCNd64`, `fabs()` und die Toleranz im Moving-Test kommen später in die PR mit den
  Code-/Testkorrekturen.
- **BMI2-Fix gehört in die PR** (Entscheidung 01.12.2026, weil er unter RHEL 10 und mit `-march=native` die
  Installation blockiert): eigener Commit direkt nach `7308a15`, minimale Variante (nur `spread_bits64()` aus
  dem `#ifndef __BMI2__`-Block herausgezogen, keine neue `_pdep`-Variante). Optimierung ggf. in der Code-PR.
- Der Commit, der `doc/src/conf.py` nicht mehr per `configure` erzeugt (`deb65ee`), bleibt drin. Das wird in
  der PR-Beschreibung begründet, mit dem Angebot, ihn notfalls wegzulassen.

## Repository und Orte

- Hauptverzeichnis: `/vol/lensgpu/ssd/terben/projects/scamp` (Branch `master`, enthält Build-Artefakte und
  ungetrackte Testdaten `tests/test_mosaic0*.d/`, `tests/test_crossid_dense` – nicht anfassen).
- **Worktree für die PR:** `/vol/lensgpu/ssd/terben/projects/scamp-install_pr` (Branch `install_pr`).
  Hier arbeiten.
- Remotes: `origin` = `git@github.com:terben/scamp.git` (Fork des Nutzers),
  `upstream` = `https://github.com/astromatic/scamp.git`.
- Upstream-`master` = `8347530` („Fix issue with Harvard mirror“, 30.11.2026). Er setzt in `doc/src/conf.py`
  Version 2.15.0 von Hand; das gab beim Cherry-Pick einen Konflikt, gelöst zugunsten unseres Commits.
- Branch `install_pr_backup` (`9607efe`, alter Stand mit `b4409f7`/vollem `4e1dcb5`) wurde am 02.12.2026
  auf dem PR-Rechner gelöscht (Zustimmung des Nutzers vom 01.12.2026).
- `gh` ist **nicht angemeldet**. Den Status von GitHub Actions kann man ohne Login über die öffentliche API
  abfragen: `curl -s "https://api.github.com/repos/terben/scamp/actions/runs?branch=install_pr"`.
  Die Logs selbst brauchen eine Anmeldung.

## Stand des Branches `install_pr` (upstream/master + 17 Commits)

```
f7b654a Fix OpenBLAS detection in acx_openblas.m4
98d7a4d Support INTEL's MKL with GCC on x86_64 Linux
34b2a1a Fix handling of --enable/--disable options in configure.ac
9258f0d Make OpenBLAS thread control work independently of the library name
d47767c Fix --enable-profiling handling in configure.ac
f0b6d4f Fix Intel compiler link flags in the MKL macro
b5a2616 Call AX_PTHREAD instead of the obsolete ACX_PTHREAD alias
3978089 Make ATLAS detection robust and warning-free
db8d334 Remove redundant sinclude lines from configure.ac
deb65ee Stop generating doc/src/conf.py with configure
1c027cd Make MKL detection with the INTEL compiler work without MKLROOT
91e7a00 Avoid "date -R" in configure.ac, use env in test shebangs
1170215 Make plain ./configure work: auto-select ATLAS, else OpenBLAS
c0cc3f9 Find Homebrew libraries on macOS without extra configure options
7308a15 Link libfits.a into test_chealpixstore
25696cb Fix the build of chealpix.c with BMI2 instructions enabled
7f3be6e Update the installation instructions for Linux and macOS
```

Dazu kommen **Notiz-Commits** („WIP: …“, ab `57879dc`) mit `CLAUDE_pr.md` und `PR.md`. Sie liegen alle
oberhalb von `7f3be6e` und müssen vor der PR weg.

- Herkunft (Hashes auf `master`): `e3b4310 7be1e5a ad61936 73c9695 502826c 090f135 e35f00e c0dab4d e4105b4
  07e1023 ec33ce5`, `fc96f33` (ohne `report.md` und `tests/test_synthetic01.py`, Message ohne „add report“),
  `bdb8c10` (ohne `report.md`), `c3ca0bf`, Teil von `4e1dcb5`. Neu: der BMI2-Fix `25696cb` und der Doku-Commit `7f3be6e`
  (vorher `2ed7cf6`, dann `227a68d`).
- Die Build-Dateien (`configure.ac`, `m4/`, `Makefile.am`, `INSTALL`, `doc/`) sind bis auf den Doku-Commit
  identisch mit `master`. An `src/` nur der BMI2-Fix in `src/chealpix.c`, an `tests/` nur `tests/Makefile.am`
  (`libfits.a`) und die Shebang-Zeile von `tests/test_integration01.py`.
- Doku-Commit `7f3be6e` (`INSTALL` + `doc/src/Installing.rst`):
  - cURL als Abhängigkeit (fehlte bisher), dazu Autotools, pkg-config und Python (numpy/astropy) für
    `make check`;
  - Paketlisten für Fedora und Debian/Ubuntu; Hinweis auf die `cblas.h`-Alternative unter Debian/Ubuntu;
  - seit 01.12.2026 (per fixup eingefaltet, Commit-Message angepasst): RHEL 9/10-Klone mit EPEL + CRB
    (EL10: `openblas-devel lapack-devel`, ohne PLplot), openSUSE Tumbleweed, Arch Linux; ATLAS-Hinweis
    für Debian/Ubuntu nur noch bis Debian 12 / Ubuntu 24.04; Satz zu fehlendem PLplot bei openSUSE/Arch.
    Paketlisten = die in den Container-Tests verwendeten; EPEL/CRB-Befehle wörtlich in Alma 9/10 geprüft.
    RHEL 10 bleibt in der Doku (Entscheidung des Nutzers); seit dem BMI2-Fix baut es auch.
  - macOS mit Homebrew;
  - MKL mit gcc: `--enable-mkl` nimmt icx/icc, falls vorhanden, sonst `cc`; `CC=gcc` erzwingt gcc;
  - `make check` und `--disable-plplot`;
  - `.dmg`-Fußnote entfernt; `apt-get`/`dnf`-Befehle korrigiert.
  - Sphinx 8.1.3 (venv) meldet keine Warnungen aus `Installing.rst`. Nach der Erweiterung: Sphinx 8.2.3 (aibn234), ebenfalls keine.
  - Die Fedora-Paketliste der Doku ist in Containern mit Fedora 44/45 bestätigt (01.12.2026), die
    Debian/Ubuntu-Liste mit Debian 12/13 und Ubuntu 24.04/26.04.

## Tests

| Wo | Konfiguration | Ergebnis |
|---|---|---|
| Ubuntu 22.04, gcc, frischer Klon von `2ed7cf6` | `./configure` (wählt OpenBLAS + LAPACKe + FFTW) | `make check` 5/5 |
| Ubuntu 22.04, gcc, frischer Klon von `2ed7cf6` | `--enable-mkl` (CC=cc=gcc, `mkl_gf_ilp64`, `mkl_gnu_thread`) | 5/5 |
| GitHub Actions des Forks, Lauf 46630191697 | Fedora latest, `atlas-devel`, `./configure`, `make check` | success |
| macOS 26.6.2, Apple Silicon, Apple clang 21, frischer Klon von `57879dc` (Code = `2ed7cf6`), 01.12.2026 | `./configure` ohne Optionen (wählt OpenBLAS + LAPACKe + FFTW, PLplot, cURL) | `make check` 5/5 |
| 10 Linux-Distributionen in podman-Containern, frischer Klon von `c22ed3e` (Code = `2ed7cf6`; `227a68d` unterscheidet sich nur in der Doku), 01.12.2026 | je 7–10 configure-Varianten, siehe „Container-Tests“ | alles 5/5, außer AlmaLinux 10 (BMI2-Fehler, siehe unten) |
| Container, frischer Klon von `ff99278` (Code = `f42c49a`, mit BMI2-Fix), 01.12.2026 | AlmaLinux 10 alle Varianten ohne `CFLAGS`; `-march=native` auf Debian 13, Fedora 45, Arch; `-march=x86-64-v3` auf Debian 13; `./configure` auf Debian 12, Ubuntu 24.04, Fedora 45, Alma 9, openSUSE, Arch | alles 5/5 |

- 5 statt 6 Tests, weil `test_synthetic01` bewusst fehlt.
- Es gibt nur gcc-Warnungen aus unverändertem Upstream-Code (`-Wformat-overflow`, `fgets`); `configure` selbst
  meldet keine Warnungen.
- Auf dem Mac sind clang-Warnungen zu erwarten (Format `%li` bei `int64_t`), weil die Code-Korrekturen fehlen.
- **Mac-Test im Detail (01.12.2026, Claude im Chat auf dem Mac des Nutzers):**
  - Frischer Klon des lokalen Branches `install_pr` in ein temporäres Verzeichnis (identisch mit
    `origin/install_pr`), dann `./autogen.sh && ./configure && make -j8 && make check`, alles mit Exit-Code 0.
  - `configure`: ATLAS „not usable, trying OpenBLAS instead“, dann OpenBLAS 0.3.34 aus Homebrew (Header aus
    dem Keg, `LAPACKE_dpotrf` in `-lopenblas`, `openblas_set_num_threads` gefunden), FFTW 3.3.11 mit
    `fftw3f_threads`, cURL und PLplot 5.15 über pkg-config. Keine Warnungen aus `configure.ac`/`m4`; einzige
    Meldung ist `ld: warning: -single_module is obsolete` aus dem libtool-Test.
  - Anacondas `curl-config` liegt im `PATH` vor dem System. Trotzdem linkt `src/scamp` gegen
    `/usr/lib/libcurl.4.dylib` (`otool -L`), der pkg-config-Fix greift also. `scamp -v` startet:
    „SCAMP version 2.15.1dev (2026-12-01)“.
  - `make check`: 5/5 PASS (`test_chealpix`, `test_chealpixstore`, `test_crossid_single_catalog`,
    `test_crossid_single_catalog_moving`, `test_integration01.py`; Python aus Anaconda).
  - 14 clang-Warnungen, alle aus unverändertem Upstream-Code (u. a. `-Wenum-compare` ×4, `-Wabsolute-value`
    ×2 (`fabs`), `-Wpointer-bool-conversion` ×2, `-Wformat`/`-Wincompatible-pointer-types` bei `int64_t`).
    Sie werden mit der späteren Code-PR behoben.
  - `PR.md`: macOS-Zeile auf „macOS 26.6.2, Apple clang 21“ aktualisiert (stand vorher 26.6 / clang 17
    aus der Entwicklung auf `mac-compile`).
- Fedora-CI: Welche BLAS-Bibliothek gewählt wurde, steht nur im Log (vermutlich ATLAS). Die Container-Tests
  zeigen: Fedora 44/45 mit der Paketliste aus `INSTALL` wählt ATLAS.

### Container-Tests (01.12.2026, Rechner aibn234, podman 3.4.4 rootless)

- **Gerüst und Logs:** `/vol/aibn234/data1/thomas/containers/scamp-distrotest/` (`matrix.sh` baut die Images
  und fährt alle Varianten; `run.sh <image> <label> [configure-Optionen]` für einen Einzellauf;
  `cf/*.Containerfile`; `logs/summary.txt`, ein Log pro Lauf). Im Container: frischer Klon des lokalen
  Branches `install_pr` (Repo nur lesend eingebunden), `sh autogen.sh && ./configure … && make -j && make check`.
- podman-Speicher: `~/.config/containers/storage.conf` → `/vol/aibn234/data1/thomas/containers/storage`
  (overlay mit fuse-overlayfs). Die Images (`localhost/scamptest:*` und Basis-Images, ca. 16 GB) wurden am
  01.12.2026 nach Abschluss der Tests gelöscht (`podman rmi -a`). `matrix.sh` baut sie bei Bedarf neu
  (ca. 1 Stunde).
- **Pakete:** Debian/Ubuntu und Fedora genau die Listen aus `INSTALL`. Zusätzlich jeweils `gcc`, `make`, `git`,
  `python3-numpy`, `python3-astropy`. Die **Fedora-Liste aus `INSTALL` ist damit bestätigt.**
  Varianten-Images: Debian/Ubuntu `+ libatlas-base-dev`, Fedora/Alma `+ openblas-devel`.
- **Varianten je Image:** `./configure`, `--disable-plplot`, `--disable-threads`, `--enable-auto-flags`,
  `--enable-profiling`, `--enable-openblas` bzw. `--enable-atlas` (das jeweils vorhandene) sowie das jeweils
  fehlende als erwarteter Fehler. Im Varianten-Image: `./configure`, `--enable-atlas`, `--enable-openblas`.

| Distribution | gcc | Pakete | Ergebnis |
|---|---|---|---|
| Debian 12 | 12.2 | INSTALL (OpenBLAS) / + ATLAS | alle Varianten 5/5; `./configure` wählt OpenBLAS bzw. ATLAS |
| Debian 13 | 14.2 | INSTALL (OpenBLAS) | alle Varianten 5/5; `libatlas-base-dev` gibt es nicht mehr |
| Ubuntu 24.04 | 13.3 | INSTALL (OpenBLAS) / + ATLAS | 5/5; mit ATLAS-Image schlägt `--enable-openblas` fehl (s. u.) |
| Ubuntu 26.04 | 15.2 | INSTALL (OpenBLAS) | alle Varianten 5/5; `libatlas-base-dev` gibt es nicht mehr |
| Fedora 44, 45 | 16.2 | INSTALL (ATLAS) / + `openblas-devel` | alle Varianten 5/5; `./configure` wählt ATLAS (auch wenn OpenBLAS da ist) |
| AlmaLinux 9 | 11.5 | EPEL + CRB, dann INSTALL-Liste / + `openblas-devel` | alle Varianten 5/5 |
| AlmaLinux 10 | 14.4 | EPEL + CRB; `openblas-devel lapack-devel fftw-devel libcurl-devel` | vor dem BMI2-Fix: `make` scheitert; mit Fix (`ac26f7b`): alle Varianten 5/5 |
| openSUSE Tumbleweed | 16.2 | `libopenblas_pthreads-devel lapacke-devel fftw3-devel fftw3-threads-devel libcurl-devel` | alle Varianten 5/5 |
| Arch Linux | 16.2 | `openblas lapacke fftw curl` | alle Varianten 5/5 |

- configure verhält sich überall wie erwartet: Ohne Optionen nimmt es ATLAS, wenn vorhanden, sonst OpenBLAS.
  Wird eine fehlende Bibliothek erzwungen, bricht es mit einer klaren Meldung ab. Ohne PLplot gibt es eine
  Warnung, und das Plotten wird abgeschaltet.
- **Nicht verfügbar:** ATLAS fehlt in Debian 13, Ubuntu 26.04, AlmaLinux 10, openSUSE und Arch. PLplot fehlt
  in AlmaLinux 10, in openSUSE Tumbleweed (OSS-Repository) und in Arch (nur AUR). Unter AlmaLinux 9 gibt es
  `atlas-devel`/`plplot-devel` nur mit EPEL + CRB.
- **Ubuntu 24.04 + `libatlas-base-dev`:** apt **entfernt** dabei `liblapacke-dev`, weil ATLAS mit
  `libcblas-dev` kollidiert. Danach meldet `--enable-openblas` „OpenBLAS header files not found“ (es fehlt
  `lapacke.h`). Das liegt an der Paketierung, nicht an configure. Unter Debian 12 bleibt `liblapacke-dev`
  installiert.
- **AlmaLinux 10 / BMI2 (Fehler im Upstream-Quellcode, nicht im Build-System):** RHEL 10 übersetzt
  standardmäßig für `x86-64-v3`, also ist `__BMI2__` definiert. In `src/chealpix.c` ist `spread_bits64()`
  nur im Zweig `#ifndef __BMI2__` (Z. 535) definiert, wird aber in Z. 933 ff. unbedingt benutzt →
  `implicit declaration of function 'spread_bits64'` (gcc 14: Fehler). Unter Debian 13 mit
  `CFLAGS="-O2 -march=x86-64-v3"` reproduziert; betrifft also auch `-march=native` auf jeder neueren x86-CPU.
  Stammt aus `551efed` / `874a53a`. Auf `master` und Upstream (`8347530`) nicht behoben.
  **Behoben in `25696cb`** (Entscheidung, ihn in diese PR aufzunehmen, s. „Getroffene Entscheidungen“).
  - Prüfung des BMI2-Zweigs (der vorher nie übersetzt wurde) auf aibn234 (i5-9500, hat BMI2): Programm
    im Scratchpad (`bmi2cmp/cmp.c`, nicht im Repo) baut `chealpix.c` mit und ohne BMI2 und vergleicht
    Prüfsummen von `neighbours_nest64`, `nest2ring64`/`ring2nest64`, `pix2ang_nest64`/`ang2pix_nest64` und den
    32-Bit-Varianten: alle Pixel bis nside=1024, Stichproben (2·10⁶) bis nside=2²⁹. **`-mbmi2`: bitgleich.**
    Mit `-march=x86-64-v3` unterscheiden sich nur die 32-Bit-Winkel in der letzten Stelle; Ursache ist
    FMA-Kontraktion (mit `-ffp-contract=off` bitgleich), nicht BMI2.
- `--enable-auto-flags` setzt `-Wall` → ca. 370–400 Warnungen aus unverändertem Quellcode
  (`-Wmissing-braces`, `-Wunused-variable`, …). Ohne diese Option: 0 Warnungen, unter Ubuntu 17–20
  (Ubuntu-gcc aktiviert `_FORTIFY_SOURCE`/`-Wformat-security` → `fgets`-Rückgabewert, Format-Overflow).
- Debian/Ubuntu-ATLAS ist nur seriell paketiert → configure warnt „Parallel ATLAS not found, reverting to
  serial!“. Fedora/Alma linken `libtatlas` (parallel).
- Die weiteren Zeilen der Testtabelle in `PR.md` (ATLAS unter Ubuntu, statische MKL, icx, Profiling, macOS)
  stammen aus der Entwicklung auf `master` bzw. `mac-compile` (report.md Abschnitte 2, 5, 6). Die
  Build-Dateien sind identisch.

## Abschlussprüfung und Reword (02.12.2026, PR-Rechner)

- Durchsicht von Diff, Commit-Messages, Autoren und Doku gegen `upstream/master` (`8347530`, unverändert).
  Ergebnis: inhaltlich PR-reif.
- Frischer Klon des alten Doku-Commits `f42c49a` (ohne Notizen), Ubuntu 22.04.5, gcc 11.4: `./configure` wählt
  OpenBLAS, `make check` 5/5.
- Per Rebase korrigiert (Hashes ab `1c027cd` neu; `deb65ee` und davor unverändert, die Verweise in `PR.md`
  stimmen also weiter):
  - `2080c41` → `1c027cd`: doppelte Kommentarzeile `dnl MacOSX` in `m4/acx_mkl.m4` entfernt (einzige
    Code-Änderung gegenüber `f42c49a`, nur ein Kommentar);
  - `c7e869c` → `1170215`: Message „Update INSTALL, Installing.rst and report.md.“ → ohne `report.md`;
  - übrige Abbildung: `05e90d5`→`91e7a00`, `5d6f081`→`c0cc3f9`, `ab1bc67`→`7308a15`, `ac26f7b`→`25696cb`,
    `f42c49a`→`7f3be6e`.
- `PR.md`: Titel „Refine the build system for Linux and macOS“, Zeilenumbruch, Shebang-Änderung im
  Summary erwähnt. Beim Sichern die Titelzeile weglassen (siehe Schritt 3).
- Lokaler Sicherungs-Tag `pre-reword-install_pr` = alter Stand `760050a`; nach dem Öffnen der PR löschen
  (`git tag -d pre-reword-install_pr`).
- Notizen nach `upstream_PRs/install/` auf `master` kopiert (noch nicht committet), Tag `install_pr-notes`
  (`0542edc`) gesetzt, PR-Text ohne Titelzeile nach `/vol/lensgpu/ssd/terben/projects/PR_install.md`.
- `install_pr` auf `7f3be6e` zurückgesetzt (17 Commits, keine Notizdateien) und per
  `git push --force-with-lease=install_pr:760050a origin install_pr` gepusht (02.12.2026, mit Freigabe).
- **Fork-CI auf `7f3be6e`: „Fedora build“ #46850885107 → success** (erster CI-Lauf mit BMI2-Fix).
  Damit ist Schritt 3 erledigt.
- **PR geöffnet am 02.12.2026: https://github.com/astromatic/scamp/pull/44** (per `gh`, Konto `terben`;
  17 Commits, 14 Dateien, Head `7f3be6e`). Upstream-Checks waren direkt danach noch nicht gemeldet
  (Workflows aus Forks brauchen ggf. die Freigabe eines Maintainers).

## PR-Beschreibung

`PR.md` (Englisch) ist der Entwurf für die Beschreibung, die beim Öffnen der PR mitgeschickt wird. Vor dem
Absenden prüfen:
- ~~die macOS-Zeile in der Testtabelle nach dem Mac-Test des Nutzers bestätigen~~ (erledigt 01.12.2026);
- ~~ob die Zeile „Generated with Claude Code“ am Ende bleiben soll~~ – **bleibt** (Entscheidung 01.12.2026);
- ~~ob spätere PRs (Code-Korrekturen, `test_synthetic01`) angekündigt werden sollen~~ – **nein**, werden in
  der PR nicht angekündigt (Entscheidung 01.12.2026).

## Nächste Schritte

1. ~~**Mac-Test** auf `install_pr`~~ – **erledigt 01.12.2026**, 5/5 (siehe „Tests“). Ursprünglicher Plan:
   `git fetch origin && git switch install_pr` (bzw. frischer Klon), dann
   `./autogen.sh && ./configure && make -j && make check`. Danach ggf. `PR.md` anpassen.
2. ~~**PR-Rechner auf den neuen Stand bringen**~~ – **erledigt** (Nutzer, vor dem 02.12.2026). Der Branch wurde am 01.12.2026 auf
   aibn234 neu geschrieben (Doku-Commit `2ed7cf6` → `227a68d` → `f42c49a`, neu: BMI2-Fix `ac26f7b`) und per `--force-with-lease` nach
   `origin/install_pr` gepusht. Im Worktree `/vol/lensgpu/ssd/terben/projects/scamp-install_pr` liegt noch
   der alte Stand. Ein `git pull` geht dort **nicht** (die Historie ist auseinandergelaufen). Stattdessen:
   ```
   cd /vol/lensgpu/ssd/terben/projects/scamp-install_pr
   git status                          # muss sauber sein, sonst gehen lokale Änderungen verloren
   git fetch origin
   git log --oneline -3 origin/install_pr   # oberster Commit: WIP-Notiz-Commit mit „git fetch“-Hinweis
   git reset --hard origin/install_pr
   git log --oneline -10               # BMI2-Fix ac26f7b, darüber Doku-Commit f42c49a
   ```
3. ~~**Vor dem Öffnen der PR**~~ – **erledigt 02.12.2026** (siehe „Abschlussprüfung und Reword“):
   - `PR.md` außerhalb des Repositorys sichern, ohne die Titelzeile (der Titel wird separat übergeben):
     `cp PR.md ../PR.md.orig; tail -n +3 PR.md > ../PR_install.md`.
   - Alle Notiz-Commits aus dem Branch entfernen: `git reset --hard 7f3be6e` (vorher mit
     `git log --oneline 7f3be6e..HEAD` prüfen, dass darüber nur „WIP: …“-Commits liegen; die Zahl der
     Notiz-Commits spielt dabei keine Rolle). Nach einem Rebase auf neuen Upstream-Stand hat der
     Doku-Commit einen anderen Hash, dann diesen nehmen. Liegen sie weiter unten: je Commit
     `git rebase --onto <notiz>^ <notiz>`.
   - Prüfen: `git diff --stat upstream/master install_pr` darf weder `CLAUDE_pr.md` noch `PR.md` enthalten.
   - Wurden die Notiz-Commits gepusht (ist der Fall), muss der Fork-Branch per `git push --force-with-lease origin install_pr`
     überschrieben werden (**Rückfrage**).
   - Ggf. vorher auf neuen Upstream-Stand rebasen (`git fetch upstream; git rebase upstream/master`).
4. ~~**PR öffnen**~~ – **erledigt 02.12.2026: #44**. Ursprünglicher Plan: über die Weboberfläche
   (https://github.com/terben/scamp/pull/new/install_pr, Basis `astromatic/scamp:master`) oder nach
   `gh auth login`:
   `gh pr create -R astromatic/scamp --base master --head terben:install_pr --title "Refine the build system for Linux and macOS" --body-file ../PR_install.md`.
5. ~~Kurzen Abschnitt zur PR in `report.md` auf `master` ergänzen und committen.~~ – **erledigt 02.12.2026**
   (`report.md` Abschnitt 12). Außerdem nach `master` übernommen: `1f69fdd` (Cherry-Pick BMI2-Fix
   `25696cb`), `9c0db9e` (doppelter Kommentar, wie in `1c027cd`), `3b9de89` (Cherry-Pick Doku `7f3be6e`).
   Build-Dateien und Doku auf `master` = PR-Stand, außer dem auf `master` entfernten `spread_bits()`.
   Frischer Klon von `master`: `make check` 7/7. Upstream-`8347530` ist noch nicht in `master` gemergt
   (erst nach der Upstream-Entscheidung über #44).
6. Später als eigene PRs: Quellcode-/Testkorrekturen (u. a. ggf. `_pdep`-Variante von `spread_bits64()`,
   `b4409f7`, Rest von `4e1dcb5`, `-Wall`-Arbeiten,
   PS1-/Magnitudenfehler-Korrekturen aus report.md Abschnitt 1), `test_synthetic01`.

## Nacharbeit an der PR (falls Upstream Änderungen wünscht)

Der Worktree `scamp-install_pr` darf nach dem Öffnen der PR gelöscht werden
(`git worktree remove ../scamp-install_pr` aus dem `master`-Checkout; nach `rm -rf` stattdessen
`git worktree prune`). **Der Branch `install_pr` muss bleiben**, lokal und vor allem auf `origin`:
`git push origin --delete install_pr` würde PR #44 schließen.

1. Worktree wieder anlegen:
   ```
   cd /vol/lensgpu/ssd/terben/projects/scamp
   git fetch origin upstream
   git worktree add ../scamp-install_pr install_pr
   # falls der lokale Branch fehlt:
   # git worktree add ../scamp-install_pr -b install_pr origin/install_pr
   cd ../scamp-install_pr
   git status                                  # sauber, Stand = origin/install_pr
   ```
2. Ändern und committen (Message auf Englisch, mit `Co-Authored-By`-Zeile). Bevorzugt neue Commits
   oben drauf; Upstream hat zuletzt squash-gemergt, die Einzelcommits sind also nicht entscheidend.
   Soll stattdessen ein bestehender Commit korrigiert werden: `git commit --fixup=<commit>` und
   `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash upstream/master`.
3. Testen: `sh autogen.sh && ./configure && make -j && make check` (5/5 erwartet, ohne
   `test_synthetic01`/`test_propmotion01`).
4. Pushen (**nur nach Freigabe**); die PR aktualisiert sich automatisch:
   ```
   git push origin install_pr                       # nur neue Commits
   git push --force-with-lease origin install_pr    # nach Rebase/Fixup
   ```
5. Falls Upstream inzwischen weiter ist und einen Rebase verlangt (Konflikte):
   ```
   git fetch upstream
   git rebase upstream/master
   # Konflikte lösen, testen, dann force-with-lease pushen (s. o.)
   ```
6. Antwort auf Review-Kommentare über die Weboberfläche oder `gh pr comment 44 -R astromatic/scamp`;
   Stand prüfen mit `gh pr view 44 -R astromatic/scamp --comments` und `gh pr checks 44 -R astromatic/scamp`.
7. Die Änderung nach `master` übernehmen:
   ```
   cd /vol/lensgpu/ssd/terben/projects/scamp
   git cherry-pick -x <neuer-commit>
   git diff master origin/install_pr -- configure.ac m4 Makefile.am INSTALL doc src/chealpix.c
   # erwartet: nur das auf master entfernte spread_bits() in chealpix.c
   ```
   Danach diese Datei und `report.md` (Abschnitt 12) fortschreiben, committen und pushen.
8. Nach der Upstream-Entscheidung über #44: `git fetch upstream && git merge upstream/master` auf
   `master`; danach kann der Branch `install_pr` (lokal und auf `origin`) gelöscht werden.

## Bekannte Punkte für die Upstream-Diskussion

- `doc/src/conf.py`: Upstream setzt die Version von Hand (2.15.0), `AC_INIT` sagt 2.15.1dev; unser Commit liest
  die Version aus `AC_INIT`.
- `make check` in einem VPATH-Build schlägt fehl, weil die Tests ihre Daten relativ zum Arbeitsverzeichnis
  suchen. Das bestand schon vorher und wird nicht behoben.
- Die Upstream-CI startet bei jedem Push, außer wenn nur `doc/**` geändert ist. Mit `[skip ci]` in der
  Commit-Message wird sie übersprungen.
