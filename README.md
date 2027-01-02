<h1 align="center">Dijital Kütüphane</h1>

<p align="center">
  A small desktop library: save your books and see how many of them you have finished.
</p>

<p align="center"><b>English</b> · <a href="README.tr.md">Türkçe</a></p>

<p align="center">
  <a href="https://github.com/farukksimsek/dijital-kutuphane/releases/latest/download/DijitalKutuphane.exe"><img src="docs/download.svg" alt="Download for Windows" width="300" align="middle"></a>&nbsp;
  <a href="https://github.com/farukksimsek/dijital-kutuphane/releases"><img src="https://img.shields.io/github/downloads/farukksimsek/dijital-kutuphane/total?style=for-the-badge&label=downloads&color=1f6feb" alt="Total downloads" align="middle"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/made%20with-Python-3776AB?logo=python&logoColor=white" alt="Made with Python">
  <img src="https://img.shields.io/badge/interface-PySide6-41CD52?logo=qt&logoColor=white" alt="Interface: PySide6">
  <img src="https://img.shields.io/badge/database-SQLite-003B57?logo=sqlite&logoColor=white" alt="Database: SQLite">
</p>

<p align="center">
  <img src="docs/acilis.png" alt="Splash screen: bookshelves and the name Dijital Kütüphane" width="620">
</p>

## Download and run

1. Download [`DijitalKutuphane.exe`](https://github.com/farukksimsek/dijital-kutuphane/releases/latest/download/DijitalKutuphane.exe) and put it in a folder of its own.
2. Double-click it. No installation needed.

Your books are saved in `kutuphane.db`, in the same folder as the app. The interface is in Turkish.

**Seeing a Windows warning?** The app is not code-signed, so Windows may show an "unknown publisher" warning the first time you open it.

## Features

- Add, list, update and delete books
- See the share of finished books on a progress bar
- Everything stays on your computer, no internet needed

## Screenshots

| Main screen | Managing books |
| :---: | :---: |
| ![Main screen with a progress bar: 3 of 4 books finished](docs/ana-ekran.png) | ![Managing books: form and book table](docs/kitap-islemleri.png) |

## Run from source

Needs Python 3.

```bash
git clone https://github.com/farukksimsek/dijital-kutuphane.git
cd dijital-kutuphane
pip install -r requirements.txt
python main.py
```

The database is created on first launch.

## Project files

| File | What it does |
| --- | --- |
| `main.py` | The application code |
| `kurulum.py` | Creates the database table |
| `*.ui` | Screens designed in Qt Designer |
| `kaynaklar.qrc`, `kaynaklar_rc.py` | Splash image and the resource file generated from it |

The `kitaplar` (books) table:

| Column | Meaning |
| --- | --- |
| `id` | Record number |
| `kitap_adi` | Title |
| `yazar` | Author |
| `sayfa_sayisi` | Page count |
| `durum` | `1` finished, `0` not finished |

## Build the .exe

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name DijitalKutuphane --icon faruk.ico --add-data "*.ui;." --add-data "faruk.ico;." main.py
```

## License

[MIT](LICENSE)

## About

My first project that brings a database and object-oriented programming together.

Faruk Küçükşimşek · [farukkucuksimsek.com](https://farukkucuksimsek.com)
