# boraozkalp.com — Yayına alma

Bu klasör hazır, statik bir web sitesidir (veritabanı ve sunucu kodu yok). Klasörün içindeki her şeyi olduğu gibi yükleyin; `index.html` ana sayfadır.

## Seçenek 1 — Mevcut hosting (cPanel / FTP)
1. Hosting panelinizde **Dosya Yöneticisi**'ni açın ve `public_html` klasörüne girin.
2. Bu zip'i yükleyip orada **Çıkart / Extract** deyin (ya da FileZilla ile tüm dosyaları aktarın).
3. `www.boraozkalp.com` adresini açın; site yayında.

## Seçenek 2 — Ücretsiz: Netlify
1. app.netlify.com → **Add new site → Deploy manually** → zip'ten çıkan klasörü sürükleyip bırakın.
2. **Domain settings → Add custom domain** → `boraozkalp.com` yazın; Netlify'ın gösterdiği DNS kayıtlarını alan adınızı aldığınız firmanın panelinde girin.
3. HTTPS sertifikası otomatik gelir.

## Seçenek 3 — Ücretsiz: GitHub Pages
Dosyaları bir depoya yükleyin, **Settings → Pages** altında yayını açın. `CNAME` dosyası alan adını zaten tanımlıyor; DNS'te `www` için GitHub'ın verdiği CNAME kaydını ekleyin.

## İçerik
- Ana sayfa: biyografi, uzmanlık alanları, 12 makale, seçili LinkedIn paylaşımları, fotoğraf galerisi, deneyim, iletişim.
- `yazilar/` klasöründe her makalenin tam metniyle ayrı bir sayfası var (Google'da tek tek bulunabilir).
- `sitemap.xml` ve `robots.txt` hazır; yayına aldıktan sonra Google Search Console'a `https://www.boraozkalp.com/sitemap.xml` adresini ekleyin.
- Görseller `assets/img/` klasöründe, renk ve yazı tipleri `assets/style.css` dosyasında.
