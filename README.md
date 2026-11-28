# Barometa · web sitesi

Statik site, GitHub Pages'ten yayınlanır (`main` / kök). Derleme adımı yok; dosyalar elle düzenlenir.

| Sayfa | Adres | Nerede kullanılır |
|---|---|---|
| Tanıtım | `/` | Pazarlama URL'si |
| İndir | `/indir/` | Paylaş linki, QR kod. iPhone'dan açan App Store'a yönlenir |
| Destek | `/destek/` | App Store Connect › Support URL |
| Gizlilik Politikası | `/gizlilik/` | App Store Connect › Privacy Policy URL, uygulama içi link |
| Kullanım Koşulları | `/kosullar/` | Uygulama içi link, App Store açıklaması (EULA) |
| Hesap silme | `/hesap-silme/` | Google Play › Data deletion URL |

Ortak stil `assets/site.css`; renkler uygulamanın kendi renkleri (`packages/ui`).

## Görseller
- `assets/shots/`: uygulamadan sahte verili ekran görüntüleri (640 px genişlik).
- `assets/og.jpg`: link önizleme görseli. Kaynağı `_src/og.html`; değişince yeniden üret:
  ```
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
    --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=5000 \
    --screenshot=/tmp/og.png "file://$PWD/_src/og.html" && sips -s format jpeg /tmp/og.png --out assets/og.jpg
  ```
- `assets/qr-indir.svg`: `/indir/` adresinin QR kodu (adres değişirse yeniden üret).

## Yayından önce
- Yasal metinler taslaktır; avukata okutulacak.
- Alan adı alınırsa `canonical`, `og:url`, `og:image`, `sitemap.xml` ve QR kod yeni adrese çevrilir.
