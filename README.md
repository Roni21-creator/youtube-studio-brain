# youtube-studio-brain

The ChronoSophia kanalının Claude tarafındaki "beyni": Roni'nin skill'leri ve zamanlanmış turların talimatları. Amaç yedek ve sürüm geçmişi: bir değişiklik kötü çıkarsa eski hâline dönülebilir.

Asıl çalışan kopyalar claude.ai hesabındadır (skill'ler ve zamanlanmış görevler). Bu repo onların yedeğidir; burada bir dosyayı değiştirmek hesaptaki skill'i değiştirmez.

## Klasörler

- `skills/` : Roni'nin 8 skill'i, her biri kendi klasöründe `SKILL.md` olarak.
  - `youtube-guvenli-icerik-protokolu` : her video projesinin 3 adımlı ana akışı (risk analizi, senaryo, yayın öncesi kontrol)
  - `youtube-uyumluluk-denetcisi` : telif, YPP özgünlük ve reklam uygunluğu denetimi; kanalın tek kalite cetveli (4 kapı + 100 puan, eşik 85)
  - `anlatim-metni-yazimi` : anlatım metni kuralları (tek omurga, kanca, merak halkaları, yasak kalıplar, Türkçe → İngilizce → dublaj akışı)
  - `turkce-dublaj-uyarlama` : süresi eşleştirilmiş dublaj metni
  - `sinematografi-sahne-karari` : olaya göre plan, açı, hareket, lens, ışık seçimi
  - `chronoverse-short-sahne-yonetmeni` : Short'lar için 9:16 çekim listesi ve görsel tarifleri
  - `yeni-konu-degerlendirme` : yeni konuyu araştırıp kataloğa yerleştirme
  - `drive-dosya-ve-onay-duzeni` : dosya adı, sürüm, onay durumu, karar ve devir notları
- `turlar/` : zamanlanmış görevlerin talimatları (her tur sıfırdan başlayan ayrı bir oturumdur).
- `CHANGELOG.md` : neyin, ne zaman, neden değiştiği.

## Kurallar

- Bu repo özeldir (private). Kişisel ve banka bilgisi, şifre, anahtar buraya girmez.
- Hesaptaki bir skill ya da tur talimatı değişince buradaki kopya da güncellenir ve CHANGELOG'a bir satır eklenir.
