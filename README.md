<p align="center">
  <img src="docs/assets/logo-card.svg" alt="PicasaPy" width="181">
</p>

<p align="center"><em>Photo management and editing inspired by Google Picasa.</em></p>

<p align="center"><strong>Miért csinálom ezt? Olvasd el a Substack-en: <a href="https://substack.com/@sanchomuzax/p-211538466">https://substack.com/@sanchomuzax/p-211538466</a></strong></p>

<p align="center">
  <a href="https://github.com/sanchomuzax/PicasaPy/actions/workflows/ci.yml"><img src="https://github.com/sanchomuzax/PicasaPy/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License: GPL-3.0"></a>
  <a href="https://github.com/sanchomuzax/PicasaPy/releases"><img src="https://img.shields.io/github/v/release/sanchomuzax/PicasaPy?color=orange&label=version" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/python-3.12%2B-blue.svg" alt="Python 3.12+">
</p>

<p align="center">
  <img src="docs/assets/screenshot-fo-ablak.png" alt="PicasaPy – photo grid / képrács" width="700">
</p>

<p align="center">
  <img src="docs/assets/promo.webp" alt="PicasaPy – 10-second teaser / 10 másodperces bemutató" width="300">
</p>

<p align="center"><a href="#english">English</a> · <a href="#magyar">Magyar</a></p>

# English

## What is PicasaPy?

PicasaPy is an open-source photo manager and editor built with Python, PySide6, and Qt Quick. It is designed as a modern successor to Google Picasa and reads and writes the same `.picasa.ini` format, so both applications can work with the same photo folders. PicasaPy updates the modification time of edited photos so a running Picasa can refresh them, but Picasa may overwrite external edits the next time it writes its own changes. The shared format therefore does not provide conflict-safe live synchronization.

PicasaPy is an independent project. It is not affiliated with, endorsed by, or sponsored by Google; Picasa is a trademark of Google LLC.

## Project status

PicasaPy is an early-stage project. Please read this section before pointing it at a large photo collection.

- **How it is built.** Most of the code is written by AI coding agents: about 78% of the commits in the Git history come from agent accounts (see [`AGENTS.md`](AGENTS.md)). A large automated test suite exists, but passing tests have not been shown to mean that the application is usable on a real, large library.
- **Scale has not been validated.** The only published scale measurement is a 5,000-thumbnail grid demo ([ADR-001](docs/decisions/gui-toolkit.md)). There is no benchmark or performance budget for libraries with tens of thousands of folders or photos. In one test (Windows 11, 4 cores, release 1.0.185, about 88,000 files in 24,000 folders) the first scan made the window report "not responding" for long stretches, froze it for tens of seconds at a time, and used up to 2.8 GB of RAM. The causes found so far are listed in [`docs/responsiveness-plan.md`](docs/responsiveness-plan.md); they are defects in how the work is organised, and some are fixed, but not all.
- **Other problems seen in that test.** Closing the window during a scan took longer than a minute. Once, the index database was left corrupted and the application crashed at launch instead of rebuilding it.
- **The feature list below describes what is implemented**, not how well each feature has been tested on large or varied libraries. No per-feature maturity level is published yet.
- **Interoperability with Picasa** is limited as described above: the shared `.picasa.ini` format does not make concurrent use safe.
- **Python and Qt were chosen for portability** ([ADR-001](docs/decisions/gui-toolkit.md)). Whether a Python core can meet responsiveness targets on large libraries is an open question that the plan above proposes to answer with a benchmark.
- The unpacked Windows build is about 1 GB.

These observations come from a single machine and a single library; other setups may behave better or worse.

## Features

- **Library management and browsing:** scan and watch folders, browse albums and collections, search and filter photos, import from folders or removable devices, organize files, and manage stars, captions, and tags.
- **Photo viewer:** view photos and videos, move between items, and run slideshows.
- **Editor and effects:** make non-destructive edits stored in `.picasa.ini`; crop and straighten photos, remove red eye, retouch, add text overlays, adjust light and color, and apply image effects.
- **Metadata, faces, and places:** read photo metadata and write captions to image files; detect and group faces, assign names, and view or edit geotags on a map.
- **Export and sharing:** export edited photos and videos, create HTML galleries and XMP sidecar files, and prepare photo attachments in the system email application.
- **Movies, collages, and printing:** create movies from photos and compose collages; print photos and contact sheets or split an image across pages for a poster.

## Installation and running

- **Windows:** download the `PicasaPy-Setup-….exe` installer from [Releases](https://github.com/sanchomuzax/PicasaPy/releases) and run it. Python is not required.
- **Linux:** run PicasaPy from source, as described below.

### Run from source on Linux

Install Git and Python 3.12 or newer, then run:

```bash
git clone https://github.com/sanchomuzax/PicasaPy.git
cd PicasaPy
sudo apt-get install -y $(python3 scripts/print_dependencies.py --apt)
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install .
picasapy ~/Pictures
```

### Run from source on Windows

Install Git and Python 3.12 or newer, then run these commands in PowerShell:

```powershell
git clone https://github.com/sanchomuzax/PicasaPy.git
cd PicasaPy
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install .
picasapy "C:\Users\felhasznalo\Pictures"
```

The `picasapy` command opens the photo folder passed to it. The package dependencies are declared in `pyproject.toml` and are installed by `pip install .`.

## Documentation

Project specifications are in [`docs/specs/`](docs/specs/), design decisions are in [`docs/decisions/`](docs/decisions/), and the performance plan is in [`docs/responsiveness-plan.md`](docs/responsiveness-plan.md). Version-specific changes are listed in the [CHANGELOG](CHANGELOG.md).

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the development setup and contribution guidelines.

## License

PicasaPy is licensed under [GPL-3.0](LICENSE).

# Magyar

## Mi a PicasaPy?

A PicasaPy nyílt forráskódú fotókezelő és képszerkesztő Python, PySide6 és Qt Quick alapokon. A Google Picasa modern utódjának készül, és ugyanazt a `.picasa.ini` formátumot olvassa és írja, így a két program ugyanazokkal a fotómappákkal használható. A PicasaPy a módosított képek fájlidejét is frissíti, hogy a már futó Picasa észlelhesse a változást, de a Picasa egy későbbi saját írásakor felülírhatja a külső módosításokat. A közös formátum ezért nem jelent ütközésbiztos, élő szinkronizálást.

A PicasaPy független projekt: nem kapcsolódik a Google-höz, és a Google nem támogatja vagy szponzorálja. A Picasa a Google LLC védjegye.

## A projekt állapota

A PicasaPy korai fázisú projekt. Mielőtt nagy fotógyűjteményre engeded, olvasd el ezt a részt.

- **Hogyan készül.** A kód nagy részét mesterséges intelligenciás kódolóügynökök írják: a Git-előzmények commitjainak nagyjából 78%-a ügynökfiókoktól származik (ld. [`AGENTS.md`](AGENTS.md)). Nagy automatizált tesztkészlet van, de nem bizonyított, hogy a sikeres tesztek valódi, nagy könyvtáron használható alkalmazást jelentenek.
- **A méretezhetőség nem igazolt.** Az egyetlen közzétett méretezési mérés egy 5000 bélyegképes rácsdemó ([ADR-001](docs/decisions/gui-toolkit.md)). Több tízezer mappás vagy fényképes könyvtárra nincs teljesítménymérés vagy -keret. Egy kipróbálásnál (Windows 11, 4 mag, 1.0.185-ös kiadás, kb. 88 000 fájl 24 000 mappában) az első beolvasás közben az ablak hosszú szakaszokon „nem válaszol" állapotot mutatott, egyszerre akár több tíz másodpercre lefagyott, és akár 2,8 GB memóriát használt. Az eddig megtalált okokat a [`docs/responsiveness-plan.md`](docs/responsiveness-plan.md) sorolja fel; ezek a munka szervezésének hibái, egy részük javítva van, de nem mind.
- **Egyéb, ugyanott látott problémák.** Az ablak bezárása beolvasás közben több mint egy percig tartott. Egyszer az indexadatbázis megsérült, és az alkalmazás indításkor összeomlott ahelyett, hogy újraépítette volna.
- **Az alábbi funkciólista azt írja le, mi van megvalósítva**, nem azt, hogy az egyes funkciók mennyire vannak kipróbálva nagy vagy sokféle könyvtáron. Funkciónkénti érettségi szint még nincs közzétéve.
- **A Picasával való együttműködés** a fent leírt módon korlátozott: a közös `.picasa.ini` formátum nem teszi biztonságossá az egyidejű használatot.
- **A Pythont és a Qt-t a hordozhatóság miatt választották** ([ADR-001](docs/decisions/gui-toolkit.md)). Hogy egy Python-mag eléri-e a megfelelő válaszidőt nagy könyvtáron, nyitott kérdés; a fenti terv egy méréssel javasolja eldönteni.
- A kicsomagolt Windows-kiadás körülbelül 1 GB.

Ezek a megfigyelések egyetlen gépről és egyetlen könyvtárról származnak; más környezetben jobb vagy rosszabb eredmény is lehet.

## Funkciók

- **Könyvtárkezelés és böngészés:** mappák beolvasása és figyelése, albumok és gyűjtemények böngészése, keresés és szűrés, importálás mappákból vagy cserélhető adathordozóról, fájlrendezés, csillagok, feliratok és címkék kezelése.
- **Néző:** fényképek és videók megtekintése, léptetés közöttük és diavetítés indítása.
- **Szerkesztő és effektek:** nem destruktív módosítások mentése a `.picasa.ini` fájlba; vágás és kiegyenesítés, vörösszem-javítás, retusálás, szöveg ráhelyezése, fény- és színbeállítások, valamint képeffektek.
- **Metaadatok, arcok és helyek:** fotómetaadatok olvasása és képfeliratok fájlba írása; arcok felismerése és csoportosítása, elnevezése, valamint geocímkék megtekintése és szerkesztése térképen.
- **Exportálás és megosztás:** szerkesztett fényképek és videók exportálása, HTML-galériák és XMP-kísérőfájlok készítése, valamint fényképek előkészítése a rendszer levelezőprogramjához.
- **Filmek, kollázsok és nyomtatás:** fényképekből film készítése és kollázsok összeállítása; fényképek és indexképlapok nyomtatása, illetve poszter több lapra bontása.

## Telepítés és futtatás

- **Windows:** töltsd le a `PicasaPy-Setup-….exe` telepítőt a [Releases](https://github.com/sanchomuzax/PicasaPy/releases) oldalról, és indítsd el. Pythont nem kell külön telepítened.
- **Linux:** a PicasaPy forrásból futtatható, az alábbiak szerint.

### Futtatás forrásból Linuxon

Telepítsd a Gitet és a Python 3.12-es vagy újabb változatát, majd futtasd:

```bash
git clone https://github.com/sanchomuzax/PicasaPy.git
cd PicasaPy
sudo apt-get install -y $(python3 scripts/print_dependencies.py --apt)
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install .
picasapy ~/Pictures
```

### Futtatás forrásból Windowson

Telepítsd a Gitet és a Python 3.12-es vagy újabb változatát, majd PowerShellben futtasd:

```powershell
git clone https://github.com/sanchomuzax/PicasaPy.git
cd PicasaPy
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install .
picasapy "C:\Users\felhasznalo\Pictures"
```

A `picasapy` parancs a megadott fotómappát nyitja meg. A futáshoz szükséges Python-csomagokat a `pyproject.toml` sorolja fel; a `pip install .` telepíti őket.

## Dokumentáció

A projekt specifikációi a [`docs/specs/`](docs/specs/) mappában, a tervezési döntések a [`docs/decisions/`](docs/decisions/) alatt, a teljesítményterv a [`docs/responsiveness-plan.md`](docs/responsiveness-plan.md) fájlban található. A kiadásonkénti változásokat a [CHANGELOG](CHANGELOG.md) sorolja fel.

## Közreműködés

A fejlesztői környezet és a közreműködés tudnivalóit a [`CONTRIBUTING.md`](CONTRIBUTING.md) ismerteti.

## Licenc

A PicasaPy a [GPL-3.0](LICENSE) licenc alatt érhető el.
