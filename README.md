# Rose Consultant — roseconsultant.international

`roseconsultant.international` sitesinin WordPress yedeğinden (2020 arşivi) yeniden inşâ edilmiş, derleme adımı **olmayan** tamamen statik kurumsal web sitesi. GitHub'a pushlandığında Vercel üzerinde otomatik yayınlanır.

## Yapı

```
├── index.html        # Ana sayfa (sektör slider'ı + öne çıkan projeler)
├── about.html        # Hakkımızda / vizyon / nasıl çalışırız
├── services.html     # 9 sektörün detay sayfaları (anchor'lı)
├── projects.html     # Referans projeler (BPIS, Model Fabrika, özel güvenlik)
├── careers.html      # Kariyer
├── contact.html      # İletişim (form, e-posta istemcisini açar)
├── 404.html          # Vercel için özel 404 sayfası
├── robots.txt
├── vercel.json       # Statik yapılandırma + asset cache
└── assets/
    ├── css/style.css # Tüm stiller (bağımlılık yok)
    ├── js/main.js    # Slider + mobil menü + scroll animasyonu (bağımlılık yok)
    └── img/          # Logo + orijinal slider görselleri (optimize edilmiş)
```

- **Framework yok**: düz HTML/CSS/JS. `npm install` gerekmez, sıfır derleme hatası riski.
- Görseller WordPress yedeğindeki `main_slider.zip` ve logo dosyalarından alındı, `sips` ile optimize edildi.
- Metinler WordPress veritabanı dökümünden (`corpusin_wp589.sql`) çıkarıldı; tema demo metinleri ("Consulting WP") marka adıyla değiştirildi.

## Lokal önizleme

```sh
python3 -m http.server 8080
# http://localhost:8080
```

## Vercel'e dağıtım

Depo Vercel'e bağlandığında her `git push` otomatik yayınlanır. Manuel deploy için:

```sh
npx vercel deploy --prod --yes --token=<VERCEL_TOKEN>
```

## İçerik güncelleme

Tüm metinler HTML dosyalarının içinde, Türkçe/İngilizce anlaşılır bölümler hâlinde. İletişim bilgileri her sayfanın header/footer bloklarında tekrar eder — toplu değiştirmek için dosyalar içinde `+90 312 950 41 81` veya `info@roseconsultant.international` araması yapın.

> Not: `info@roseconsultant.international` adresi domain'e göre varsayılarak yazıldı; gerçek posta kutusu adresinizse güncelleyin.
