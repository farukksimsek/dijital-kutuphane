# Dijital Kütüphane

[English](README.md) · **Türkçe**

Kitaplarını kaydettiğin ve ne kadarını okuduğunu takip ettiğin masaüstü uygulaması. Python, PySide6 ve SQLite ile yazıldı.

[![Windows için indir](docs/indir.svg)](https://github.com/farukksimsek/dijital-kutuphane/releases/latest/download/DijitalKutuphane.exe)

![Açılış ekranı](docs/acilis.png)

## Nasıl açılır

İndirdiğin `DijitalKutuphane.exe` dosyasını bir klasöre koy ve aç. Kurulum gerekmez. Kitapların aynı klasördeki `kutuphane.db` dosyasında durur.

Uygulama imzalı olmadığı için Windows ilk açılışta "bilinmeyen yayıncı" uyarısı gösterebilir.

## Neler yapıyor

- Kitap ekler, listeler, günceller ve siler
- Okunan kitapların oranını ilerleme çubuğunda gösterir
- Kayıtları bilgisayarında tutar, internet gerektirmez

| Ana ekran | Kitap işlemleri |
|---|---|
| ![Ana ekran](docs/ana-ekran.png) | ![Kitap işlemleri](docs/kitap-islemleri.png) |

## Kaynak koddan çalıştırma

```bash
git clone https://github.com/farukksimsek/dijital-kutuphane.git
cd dijital-kutuphane
pip install -r requirements.txt
python main.py
```

Veritabanı ilk açılışta kendiliğinden oluşur.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `main.py` | Uygulamanın kodu |
| `kurulum.py` | Veritabanı tablosunu oluşturur |
| `*.ui` | Qt Designer ile çizilen ekranlar |
| `kaynaklar.qrc`, `kaynaklar_rc.py` | Açılış görseli ve ondan üretilen kaynak dosyası |

`kitaplar` tablosu: `id`, `kitap_adi`, `yazar`, `sayfa_sayisi`, `durum` (1 okundu, 0 okunmadı).

## EXE oluşturma

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name DijitalKutuphane --icon faruk.ico --add-data "*.ui;." --add-data "faruk.ico;." main.py
```

## Lisans

[MIT](LICENSE)

## Hakkında

Veritabanını ve nesne tabanlı programlamayı bir arada kullandığım ilk proje.

Faruk Küçükşimşek · [farukkucuksimsek.com](https://farukkucuksimsek.com)
