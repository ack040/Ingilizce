# İngilizce Kelime

Türkçe konuşanlar için **çevrimdışı çalışan** İngilizce kelime uygulaması —
çoktan seçmeli bir alıştırma uygulaması (PWA). Kardeş uygulamalar
[dutch-vocab](https://github.com/ack040/dutch-vocab) ve
[spanish](https://github.com/ack040/spanish) ile aynı motoru kullanır; bu sürüm
**Türkçeden İngilizce öğrenmek** için hazırlanmıştır.

## Özellikler

- CEFR **A1–C1** seviyelerinde kelimeler; her kelimede Türkçe anlamı, kısa bir
  İngilizce tanım, bir İngilizce örnek cümle ve cümlenin Türkçe çevirisi.
- **Dört alıştırma modu**
  - English → Türkçe (İngilizce kelimeyi tanıyın)
  - Türkçe → English (İngilizce karşılığını hatırlayın)
  - Karışık (iki yön birden)
  - English → English (İngilizce tanımı okuyup kelimeyi seçin)
- **Uyarlanır zorluk** — isteğe bağlı seviye testi başlangıç seviyenizi belirler,
  sonra her tur seviyenizi ~%70 başarı hedefine göre yukarı veya aşağı ayarlar ve
  komşu seviyelerden kelime karıştırır.
- **Kullanıcı profilleri** — aynı cihazı birkaç kişi kullanabilir.
- **Hataları çalış modu** — bilemediğiniz kelimeler kaydedilir; bir kelimenin
  listeden çıkması için **iki kez** doğru cevaplanması gerekir (tek doğru şans
  eseri olabilir). İstediğiniz kelimeyi elle de ekleyebilirsiniz.
- **İlerleme grafiği** — seviyenizin zaman içindeki değişimi, her turun puanıyla.
- 🔊 **Telaffuz** — cihazın kendi İngilizce sesiyle, çevrimdışı çalışır.
- **Seçenekler** — Türkçesine çok benzeyen kelimeleri gizleme, ilerlemeyi JSON
  olarak yedekleme ve geri yükleme.
- **Tamamen çevrimdışı** — servis işçisi (service worker) tüm dosyaları
  önbelleğe alır; uçakta da çalışır, çevrimiçi olunca kendini günceller.

## Çalıştırma / yayına alma

Derleme adımı yoktur, saf statik bir sitedir. `index.html` dosyasını yerel bir
sunucudan açın veya **GitHub Pages** ile yayınlayın
(Settings → Pages → *Deploy from a branch* → `main` / kök dizin). Depodaki
`.nojekyll` dosyası Pages'in dosyalara dokunmamasını sağlar.

## Geliştirme

Vanilla JavaScript, HTML ve CSS. Kelime listesi `data.js`; alıştırma motoru,
uyarlanır mantık ve arayüz `app.js`; çevrimdışı önbellek `sw.js` içinde.

Veri kurallarını denetlemek için:

```bash
node scripts/lint-data.js data.js
```

**RockStonePebble Studios** tarafından yapılmıştır.
