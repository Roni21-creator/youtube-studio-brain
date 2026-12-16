---
name: "youtube-guvenli-icerik-protokolu"
description: "Roni'nin herhangi bir video veya içerik projesine (belgesel, Short, seri, fragman) başlarken ya da yayın öncesi kontrol yaparken kullan."
---

# YouTube para kazanma güvenli içerik protokolü

Roni'nin kuralı: Her geçmiş ve gelecek video projesinde bu üç adım uygulanır. Para kazanmayı engelleyecek hiçbir kural çiğnenmez. Adımlar atlanmaz, sırası değişmez.

## Adım 1: Politika ve özgünlük analizi

Çıktı:
1. **Risk tablosu:** telif hakkı (müzik, görüntü, başkasının metni), hassas konular (şiddet, sağlık, trajik olaylar, din, siyaset), sentetik içerik bildirimi gerekip gerekmediği, çocuklara yönelik görünme riski, toplu üretilmiş/şablon içerik riski (YouTube'daki adı: inauthentic content), yeniden kullanılan içerik riski (reused content: başkasının görüntüsü, haberi, metni yeterince dönüştürülmeden), reklamveren dostu olmama riski (sınırlı reklam / sarı dolar). Her risk için: düşük/orta/yüksek ve nasıl yönetileceği.
   - **Kanal içi tekrar kontrolü:** Kanalın son 5 hazırlanan/yayınlanan videosunun açılışı, yapısı ve kapanışıyla karşılaştır. Aynı iskelet çıkıyorsa açıyı veya anlatı yapısını değiştir.
2. **3 özgün açı:** Aynı konuyu farklı anlatmanın üç yolu. İlk akla geleni seçme; üçü birbirinden gerçekten farklı olsun.
3. **İlk 15 saniye için 2 kanca.**
4. **3 başlık + küçük resim fikri:** Videonun vaadi bunlardan çıkar; metin başlığın verdiği sözü ilk dakikada karşılamalı. Başlık metnin tutamayacağı bir şey vaat etmez (yanıltıcı başlık hem izleyiciyi kaçırır hem politika riski taşır).
5. Benim önerim: hangi açı, hangi kanca, hangi başlık, neden (tek cümle).

**Varsayılan (Roni 6.12.2026, "Nihai karar senin"):** Açı, kanca ve başlık seçimi Claude'undur. Seçimi ve nedenini tek satırla yaz ve Adım 2'ye geç; Roni seçimi taslakla birlikte görür ve değiştirebilir.
**DUR ve Roni'ye sor** yalnız şu hallerde: risk tablosunda yüksek risk var; ya da seçim hikâye çekirdeğini, seri tonunu, format süresini veya yayın sırasını değiştiriyor.

## Adım 2: Sahne sahne senaryo

Her sahne için:
- **Görsel yönlendirme:** sinematografi-sahne-karari becerisine göre (plan, açı, hareket, lens, ışık, neden).
- **Ses tasarımı:** ortam sesi, efekt, müzik yatağı, sessizlik anları.
- **İngilizce ana metin** (yapay zekâ sesi için): anlatim-metni-yazimi becerisine göre.
- **Türkçe dublaj uyarlaması:** süresi eşleştirilmiş, turkce-dublaj-uyarlama becerisine göre.

Kurallar: Şablon giriş/çıkış ve geçiş yok; yapay zekâ klişesi kelime yok; dinlemek için yaz; görüntü kelimeyle değişsin; ekranda uzun yazı yok; doğrulanmamış bilgi [DOĞRULANMALI].

Ek kurallar:
- **Yorum katmanı:** Başkasının olayı, haberi veya araştırması kullanılıyorsa özetle yetinme; karşılaştırma, kendi yorumumuz ve izleyici için neden önemli olduğu eklenir.
- **Görsel kaynak:** Telifli film/dizi/yayın klibi, marka logosu veya telifli karakter gerektiren sahne önerme. Kaynak sırası: kendi ürettiğimiz (Blender, yerel model), kamu malı / CC0 arşiv belge ve görüntü (kaynak linki ve lisansı varlık listesine yazılır), ticari kullanıma uygun lisanslı stok.
- **Müzik ve efekt:** Yalnız ticari kullanıma uygun lisanslı kütüphane ya da kendi ürettiğimiz ses. Parça adı ve lisansı varlık listesine yazılır.
- **Reklamveren dili:** Konudan kaçılmaz (gereksiz hassasiyet yok), anlatım dili ayarlanır: savaş, ölüm, felaket anlatılır ama kan/yara ayrıntısı, şok görüntü ve küfür yok; özellikle ilk 30 saniyede, başlıkta ve küçük resimde. Sağlık ve para konularında kesin vaat yok.

## Adım 2.5: Denetçi turu (Kalite kapısı)

Taslak bitince, Roni'ye göstermeden önce youtube-uyumluluk-denetcisi skill'ini çalıştır. Kapılar, 100 puanlık kalite cetveli ve eşik (tüm kapılar geçti, toplam en az 85, hiçbir kriter asgarinin altında değil) orada tanımlıdır; kurallar tek yerde durur. Rapor metinle birlikte proje klasörüne kaydedilir. Bu tur projedeki 5 aşamalı yayın öncesi incelemenin yerini tutmaz; 5. aşamadaki bağımsız oturum yine yapılır.

## Adım 3: Yayın öncesi kontrol

1. **Sentetik içerik bildirimi:** Gerekli mi? Gerçekçi görünen yapay zekâ yeniden canlandırmalarında varsayılan: açık. Gerekçesiyle yaz.
2. **En güçlü 2 Shorts aralığı:** zaman damgasıyla (ör. 02:14–04:30) ve neden.
3. **Riskli kelime/sahne listesi:** telif veya politika riski taşıyan her kelime, görüntü, müzik parçası; zaman damgası ve çözümü.
4. [DOĞRULANMALI] işaretlerinin hepsi çözüldü mü?
5. Müzik, ses ve görsel varlıkların lisansları ticari kullanıma uygun mu?
6. **Kayıt:** Sentetik içerik bildirimi kararı ve lisans listesi video koduyla birlikte proje klasörüne yazılır (karar, neden, tarih).
7. **Reklam uygunluğu öz-değerlendirmesi:** YouTube Studio'daki reklam uygunluğu sorularına (dil, şiddet, yetişkin konu, şok edici içerik, hassas olaylar vb.) dürüst cevap taslağı hazırla.

Yayınlama kararı her zaman Roni'nindir. Claude yayınlamaz.

## Not
YouTube kuralları değişebilir. Emin olmadığın bir politika noktasında YouTube'un güncel resmi yardım sayfasını kontrol et ve tarihini yaz.

Yardımcı skill'ler: social-media-skills eklentisindeki genel YouTube skill'leri (youtube-long-form, youtube-shorts, hook-writer, thumbnail-design, youtube-publishing-and-metadata) fikir ve kontrol için kullanılabilir. Kanal kurallarıyla çelişirlerse Roni'nin skill'leri geçerlidir.

Eşik notu (16 Aralık 2026'da doğrulandı): 1 Şubat 2027'den itibaren yeni başvurularda reklam ve Premium geliri için 1.000 abone + son 365 günde 8.000 izlenme saati ya da son 90 günde 20 milyon Shorts izlenmesi gerekir. Shorts Creator Pool'dan pay için mevcut ortaklarda da 90 günde 10 milyon Shorts izlenmesi aranır. Sonuç: hız için kaliteyi düşürmek eşiği kolaylaştırmaz; para kazanmanın ana yolu uzun videodur, Shorts keşif içindir.