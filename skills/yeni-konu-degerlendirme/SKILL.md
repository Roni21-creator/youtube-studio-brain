---
name: yeni-konu-degerlendirme
description: Roni yeni bir video, belgesel veya Short konusu önerdiğinde ya da "şu konuyu ekle/değerlendir" dediğinde konuyu araştırıp kataloğa yerleştirmek için kullan.
---

# Yeni konu değerlendirme

Amaç: Gelen her konuyu aynı adımlarla değerlendirmek, kataloğa doğru yere koymak ve tekrarları önlemek.

## Ne zaman
- "Şu konuyu ekle", "bu konu nasıl?", "belgesel yapalım" gibi her yeni konu önerisi.
- Başka bir yapay zekânın (ChatGPT, Gemini) verdiği konu listeleri.

## Adımlar

1. **Kataloğu kontrol et.** Drive "Claude Alanı" › "Ana Konu Kataloğu" (ve 1000 fikirlik katalog). Aynı veya çok benzer konu var mı? Varsa yeni konu ayrı kayıt olmaz; mevcut konuya birleştirilir ya da bir bölümü olur. Hangisiyle birleştirildiğini söyle.
2. **Küresel çerçevede araştır.** Kanal küresel izleyiciye hitap eder. İlgi düzeyini İngilizce aramalarla ölç (YouTube'da benzer videolar, izlenme düzeyleri, Shorts performansı). Türk YouTube'unu tarayarak karar verme. Ücretsiz yollarla ölç (web araması, Firecrawl, YouTube arama sonuçları); vidIQ gibi kredi harcayan araçlar Roni'nin onayı olmadan kullanılmaz.
3. **Kalite testi (her biri evet/hayır):**
   - Bilimsel ya da tarihsel temeli sağlam mı? Kaynak var mı?
   - İzleyiciye "başka bir dünyayı yaşatma" ya da güçlü bir merak sorusu var mı?
   - İlk 5–10 saniyede (Short'ta ilk 2 saniyede) söylenecek bir kanca çıkıyor mu?
   - YouTube politika riski var mı (şiddet, sağlık yanlış bilgisi, hassas olay, telif)? Varsa nasıl yönetilir?
   - Kanaldaki başka videoyu tekrar eder gibi mi duruyor (tekrarlayan içerik riski)?
4. **Format seç:** Short (2–3 dk) / normal belgesel (10–30 dk) / çok bölümlü seri. Büyük konular seriye bölünebilir. Anlatım tarzını da seç: "oradasın" hikâyesi mi, merak uyandıran sunum mu (karıncalar örneği: her konu hikâye tarzına uymaz).
5. **Sıraya yerleştir.** Kriterler: tutarlılık (kanal kategorilerine uyum) ve izleyici ilgisi. Shorts verisi varsa ona göre. Karmaşık puanlama yok; "neden bu sıra" tek cümle.
6. **Kod ver.** Belgesel: BO + sıra numarası; seri ise bölüm sayısı. Geçici yerleştirmeyi "geçici" diye işaretle.
7. **Kaydet.** Konsept dosyası: `KOD_konu_adi_konsept_v1_ONERI.txt` (drive-dosya-ve-onay-duzeni becerisine göre). Katalog güncellemesi yeni sürüm olarak.

## Çıktı (Roni'ye)

Kısa tablo:

| Alan | Değer |
| --- | --- |
| Konu | ... |
| Benzer mevcut konu | yok / şu konuyla birleşti |
| Format ve anlatım tarzı | ... |
| Önerilen sıra | ... (neden: tek cümle) |
| İki kanca adayı | ... |
| Risk | ... |
| Dosya | link |

Sonra tek karar sorusu varsa onu sor (ör. sıra değişikliği onayı). Sıra ve yayın takvimi Roni'nin kararıdır; öneri olarak sun.

## Dikkat
- Roni'nin "beğenmedim" dediği konuları geri getirme.
- Kaynaksız iddiayı doğru gibi yazma; [DOĞRULANMALI] ile işaretle.
- Konuyu yalnızca popüler diye alma; kanalın kimliğine uymuyorsa söyle.