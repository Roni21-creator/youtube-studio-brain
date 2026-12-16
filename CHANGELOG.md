# Değişiklik kaydı

## 16.12.2026: İlk yedek ve büyük gözden geçirme

Skill'ler:
- `youtube-uyumluluk-denetcisi` eklendi (Gemini'nin önerdiği denetçi ve 100 puanlık cetvelden uyarlandı). Kapılar (telif, doğruluk, gerçek kişi, AI bildirimi) geçer/kalır; puan: kanca 20, tutma ve akış 25, özgünlük 25, anlatım 15, reklam uygunluğu 15; eşik 85, her kriterde asgari puan. Yazan oturumun puanı yalnız ilk elemedir.
- `youtube-guvenli-icerik-protokolu`: inauthentic/reused/sarı dolar riskleri, 3 başlık + küçük resim fikri, denetçi turu (Adım 2.5), kayıt ve reklam öz-değerlendirmesi, 2027 YPP eşik notu. Açı/kanca kararı varsayılan olarak Claude'un (Roni 6.12.2026); yalnız yüksek risk ya da hikâye çekirdeği/ton/süre/sıra değişikliğinde durup sorulur.
- `anlatim-metni-yazimi`: 9.12.2026 tek omurga kuralı skill'e taşındı (önceden yalnız tur talimatlarındaydı); merak halkaları, ters köşe, kapanış; kanca ilk 5–10 sn (Short'ta 2 sn); yasak kalıplar genişledi; Roni'nin köprüleri serbest ama ara sıra; kurgu uyarısı ilk cümle olmaz (10.12.2026); Türkçe taslak → İngilizce yayın metni → dublaj akışı.
- `sinematografi-sahne-karari`: 3–6 sn ortalama ritim, 8 sn üstü planlarda hareket/ışık/ses olayı.
- `chronoverse-short-sahne-yonetmeni`: kanal adı The ChronoSophia, 2–3 dakikalık Short'a göre çekim sayısı, taslakla çekim listesi, AI bildirimi ve denetim, PC sonrası yerel model lisans kuralı.
- `drive-dosya-ve-onay-duzeni`: çalışma metni Google Doc, seslendirmeye giden son metin .txt; belge içi durum satırı; denetim raporu adı.
- `yeni-konu-degerlendirme`: kanca süresi, ücretsiz ölçüm yolları (kredili araç onaysız yok).
- `turkce-dublaj-uyarlama`: kaynak onaylı Türkçe taslak; dublaj sırası (İspanyolca, Türkçe, Almanca, İtalyanca); dublaj metni de denetimden geçer.

Zamanlanmış turlar:
- İçerik turu: kara delik 1. sıraya ("Sistemimize bir kara delik girerse", Roni 15.12.2026), liste 16 başlık; yeni B2 aşaması: taslağı yazmamış ayrı bir tur denetler; skill'ler yüklenir, özet kurallar yedek olarak kalır.
- Shorts turu: günde 1 (23:23 Berlin); her tur önce önceki Short'u bağımsız denetler, geçerse yenisini yazar, geçmezse düzeltir.

## 16.12.2026 (2): GitHub taraması sonrası

- Haftalık araç keşfi turu: eleme kuralı (kanal tarzı kopyalayan faceless akışlar, kripto token'lı repolar, güvenlik taraması başarısız skill'ler önerilmez; başkasının skill'i kurulmaz, uyarlanır).
- Drive "Kurulum Listesi - PC gelince" v2.2: 56. madde AI Movie Studio 2; J bölümüne iki ret satırı.
- Önerilen skill düzenlemeleri (Roni kaydedince buraya işlenecek): anlatim-metni-yazimi ilk 30 saniye yapısı ve çapa; protokolde yayın paketi ve Adım 4 (yayından sonra izleyici tutma tanısı). Kaynak fikir: agricidaniel/claude-youtube (MIT).

## 16.12.2026 (3): Tur sıklıkları

- Belgesel turu günde 1 (20:37), Shorts turu günde 2 (14:23, 23:23), araç keşfi ayda 2 (1 ve 15inde 09:40). Roni kararı.
