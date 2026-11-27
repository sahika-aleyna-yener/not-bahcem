# 🌸 Not Bahçem

**Her not bir tohum.** Aklına gelenleri unutmaman için pastel, suluboya doodle temalı bir not uygulaması. Eklediğin notlar bahçende filizlenir, tamamladıkça çiçek açar.

Tek bir `index.html` dosyasından oluşur. Kurulum, sunucu ya da hesap gerekmez: dosyayı tarayıcıda açman yeterli.

## Özellikler

- **Bahçe:** Her bölümün kendi çiçeği var (ayçiçeği, papatya, kır çiçeği, gül, çan çiçeği, lale, karahindiba, gelincik, menekşe, lavanta). Not eklediğinde o bölümün bahçesinde bir tomurcuk filizlenir, not tamamlandığında tomurcuk açar. Bahçeler anasayfanın altında, *Bahçem* sayfasında ve her bölümün başında görünür. Bitkiye tıklarsan notu açılır.
- **Bölümler:** Bilim, Okul, Topluluk, Gönüllülük, Dil, Gelişim, Teknik gelişim, Kitaplar & filmler, Fikirler & projeler, Staj & başvurular. Kendi bölümünü ekleyebilir, adını, doodle'ını ve rengini seçebilir, sırasını değiştirebilir, gizleyebilir ya da silebilirsin.
- **Önem sırası:** Her not dört seviyeden birini alır: ★★★ Çok önemli, ★★ Önemli, ★ Normal, ☾ Bir gün. Önem etiketine tıklayınca seviye değişir.
- **Sıralama:** Önem, Son tarih, En yeni ya da *Benim sıram* (sürükle-bırak ya da ↑ ↓ butonları).
- **Son tarih:** Tüm notlara eklenebilir ve geri sayım olarak görünür ("3 gün kaldı", "Bugün!", "2 gün geçti"). *Yaklaşanlar* sayfası notları Gecikenler / Bu hafta / Bu ay şeklinde gruplar.
- **Başvuru takibi:** İsteyen istediği bölümde açabilir. Şirket, pozisyon, durum (Başvurulacak → Başvuruldu → Mülakat → Teklif / Olumsuz) ve ilan linki alanları eklenir; durumlara göre filtreleme yapılabilir.
- **Yapılacak kutucukları:** `- [ ] ` ile başlayan satırlar tıklanabilir kutucuğa dönüşür ve ilerleme çubuğu gösterilir.
- **Hızlı not:** Anasayfadan yaz, Enter'a bas, not eklensin.
- **Arama:** `Ctrl/⌘ + K` ya da `/` ile açılır. Başlık, içerik, etiket ve şirket adlarında arar.
- **Geri al:** Silinen not ya da bölüm tek tıkla geri gelir.
- **Yedekleme:** Tüm verini `.json` olarak indirebilir, sonra "birleştir" ya da "değiştir" seçeneğiyle geri yükleyebilirsin.
- Telefonda da çalışır, koyu modu vardır.

## Kısayollar

| Tuş | İşlev |
|---|---|
| `N` | Yeni not |
| `/` veya `Ctrl/⌘ + K` | Ara |
| `Ctrl/⌘ + Enter` | Notu kaydet |
| `Esc` | Pencereyi kapat |

## Veriler nerede?

Notlar tarayıcının `localStorage` alanında (`notbahcem.v1` anahtarıyla) saklanır, hiçbir sunucuya gönderilmez. Aynı tarayıcıda dosyayı tekrar açtığında notların yerinde durur. Başka bir cihaza taşımak için **Yedeği indir** ile aldığın dosyayı orada **Yedekten yükle** ile açman yeterli.

Uygulama Claude artifact'ı olarak açıldığında notlar hesabına özel bir bulut alanına da kaydedilir. GitHub sürümünde bu özellik devre dışıdır ve sadece `localStorage` kullanılır.

## GitHub Pages ile yayınlama

1. Bu repoyu GitHub'a yükle.
2. **Settings → Pages → Branch: `main` / root** seç.
3. Birkaç dakika sonra `https://<kullanıcı-adın>.github.io/not-bahcem/` adresinden açılır.

## Teknolojiler

Saf HTML, CSS ve JavaScript; framework ya da build adımı yok. Doodle'lar elle çizilmiş inline SVG'lerdir, suluboya efekti SVG `feTurbulence` + `feDisplacementMap` filtreleriyle yapılır. Yazı tipleri: Patrick Hand ve Nunito (Google Fonts).

## Yol haritası fikirleri

- [ ] Hatırlatıcı bildirimleri
- [ ] Sesli not
- [ ] Not içine görsel ekleme
- [ ] Haftalık "bu hafta neler düşündüm" özeti
- [ ] PWA olarak telefona yükleme
- [ ] Mevsimler: bahçenin kışın karlı, baharda kelebekli olması

## Lisans

MIT © 2026 Şahika Aleyna Yener
