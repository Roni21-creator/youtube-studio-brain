---
name: "youtube-uyumluluk-denetcisi"
description: "Roni'nin kanalı için yazılmış bir senaryoyu, Short'u, sahne planını, başlık/küçük resmi veya varlık listesini yayından önce telif, YPP özgünlük ve reklam uygunluğu açısından denetlerken kullan; ortağın ChatGPT çıktıları dahil."
---

# YouTube uyumluluk denetçisi

Amaç: Kanalın YPP incelemesinde reddedilme, sarı dolar ve telif uyarısı riskini en aza indirmek; bunu yaparken içeriğin gücünü kırmamak.

Bu skill youtube-guvenli-icerik-protokolu'nun Adım 2.5 (denetçi turu) ve Adım 3'ünde (yayın öncesi kontrol) kullanılır. Tek başına da çalışır: eski taslaklarda, zamanlanmış turların ürettiği Short metinlerinde ve ortağın ChatGPT çıktılarında.

## Bağımsızlık
- Metni yazan rolü bırak; yazarın gerekçelerini değil, izleyicinin ve YouTube inceleyicisinin göreceğini değerlendir.
- Mümkünse denetimi metni yazmamış ayrı bir oturumda veya alt ajanda yap (projedeki 5. aşama bağımsız incelemesiyle aynı ilke).

## Ruh: konudan kaçma, dili ayarla
Roni'nin kuralı: gereksiz hassasiyet yok. Korku, dehşet, felaket, savaş, ırk ve sosyolojik nedenler anlatılabilir; izleyicinin dehşeti hissetmesi istenen yerde gerilim korunur. Denetçi konuyu ve gerilimi yumuşatmaz; yalnızca reklamveren kurallarını gerçekten çiğneyen ayrıntıyı (kan/yara tarifi, şok görüntü, küfür, yanıltıcı iddia) düzeltir.

## Adım 1: Özgünlük ve tekrar (inauthentic / reused content)
- Metin, kullanılan kaynakların kelimeleri değiştirilmiş özeti mi? Kaynak listesiyle karşılaştır. Öyleyse REVİZYON: analiz, karşılaştırma ve kendi yorumumuz eklenir.
- Açılış, geçiş ve kapanış kanalın son 5 videosuyla aynı iskelette mi? Tekrarlayan kalıp cümleleri işaretle.
- Görsel plan anlatılan cümleye doğrudan hizmet ediyor mu? Alakasız, arka planda akıp giden stok görüntü dizisi işaretlenir.
- Seri üretim izi: aynı şablonla yazılmış, sadece konusu değişmiş metinler (özellikle Shorts) toplu hâlde kontrol edilir.

## Adım 2: Telif, marka ve kişilik hakları
- Marka logosu, telifli karakter, film/dizi/yayın kesiti, ünlü müzik eseri var mı? Varsa özgün veya lisanslı alternatif öner.
- Her görsel, müzik ve ses efekti için kaynak ve lisans varlık listesinde mi? "Telifsiz" kütüphane müziği de Content ID'ye takılabilir: lisans kanıtı saklanır.
- Arşiv belge ve görüntüler: kamu malı / CC0 / lisanslı olduğu ve kaynak linki yazılı mı?
- Gerçek kişiler: tanınabilir bir kişinin yüzü veya sesi taklit ediliyor mu? Roni'nin kardeşlerinin yüz ve sesi onaysız buluta yüklenmez; ünlü bir kişinin sesi klonlanmaz.

## Adım 3: Reklam uygunluğu (sarı dolar)
- İlk 30 saniye, başlık ve küçük resim ayrıca kontrol edilir; risk en çok buralarda cezalandırılır.
- Kan/yara ayrıntısı, şok görüntü, küfür/argo, cinsel ima, hassas grupları hedef alan ifade var mı?
- Sağlık ve para konusunda kesin vaat var mı?
- Başlık ve küçük resim, videonun içeriğinde karşılanmayan bir şey vaat ediyor mu? (Yanıltıcı başlık spam politikasına girer.)
- Açıklama ve etiketlerde alakasız anahtar kelime doldurma var mı?
- Türkçe ve diğer dublaj metinleri de aynı kontrolden geçer; sorun her ses parçasında ayrı ayrı çıkabilir.

## Adım 4: Doğruluk ve kurgu ayrımı
- Çözülmemiş [DOĞRULANMALI] işareti varken GEÇTİ verilmez.
- Kurgu ile gerçek açıkça ayrılmış mı? Bilimsel iddialar kaynaklı mı?

## Adım 5: Sentetik içerik bildirimi
- İzleyicinin gerçek sanabileceği yapay zekâ görüntüsü, ses klonu veya gerçek olayın gerçekçi canlandırması varsa [AI BİLDİRİMİ GEREKLİ] yaz ve nedenini belirt.
- Proje varsayılanı: BO ve HQ serilerinde gerçekçi canlandırmalarda açık; TC'de video bazında karar.
- Açıkça animasyon/fantastik görüntü veya küçük düzeltmeler için genelde gerekmez; emin değilsen YouTube'un güncel yardım sayfasını kontrol et ve tarihini yaz.

## Kalite cetveli (kanalın tek ölçüsü)

### Kapılar: geçer/kalır, puanla telafi edilmez
1. **Telif ve lisans:** telifli materyal yok; her görsel, müzik ve sesin kaynağı ve ticari lisansı belli.
2. **Doğruluk:** uydurma sayı, tarih, isim veya alıntı yok. Taslakta [DOĞRULANMALI] işareti olabilir; üretime ve yayına geçişte hepsi çözülmüş olmalı.
3. **Gerçek kişiler:** onaysız yüz veya ses taklidi yok.
4. **AI bildirimi:** karar ve gerekçesi yazılı (yayın öncesi kontrolde).
Bir kapı kalırsa durum REVİZYON GEREKLİ veya DURDUR olur; toplam puan kaç olursa olsun.

### Kalite puanı: 100
| Kriter | Puan | Tam puan ölçütü | Asgari |
| --- | --- | --- | --- |
| Kanca ve vaat | 20 | İlk 10 saniyede (Shorts'ta ilk 2 saniyede) merak veya gerilim; başlık ve küçük resmin vaadi ilk dakikada karşılanıyor; selamlaşma ve uzun tanım yok | 12 |
| Tutma ve akış | 25 | Orta bölümde gerilim düşmüyor; her bölüm bir öncekine bağlanıyor; dolgu ve tekrar yok; görüntü ortalama 3–6 saniyede değişiyor, uzun planların nedeni yazılı | 15 |
| Özgünlük ve derinlik | 25 | Konuya kendi açımız, somut örnek, karşılaştırma ve yorum; ansiklopedik özet değil; kanalın önceki videolarıyla aynı iskelet değil | 15 |
| Anlatım kalitesi | 15 | Dinlemek için yazılmış, sesli okununca takılmayan, kanalın sesini taşıyan metin; klişe ve kısaltma yok | 9 |
| Reklam uygunluğu | 15 | Konu ve gerilim korunmuş; kan/yara ayrıntısı, şok görüntü, küfür ve kesin vaat yok; ilk 30 saniye, başlık ve küçük resim temiz | 9 |

Eşik: tüm kapılar geçti, toplam en az 85 ve hiçbir kriter asgari puanın altında değil. Her kriterde kırılan puanın nedeni tek satırla yazılır; neden yazılamıyorsa puan kırılmaz, nedensiz tam puan da verilmez.

Altında kalırsa: nedeni yaz, revize et, yeniden puanla (en fazla 3 tur; hâlâ altındaysa Roni'ye nedeniyle birlikte sun).

Kendi metnine verilen puan şişmeye eğilimlidir: yazan oturumun puanı yalnızca ilk elemedir. Yayına gidecek metinde puan, metni yazmamış ayrı bir oturumda yeniden verilir.

## Düzeltme ilkesi
- En küçük değişiklikle düzelt; anlatım sesini anlatim-metni-yazimi skill'ine göre koru.
- Düzeltmeler önerilir; metni yazan veya Roni uygular. Denetçi bir metni yayına onaylamaz: yayın kararı her zaman Roni'nindir.

## Rapor
1. **Durum:** GEÇTİ / REVİZYON GEREKLİ / DURDUR (DURDUR: telif ihlali, gerçek kişi taklidi veya yanlış bilgiyle yayın riski)
2. **Kapılar ve puan tablosu:** 4 kapı (geçti/kaldı), 5 kriterin puanı ve kırılma nedeni, toplam, eşik geçildi mi, puanı veren oturum (yazan oturum / bağımsız oturum)
3. **Riskler:** her biri için yer (sahne no veya zaman damgası), önem (düşük/orta/yüksek), çözüm; yoksa "Temiz"
4. **Düzeltilmiş satırlar:** eski hâli → yeni hâli (Türkçe karşılığıyla, Roni İngilizce bilmez)
5. **Yayın öncesi kontrol listesi:** lisans kanıtları, AI bildirimi kararı, başlık/küçük resim, açıklama, dublaj parçaları
6. Raporu metnin yanına proje klasörüne kaydet (dosya adına video kodu ve DENETIM ekle).