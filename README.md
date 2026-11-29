# Barometa · web sitesi

Statik site, GitHub Pages'ten yayınlanır (`main` / kök). Derleme adımı yok; dosyalar elle düzenlenir.
Proje sitesi olduğu için her adres `https://albert-software.github.io/barometa-site/` altındadır; sayfalar arası linkler hep göreli (`../privacy/` gibi) yazılır.

Ana dil İngilizce (kök), Türkçe `/tr/` altında. Adresler iki dilde de İngilizce.

| Sayfa | İngilizce | Türkçe | Nerede kullanılır |
|---|---|---|---|
| Tanıtım | `/` | `/tr/` | App Store Connect › Marketing URL |
| İndir | `/download/` | `/tr/download/` | Paylaş linki, QR kod. iPhone/iPad'den açan App Store'a yönlenir |
| Destek | `/support/` | `/tr/support/` | App Store Connect › Support URL |
| Gizlilik Politikası | `/privacy/` | `/tr/privacy/` | App Store Connect › Privacy Policy URL, uygulama içi link |
| Kullanım Koşulları | `/terms/` | `/tr/terms/` | Uygulama içi link, App Store açıklaması (EULA) |
| Hesap silme | `/delete-account/` | `/tr/delete-account/` | Google Play › Data deletion URL |

Ortak stil `assets/site.css`; renkler uygulamanın kendi renkleri (`packages/ui`).

## Dil
- Her sayfanın başlığında `EN | TR` var; aynı sayfanın öbür dildeki karşılığına gider.
- Tarayıcı diline göre otomatik yönlendirme yok (arama motorları için kötü).
- Her sayfada `canonical`, `hreflang` (en, tr, x-default → İngilizce), `og:locale` ve `og:locale:alternate` var. Yeni sayfa eklerken iki dili birlikte ekleyin ve `sitemap.xml`'e iki adresi de yazın.

## Tema
- Başlıktaki yuvarlak düğme Sistem → Açık → Koyu arasında döner; varsayılan Sistem (cihazın ayarını izler).
- Seçim `localStorage` içinde `theme` anahtarında durur. `<head>`'deki küçük satır içi betik sayfa çizilmeden önce `<html data-theme="light|dark">` koyar, böylece yanıp sönme olmaz. Sistem seçiliyken öznitelik yoktur, CSS `prefers-color-scheme`'e bakar.
- Renkler `site.css` başındaki değişkenlerde: açık değerler `:root`'ta, koyu değerler iki yerde (medya sorgusu ve `[data-theme="dark"]`); birini değiştirirseniz öbürünü de değiştirin.
- Tanıtım sayfasının üst kısmı, alt bilgi ve İndir sayfası iki temada da koyudur (`--night*`, `--deep`, `--cream` sabit). Açık zeminli sayfalarda başlık logosu temaya göre `logo-light.png` / `logo-dark.png` arasında değişir.

## Görseller
- `assets/shots/`: uygulamadan sahte verili ekran görüntüleri (640 px genişlik, Türkçe arayüz).
- `assets/og-en.jpg`, `assets/og-tr.jpg`: link önizleme görselleri (1200×630). Kaynakları `_src/og.html` (İngilizce) ve `_src/og-tr.html` (Türkçe). Değişince yeniden üretin (Türkçe için `og-tr` ile):
  ```
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --hide-scrollbars \
    --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=5000 \
    --user-data-dir=/tmp/chrome-og --screenshot=/tmp/og.png "file://$PWD/_src/og.html" \
    && sips -s format jpeg -s formatOptions 85 /tmp/og.png --out assets/og-en.jpg
  ```
- `assets/qr-download.svg`: `https://albert-software.github.io/barometa-site/download/` adresinin QR kodu (koyu `#111510`, şeffaf zemin). Adres değişirse `qrcode` npm paketiyle yeniden üretin:
  ```
  node -e "require('qrcode').toString('https://albert-software.github.io/barometa-site/download/',{type:'svg',margin:0,color:{dark:'#111510',light:'#0000'}},(e,s)=>require('fs').writeFileSync('assets/qr-download.svg',s))"
  ```

## Arama motorları
- `sitemap.xml` 12 adresin hepsini `hreflang` karşılıklarıyla listeler.
- `robots.txt` yok: proje sitesinde işe yaramaz, alan adının köküne (`albert-software.github.io/robots.txt`) konması gerekir. Sitemap'i Google Search Console'dan elle bildirin.
- `.nojekyll` kalmalı (GitHub Pages `_src` gibi klasörleri atlamasın diye).

## Yayından önce
- Yasal metinler taslaktır; avukata okutulacak (İngilizce çeviri dahil).
- Alan adı alınırsa `canonical`, `hreflang`, `og:url`, `og:image`, JSON-LD, `sitemap.xml` ve QR kod yeni adrese çevrilir.
