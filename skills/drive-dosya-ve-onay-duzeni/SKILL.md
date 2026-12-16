---
name: drive-dosya-ve-onay-duzeni
description: Roni'nin projelerinde Drive'a veya proje klasörüne dosya kaydederken, sürüm verirken, onay durumu işaretlerken ve karar/devir notu yazarken kullan.
---

# Drive dosya ve onay düzeni

Amaç: Roni, ortaklar ve gelecekteki Claude oturumları her dosyayı aynı düzende bulsun; hiçbir onaylı iş kaybolmasın.

## Temel kurallar
1. **Orijinal asla üzerine yazılmaz.** Değişiklik = yeni sürüm dosyası.
2. **Kişisel ve banka bilgileri proje dosyalarına girmez.**
3. **Roni'ye her dosyanın linki verilir.**
4. Varsayılan kayıt yeri: Drive "Claude Projeler" › "Claude Alanı" ve ilgili proje klasörü.

## Dosya adı
`KOD_konu_tur_vN_DURUM.uzanti`

- **KOD:** seri kodu (TC The Tigris Clock, BO Beyond the Ordinary, HQ The Human Question, SH Shorts) + varsa numara. Proje kodu yoksa kısa konu adı.
- **konu, tür:** küçük harf, alt çizgi; Türkçe karakter kullanılabilir.
- **vN:** v1, v2... Küçük düzeltme v5.1, v5.2.
- **DURUM:** `ONERI` (Roni görmedi/onaylamadı), `ONAYLI` (Roni açıkça onayladı). Reddedilen dosya silinmez; adı `RED_` ile başlar.
- **Eskiyen sürüm:** yerine yenisi geçince başına `ESKI_` eklenir.
- **Belge içi durum satırı** (dosyanın ilk satırı): `TASLAK, Roni onayı bekliyor` → `RONİ OKUMASINDA` (denetimden 85 ve üstü puanla geçti) → `ONAYLI`. Dosya adındaki ONERI ilk iki durumu kapsar.
- **Denetim raporu:** `KOD_..._DENETIM_vN`, denetlenen metnin yanına.

Örnek: `BO15_insanlik_tarihi_dizi_konsept_v2_ONAYLI.txt`

## Onay kuralları
- Onay sadece Roni'den gelir ve açık olmalıdır ("onaylandı", "tamam bu olsun").
- "Bir bak", "en iyisini seç", "kaydet değerlendiririz" onay değildir → ONERI kalır.
- Roni'ye ulaşılamaması (gece, iş) onay değildir.
- Harcama, yayınlama, dışarı gönderme, silme: her zaman ayrı ve açık onay.
- Gerçek kişilerin fotoğraf, video ve sesleri onaysız bulut servisine yüklenmez.

## Karar kaydı (her önemli karar için bir satır)
`tarih | karar | neden | onaylayan | seri | yerine geçtiği karar | durum (ÖNERİ/ONAYLANDI/REDDEDİLDİ/ERTELENDİ)`

## Ders satırı (her iş bitince)
`beklenti → gözlem → bir dahaki kullanım → ne zaman geçersiz`

## Devir notu (uzun işlerde, klasörde DEVAM_NOTU.txt)
Son doğrulanmış sürüm, son iyi kare/çekim, açık kalite kapısı, engel, sıradaki adım, iş kodu. Başka bir oturum buradan devam edebilmeli.

## Teslim formatları
- Çalışma metni: Google Doc (telefonda okunur, yorum yazılabilir; zamanlanmış turlar böyle üretir).
- TTS'e ya da seslendirene gidecek son metin: ayrıca .txt (başlıksız, kısaltmasız, sahne notu yok).
- Görsel: PNG veya JPG.
- Video: telefonda oynayan H.264 MP4 kopyası da olsun.
- PDF sadece Roni isterse.

## Başlanmamış iş
Yerel erişim yoksa yapılabileni üret (metin, çekim listesi, iş tanımı, betik), render işini `BEKLIYOR` diye işaretle. Başlamamış işi başladı diye raporlama.