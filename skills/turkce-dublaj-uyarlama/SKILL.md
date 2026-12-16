---
name: "turkce-dublaj-uyarlama"
description: "İngilizce anlatım metninden süresi eşleştirilmiş Türkçe (veya başka dilde) dublaj metni hazırlarken kullan; Roni'nin abisinin ya da Roni'nin seslendireceği metinler için."
---

# Türkçe dublaj uyarlaması

Amaç: İngilizce metnin birebir çevirisi değil; aynı süreye sığan, doğal Türkçe konuşulan, seslendirenin rahat okuyacağı bir metin. Türkçe seslendirmeyi şu an Roni'nin abisi yapıyor; performansa göre Roni de seslendirebilir (8.12.2026).

## 1. Süre eşleştirme
- İngilizce metni bölümlere ayır (sahne veya cümle grubu) ve her bölümün süresini al (ses dosyası varsa ölç, yoksa tahmin et ve "tahmin" yaz).
- Türkçe kelimeler uzun olduğu için kelime değil **hece** say.
- Hedef hece = bölüm süresi (saniye) × seslendirenin hece/saniye hızı.
- Hız ölçülmediyse: abiden rahat okuduğu 30 saniyelik bir örnek kayıt iste, heceyi say, saniyeye böl. Ölçülene kadar kaba tahmin olarak saniyede 4–5 hece kullan ve bunu [TAHMİN] diye işaretle.
- Her bölümün yanına yaz: `[süre: 8 sn | hedef: ~36 hece | yazılan: 34 hece]`
- %10'dan fazla uzunsa kısalt; anlam kaybolmasın.

## 2. Uyarlama kuralları
- Kaynak: Türkçe dublaj, Roni'nin onayladığı Türkçe taslağı temel alır (anlatim-metni-yazimi §7). İngilizceden geri çeviri yapılmaz; metin yalnız süreye ve İngilizce sürümdeki değişikliklere göre ayarlanır.
- Anlamı koru, cümleyi Türkçe düşün. İngilizce yapı ("ki" cümleleri, edilgen çatı yığını) taşıma.
- Evde anlatır gibi ton korunur (anlatim-metni-yazimi becerisi).
- Kısaltma yok, sayılar okunuşuyla: "milattan önce dokuz bin üç yüz".
- İngilizce kelime oyunu veya deyim varsa Türkçe karşılığını bul; yoksa aynı duyguyu veren yeni bir ifade yaz.
- Bilimsel terimler: Türkçe yerleşik karşılığı varsa onu kullan (olay ufku, kütle çekimi); yoksa ilk geçişte kısaca açıkla.

## 3. Seslendiren için işaretler
- `/` kısa nefes, `//` uzun duraklama.
- **Kalın** = vurgulanacak kelime (cümle başına en fazla bir).
- Okunması zor kelime ve özel isimlerin yanına okunuşu: Bugorski (Bu-gor-ski), Göbekli Tepe.
- Arka arkaya zor sesler (ör. "şöyle şaşırtıcı şey") varsa cümleyi değiştir.
- Uzun cümleleri böl: seslendiren nefessiz kalmamalı.

## 4. Çıktı biçimi
Tablo (Roni ve abi için):

| # | Zaman | İngilizce | Türkçe (seslendirilecek) | Süre/hece |
| --- | --- | --- | --- | --- |

Ayrıca abinin okuyacağı temiz sürüm: sadece Türkçe metin, işaretlerle, .txt olarak.

## 5. Diğer diller
Almanca, İspanyolca, İtalyanca gibi dublajlarda aynı yöntem uygulanır; her dilin kendi doğal anlatıcı sesi olur (aksansız). Hece hızı dile ve sese göre ayrı ölçülür.
- Sıra (Roni 11.12.2026): 1 İspanyolca, 2 Türkçe, 3 Almanca, 4 İtalyanca; ilk adım İspanyolca + Türkçe. Tek kanal, çok dilli ses parçaları.
- İspanyolca ve İtalyanca metinleri Roni'nin tanıdıkları kontrol eder; bu dillerde [KONTROL EDEN: ...] satırı boş kalmaz.

## 6. Kontrol
- [ ] Her bölüm hedef sürenin %10'u içinde mi?
- [ ] Sesli okunduğunda doğal mi, çeviri kokuyor mu?
- [ ] Zor kelimelerin okunuşu verildi mi?
- [ ] Anlam kaybı var mı? (İngilizceyle yan yana kontrol)
- [ ] Dublaj metni youtube-uyumluluk-denetcisi'nin reklam uygunluğu adımından geçti mi?