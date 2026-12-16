---
name: "chronoverse-short-sahne-yonetmeni"
description: "The ChronoSophia (eski adı CHRONOVERSE) Shorts için metinden 9:16 çekim listesi, görsel tarifleri ve görsel kontrolü hazırlar. Short görseli, sahne tarifi veya çekim listesi istenince kullan."
---

# The ChronoSophia Short – Sahne Yönetmeni

Girdi: SH_SHORTS'taki Short metni (Google Doc ya da .txt).
- Çekim listesi taslak metinle de yazılabilir (zamanlanmış Shorts turu böyle yapar).
- Görsel üretimi yalnız Roni'nin onayladığı metinle başlar (durum ONAYLI); onaysız metinle görsel üretilmez.
Çıktı: SH_SHORTS/02_Gorsel/<kod>/ içinde cekim_listesi + S01.png, S02.png ...
Roni ile Türkçe konuş. Tarifler İngilizce yazılır (görsel model İngilizcede daha iyi).

## 1. Çekim listesi (önce bu, görselden önce)
- Metni cümle cümle böl. Short'lar 2–3 dakikadır (Roni 4.12.2026). Görüntü ortalama 3–6 sn'de değişir, ama her değişim yeni görsel gerektirmez: aynı görselden yakınlaşma, kayma veya kırpmayla ikinci bir kadraj çıkarılabilir.
- Kaba hesap (tahmin): 2–3 dakikalık Short ≈ 30–45 çekim; yaklaşık üçte biri aynı görselden kırpma/hareketle → 20–30 ayrı görsel. Görsel sayısını üretim kotası sınırlar; listenin başına toplam çekim ve ayrı görsel sayısını yaz.
- İlk görsel kanca: en çarpıcı, en merak uyandıran kare; ilk 1–2 sn'de anlaşılmalı.
- Her görsel TEK fikir taşır; cümlenin söylediğini göster, süsleme değil.
- Çekim boyutunu çeşitlendir: geniş (yer/ölçek) → orta (eylem) → yakın (duygu/detay). Aynı boyut art arda en fazla 2 kez.
- Short boyunca tek ışık mantığı ve tek renk paleti seç, listenin başına yaz (ör. "sıcak ateş turuncusu + soğuk gece mavisi").
- Aynı karakter/yer tekrar ediyorsa görünüm tarifini bir kez yaz ve her tarife aynen kopyala (süreklilik).
- Her satır: Sxx | süre | metin parçası | çekim boyutu | açı | hareket (yakınlaş/uzaklaş/sola kay/sabit) | tarif.

## 2. Dikey kadraj kuralları (9:16)
- Ana öğe kadrajın üst-orta bölgesinde; alt %20 ve sağ kenar boş kalır (altyazı ve uygulama butonları).
- Hareket payı bırak: görsel kırpılıp kaydırılacağı için ana öğe kenara yapışmasın.
- Yazı, logo, marka, gerçek kişi yüzü YOK. Yazı gerekiyorsa sonradan kurguda eklenir.

## 3. ChatGPT tarif şablonu
"Vertical 9:16 cinematic still. [özne] [eylem], [yer], [dönem]. [çekim boyutu], [açı], [lens: 24mm geniş / 50mm doğal / 85mm yakın]. Lighting: [ışık]. Mood: [duygu]. Color palette: [palet]. Photorealistic, film grain, shallow depth of field. Main subject in upper-middle, empty lower fifth. No text, no letters, no logos, no watermarks, no real or famous people."
- Tarifleri sırayla ver, her biri ayrı mesaj. Gelen görseli hemen Sxx.png adıyla kaydet.
- Kota sınırına takılırsan dur, kalan Sxx'leri cekim_listesi'nde BEKLİYOR diye işaretle, ertesi gün devam et.
- Görsel kaynağı: PC gelene kadar ortağın ChatGPT'si. PC gelince aynı tarifler yerel modelde kullanılır; ticari kullanıma izin veren lisans (ör. FLUX.1 schnell) şarttır, FLUX [dev] ailesi para kazanan işte kullanılmaz (26.11.2026 kararı).

## 4. Görsel kontrol (kota dostu)
- Görselleri tek tek açma; hepsini tek bir temas sayfasında gör (ffmpeg tile veya Python ile).
- Yeniden üret yalnızca: sahne metne uymuyor, yüz/el/beden bozuk, okunur yazı veya logo var, ana öğe alt %20'de, süreklilik bariz kopuk.
- Küçük kusurlar için yeniden üretme (Roni kuralı: ilerleme durmasın).
- Bir sahne 3 denemede olmazsa tarifi sadeleştir; yine olmazsa BEKLİYOR yaz ve Roni'ye tek satırla bildir.

## 5. Bitiş
- "Photorealistic" tarifler gerçekçi yeniden canlandırmadır: çekim listesinin başına [AI BİLDİRİMİ GEREKLİ] yaz.
- Görsel listesini youtube-uyumluluk-denetcisi ile denetle (logo, yazı, gerçek kişi yüzü, telifli karakter).
- SH_Is_Tablosu'nda Durum = GÖRSEL.
- DEVAM_NOTU.txt'ye tek satır: hangi Short, kaç görsel hazır, neler BEKLİYOR, sıradaki adım.
- Harcama, abonelik, yayın, paylaşım yok.