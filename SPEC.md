# GalaForum — Ürün Spesifikasyonu V1.2

Durum: Onay bekliyor
Uygulama planı: `PLAN.md` (V1.2)

Sürüm geçmişi:

- V1.0: İlk spesifikasyon (fiziksel kart dahil)
- V1.1: Fiziksel kart çıkarıldı; revizyon kararları işlendi
- V1.2: Dil listesi, statüler, üye geçişi, telefon, yaş, reklam, web, çeviri, harita, forum ana ekranı, kart paylaşımı, yönetim paneli, organik büyüme, QA ve görsel varlık kararları işlendi

İşaretler:

- **[DOĞRULANACAK]**: Karar verildi, ama uygulamadan önce teknik olarak doğrulanması gerekiyor. Doğrulama görevi `PLAN.md` içinde.

---

## 1. Ürün tanımı

GalaForum, Galatasaray taraftarları için bağımsız, forum odaklı ve ücretsiz bir topluluk uygulamasıdır.

İki ana özelliği vardır:

- Forum
- Buluşmalar

Maç Merkezi, Kartım ve Profil bu iki özelliği destekler.

### 1.1 Bağımsızlık

- GalaForum, Galatasaray Spor Kulübü ile bağlantılı değildir.
- Kulüp tarafından onaylanmamış, desteklenmemiş ve kulüp adına konuşmayan bağımsız bir taraftar topluluğudur.
- Bu ifade şu yerlerde açıkça yazılır:
  - Açılış ekranının altında kısa bir satır
  - Profil > Hakkında
  - Kullanım koşulları
  - Mağaza açıklamaları (21 dil)
  - Web forumunun alt bilgisi
- Resmî Galatasaray logosu, arması, kulüp logoları ve lisanssız futbolcu fotoğrafları kullanılmaz.

### 1.2 Değişmez ilkeler

- Ziyaretçi herkese açık içeriği okuyabilir. Yazmak için aktif dijital taraftar kartı gerekir.
- Özel mesajlaşma yoktur.
- Bahis, gerçek para ödülü ve kumar unsuru yoktur.
- Sahte kullanıcı, sahte yorum, sahte etkileşim ve sahte istatistik üretilmez.
- Test edilmemiş kapasite "destekleniyor" diye raporlanmaz.
- Taraftar kartı, rakip takım taraftarlarının manipülasyonunu azaltan bir mekanizmadır. Kesin taraftarlık doğrulaması değildir ve öyle sunulmaz.
- Fiziksel kart V1 kapsamında yoktur.

---

## 2. Marka ve görsel varlıklar

### 2.1 Logo

- Özgün metalik altın aslan korunur.
- GalaForum marka yazısı korunur.
- Logoda beş yıldız ve "1905" bulunmaz.
- Marka ve görsellerin fikrî mülkiyet uygunluğu yayın öncesinde ayrıca değerlendirilir.

### 2.2 Renk ve tema

- V1 yalnızca koyu temadır. Açık tema sonraki sürümlere bırakılır.
- Palet:
  - Vişne çürüğü ipek zemin
  - Bordo
  - Şampanya altını
- Parlak kırmızı ve neon renk kullanılmaz.
- Metin kontrastı WCAG AA seviyesini karşılar.

### 2.3 Katmanlı varlık yapısı

Görsellerin içine metin gömülmez. Her parça ayrı katmandır:

| Katman | Kaynak |
|---|---|
| Arka plan | Yazısız açılış şablonu: vişne çürüğü ipek zemin, altın dekoratif ışıklar, dekoratif çizgiler |
| Hemen Başla buton zemini | Şablondaki altın buton zemini (metinsiz) |
| Onboarding noktaları | Şablondaki noktalar |
| Aslan animasyonu | Ayrı video katmanı |
| GalaForum marka yazısı | Ayrı görsel katmanı |
| Buton metinleri ve diğer metinler | Kodla, seçili dilde çizilir |

### 2.4 Tasarım ilkeleri

- Onaylı tasarım görselleri referans alınır.
- Forum sade, hızlı ve anlaşılırdır.
- Görsel dekorasyon kullanıcı içeriğinin önüne geçmez. Süsleme açılış, Kartım ve üst başlıkla sınırlıdır.
- Her ekran, geliştirilmeden önce tasarım onayına sunulur.

### 2.5 Yazı tipleri

- GalaForum marka yazısı görsel katmandır; her dilde aynı görünür.
- İmza yazısı (Allura) yalnızca Latin alfabeli dillerde kullanılır.
- Her yazı sistemi için fallback yazı tipi vardır:
  - Latin (tr, en, de, fr, nl, es, it, pt, id, pl, sv, da, nb, az)
  - Kiril (ru)
  - Yunan (el)
  - Arap (ar)
  - Çince (zh-Hans)
  - Japonca (ja)
  - Korece (ko)
  - Devanagari (hi)
- Hiçbir dilde kutucuk veya bozuk karakter görünmez.

---

## 3. Açılış

- İlk açılışta özgün altın aslan animasyonu oynar.
- Video dikey (9:16) hazırlanır.
- Video, yazısız açılış şablonunun üzerinde ayrı katman olarak durur ve zeminle bütünleşir.
  - Koyu hale, siyah kenar veya dikdörtgen video sınırı görünmez.
  - Şeffaf video zorunlu değildir. Zemini birebir eşleşen opak video da kabul edilir. **[DOĞRULANACAK]** Seçim iOS, Android ve web'de test edilerek yapılır.
- Kükreme sesi yalnızca ilk açılışta çalar.
  - Cihaz sessiz moddaysa ses çalmaz.
  - "Hareketi azalt" açıksa animasyon yerine son kare gösterilir.
- Animasyon atlanabilir.
- Sonraki açılışlarda doğrudan Forum açılır.

---

## 4. Ana navigasyon

Alt menüde beş sekme vardır:

1. Forum (varsayılan açılış ekranı)
2. Maç Merkezi
3. Kartım
4. Buluşmalar
5. Profil

Ayrı bir ana sayfa veya Gündem sekmesi yoktur.

---

## 5. Üyelik

### 5.1 Giriş yöntemleri (V1)

- Apple ile giriş
- Google ile giriş
- E-posta ile giriş

Telefonla doğrudan giriş V1'de yoktur.

### 5.2 Telefon

- Telefon yalnızca risk bazlı ek doğrulama için kullanılır.
- Normal kullanıcıya SMS gönderilmez.
- Ek doğrulama tetikleyicileri:
  - Kısa sürede çok sayıda hesap açılan cihaz veya ağ
  - Yeni hesabın olağandışı gönderi veya şikâyet hareketi
  - Moderatörün işaretlemesi

### 5.3 Hesap birleştirme

- Bir üye birden fazla giriş yöntemini aynı hesaba bağlayabilir.
- Aynı doğrulanmış e-posta adresiyle gelen farklı giriş yöntemleri aynı üyeye bağlanır.
- Apple'ın "e-postamı gizle" adresi gerçek adresle eşleşmez; bu durumda üye, Profil > Giriş yöntemleri ekranından hesabını elle bağlar.
- Bir üye yalnızca bir taraftar numarası alır. Numara hesaba değil üyeye bağlıdır; birleştirmede ikinci numara oluşmaz.
- **[DOĞRULANACAK]** Supabase Auth'un hesap bağlama davranışı üç sağlayıcıyla test edilir.

### 5.4 Kayıt bilgileri

- Benzersiz kullanıcı adı: zorunlu
- Ad ve soyad: isteğe bağlı, varsayılan olarak herkese gizli
- 18 yaş beyanı: zorunlu
- Taraftar taahhüdü: zorunlu
- Kullanım koşulları ve gizlilik metni onayı: zorunlu

### 5.5 Yaş

- V1 genel üyelik sınırı 18 yaştır.
- Bu ürün kararıdır; mağaza yaş derecelendirmesi ayrıca belirlenir.
- Yaş beyana dayanır. Kimlikle doğrulanmış yaş olarak sunulmaz.
- Kimlik belgesi veya T.C. kimlik numarası toplanmaz.
- Ziyaretçi olarak okuma için yaş beyanı istenmez.

### 5.6 Yetki kuralı

Hesap ve taraftar kartı yetkileri sunucu tarafında uygulanır. İstemcideki kontrol tek başına yeterli sayılmaz.

---

## 6. Dijital taraftar kartı (Kartım)

- Ücretsizdir.
- Taraftar taahhüdü onaylanınca aktifleşir.
- Aktif kartı olmayan kullanıcı konu açamaz ve yorum yapamaz. Bu kural veritabanında uygulanır.

### 6.1 Ayrı tutulan üç alan

| Alan | Değer | Değişir mi |
|---|---|---|
| Taraftar numarası | Sıra numarası | Hiçbir zaman |
| Kalıcı statü | Numaraya göre (6.2) | Hiçbir zaman |
| Kart durumu | Aktif / Askıda | Moderasyona göre |

Kart durumu, taahhüt onaylanmadan önce içeride "taahhüt bekliyor" olarak tutulur. Bu durumda kart kullanıcıya aktif kart olarak gösterilmez.

Topluluk itibar seviyesi (rozetler, seviye) bu üç alandan bağımsızdır.

### 6.2 Kalıcı statüler

| Taraftar numarası | Statü |
|---|---|
| 1 – 1.905 | Kurucu Taraftar |
| 1.906 – 10.000 | Öncü Taraftar |
| 10.001 – 100.000 | İlk Nesil |
| 100.001 ve sonrası | GalaForum Taraftarı |

- Statüler kalıcıdır.
- Parayla satın alınamaz, değiştirilemez, devredilemez.
- Silinen hesabın numarası tekrar dağıtılmaz.
- 1.905 sayısı yalnızca bu kuralda geçer; logoda ve resmî izlenim yaratacak yerlerde kullanılmaz.

### 6.3 Kart içeriği

- Özgün altın aslan ve GalaForum markası
- Görünen ad
- Taraftar numarası
- Kalıcı statü
- Üyelik tarihi
- Kart durumu (Aktif / Askıda). Geçerlilik tarihi yoktur.
- QR kod

### 6.4 QR doğrulama

- QR, herkese açık bir doğrulama sayfasını açar.
- Sayfa yalnızca şunları gösterir:
  - Görünen ad
  - Taraftar numarası
  - Kalıcı statü
  - Kart durumu
- QR, kullanıcı kimliğini açık taşımaz; sunucunun doğruladığı imzalı bir anahtar taşır.
- Doğrulama sayfası e-posta, telefon, gerçek ad veya şehir göstermez.
- Doğrulama sayfası arama motorlarında indekslenmez.

### 6.5 Kart paylaşımı

Paylaşım seçenekleri:

- Instagram hikâyesi için 9:16 görsel
- Sosyal medya gönderisi için kare görsel
- WhatsApp
- X
- Görsel olarak kaydetme
- Kart doğrulama bağlantısını paylaşma

Paylaşım görselinde bulunanlar:

- Özgün altın aslan
- GalaForum markası
- Görünen kullanıcı adı
- Taraftar numarası
- Kalıcı statü
- Üyelik tarihi
- QR kod (isteğe bağlı, kullanıcı seçer)

Kurallar:

- Gerçek ad, telefon, e-posta ve diğer özel bilgiler paylaşım görseline konmaz.
- Paylaşım bağlantısından gelen ziyaretçi, uygulama yüklüyse uygulamaya, değilse GalaForum web sayfasına yönlendirilir.

### 6.6 Gelecek seçenek

Premium dijital kart tasarımları ileride isteğe bağlı gelir kalemi olabilir. V1'de yoktur.

---

## 7. Mevcut üyelerin geçişi

- Mevcut üyeler korunur.
- Taraftar numaraları, mevcut üyelerin kayıt sırasına göre ayrılır.
- Mevcut üyeye, taraftar taahhüdünü onaylayana kadar aktif kart verilmez. Ayrılan numara ve statü bu sürede korunur.
- Mevcut "Kurucu Üye" rozetine sahip üyelerin kazanılmış hakları korunur:
  - Rozet silinmez, profilde görünmeye devam eder.
  - Bu üyeler kayıt sırası gereği 1–1.905 aralığındadır, dolayısıyla Kurucu Taraftar statüsü alır.
- Geçiş veri kaybı oluşturmaz.
- Geçiş öncesi ve sonrası kullanıcı, konu, yorum ve rozet sayıları karşılaştırılır; fark varsa geçiş geri alınır.
- Ayrıntılı geçiş planı `PLAN.md` bölüm 3'te.

---

## 8. Forum

### 8.1 Forum ana ekranı

Üst başlık:

- Özgün altın aslan
- GalaForum yazısı
- Arama
- Bildirimler

Filtreler:

- Gündem
- En Yeni
- Kategoriler
- Takip

Konu kartı:

- Kategori
- Başlık
- Kısa içerik önizlemesi
- Kullanıcı adı
- Profil fotoğrafı
- Üyelik rozeti (kalıcı statü)
- Paylaşım zamanı
- Yorum sayısı
- Beğeni sayısı

Konu açma düğmesi her zaman kolay erişilebilir yerdedir.

### 8.2 Kategoriler

1. Genel Gündem
2. Futbol
3. Transfer
4. Yönetim
5. Diğer Branşlar
6. Tarihimiz
7. Taraftar Köşesi

- Kategori yapısı yönetim panelinden düzenlenebilir (ad, açıklama, sıra, görünürlük).
- Mevcut konular silinmeden yeni kategorilere taşınır. Taşıma tablosu `PLAN.md` içinde.

### 8.3 Özellikler

- Konu açma
- Yorum yapma
- Yoruma cevap verme
- Alıntı
- Beğeni
- @bahsetme
- Yorum düzenleme ve silme
  - Düzenlenen yorumda "düzenlendi" işareti görünür.
  - Silinen yorum yer tutucu olarak kalır.
- Kaydetme
- Gönderiye görsel ekleme
- Profil fotoğrafı
- Anket: tek veya çoklu seçim, isteğe bağlı bitiş süresi
- Yorum sıralama: en eski, en yeni, en çok beğenilen
- Arama
- Mesaja doğrudan bağlantı
- Şikâyet ve engelleme

### 8.4 Ziyaretçi ve web erişimi

- Ziyaretçi herkese açık konuları ve yorumları okuyabilir.
- Herkese açık konu bağlantısı, uygulama yüklü değilse web forumunda açılır.

---

## 9. Maç Merkezi

- Maç ve skor girişi moderatör kontrollüdür. Lisanslı canlı spor verisi V1'de zorunlu değildir.
- Her maç için otomatik maç konusu açılır (Futbol kategorisinde).
- İlk 11 tahmini
- Skor tahmini
- Oyuncu puanlama (maç bitince açılır)
- Maçın oyuncusu oylaması
- Canlı maç sohbeti
  - Yavaş mod
  - Mesaj hız sınırı
  - Moderatör müdahalesi (mesaj kaldırma, susturma)
- Bahis ve gerçek para ödülü yoktur. Tahminlerin karşılığı yalnızca rozet ve sıralamadır.
- Oyuncu adları kullanılabilir. Lisanssız futbolcu fotoğrafları ve kulüp logoları kullanılmaz.

---

## 10. Buluşmalar

Forum ile birlikte uygulamanın iki ana özelliğinden biridir.

- Ülke ve şehir seçimi
  - Konum izni verilmese bile ülke ve şehir elle seçilerek bölüm kullanılabilir.
- Harita ve liste görünümü
- Taraftar dostu mekânlar
- Buluşma oluşturma (yalnızca onaylı organizatörler)
- Organizatör onayı: başvuru yapılır, yönetim onaylar veya reddeder.
- Katılım ve kapasite kontrolü
- Bekleme listesi: yer açılınca sıradaki kişi otomatik katılımcı olur ve bildirim alır.
- Takvime ekleme
- Etkinlik bildirimleri
- Etkinlik iptali ve iptal bildirimi
- Şikâyet ve moderasyon

### 10.1 Güvenlik ve gizlilik

- Katılım için 18 yaş beyanı zorunludur.
- Buluşmalar yalnızca güvenli, kamuya açık mekânlarda düzenlenir.
- Özel ev adresi yayınlanmaz.
- Katılımcı listesinin görünürlüğü:
  - Ziyaretçi: yalnızca katılımcı sayısı
  - Üye: katılımcı sayısı ve görünen adı göstermeyi kabul eden katılımcılar
  - Organizatör ve moderasyon: tam liste

### 10.2 Harita

- **[DOĞRULANACAK]** Üretimde OpenStreetMap'in ücretsiz karo sunucusu kullanılmaz. MapLibre ve ticari kullanıma uygun karo sağlayıcıları karşılaştırılır (`PLAN.md` F6.0).

---

## 11. Profil

- Görünen ad, profil fotoğrafı, biyografi, şehir, favori kategori
- Rozetler ve itibar seviyesi
- Takip edilen üyeler, konular ve kategoriler
- Kayıtlı gönderiler
- Giriş yöntemleri ve hesap bağlama
- Bildirim ayarları
- Dil seçimi
- Engellenen üyeler
- Hukuki sayfalar ve bağımsızlık beyanı
- Hesap silme

---

## 12. Dil desteği

### 12.1 Desteklenen 21 dil

| Dil | Kod | Yazı yönü |
|---|---|---|
| Türkçe | tr | Soldan sağa |
| İngilizce | en | Soldan sağa |
| Almanca | de | Soldan sağa |
| Fransızca | fr | Soldan sağa |
| Hollandaca | nl | Soldan sağa |
| İspanyolca | es | Soldan sağa |
| İtalyanca | it | Soldan sağa |
| Portekizce | pt | Soldan sağa |
| Arapça | ar | Sağdan sola |
| Rusça | ru | Soldan sağa |
| Basitleştirilmiş Çince | zh-Hans | Soldan sağa |
| Japonca | ja | Soldan sağa |
| Korece | ko | Soldan sağa |
| Endonezce | id | Soldan sağa |
| Hintçe | hi | Soldan sağa |
| Lehçe | pl | Soldan sağa |
| İsveççe | sv | Soldan sağa |
| Danca | da | Soldan sağa |
| Norveççe | nb | Soldan sağa |
| Yunanca | el | Soldan sağa |
| Azerbaycanca | az | Soldan sağa |

### 12.2 Arayüz

- 21 dilin hepsinde arayüz desteği ilk yayın için zorunludur.
- Arayüz, bildirimler ve mağaza içerikleri 21 dile çevrilir.
- Sağdan sola düzen (Arapça) desteklenir.

### 12.3 Kullanıcı içeriği

- Nihai hedef: 21 dilin hepsinde konu açma ve yorum yapma.
- Bir dilde yazma yetkisi, o dil için moderasyon ve içerik filtreleme testleri tamamlanmadan açılmaz.
- Türkçe, İngilizce ve Almanca ile başlamak teknik bir geçiş seçeneğidir; kalıcı ürün kısıtlaması değildir.
- Ayrı dil forumları oluşturulmaz; herkes aynı forumda yazar.
- Otomatik çeviri:
  - Kullanıcı gönderiyi kendi dilinde okur.
  - "Orijinali göster" her zaman vardır.
  - Çeviriler önbelleğe alınır.
- Moderatör, şikâyet edilen içeriği orijinali ve kendi dilindeki çevirisiyle birlikte görür.
- Otomatik filtre tek başına yeterli sayılmaz; şikâyet ve insan moderasyonu devam eder.

### 12.4 Servis kesintisinde davranış

- Çeviri servisi çalışmazsa gönderi orijinal diliyle gösterilir; forumun geri kalanı çalışmaya devam eder.
- Moderasyon servisi çalışmazsa yeni içerik silinmez veya kaybolmaz; güvenli inceleme kuyruğuna alınır ve yazarına "inceleniyor" olarak görünür.

### 12.5 Mağaza yerelleştirmesi

- Mağaza içerikleri, platformların gerçekten desteklediği dil kodlarına göre hazırlanır.
- **[DOĞRULANACAK]** Her dilin App Store ve Google Play karşılığı tek tek kontrol edilir. Karşılığı olmayan dil için en yakın desteklenen mağaza dili kullanılır; uygulama içi arayüz yine o dilde çalışır.

---

## 13. Bildirimler

- Uygulama içi bildirim kutusu
- Telefona anlık bildirim
- Bildirim türü bazında ayar
- Bildirim metinleri kullanıcının dilinde gönderilir.

---

## 14. Organik büyüme

- Gerçek taraftar sayacı: aktif kartlı üye sayısı, gerçek zamanlı veya düzenli aralıklarla güncellenir.
- İlk 1.905 Kurucu Taraftar kampanyası: kalan Kurucu Taraftar sayısı gerçek veriden gösterilir.
- Paylaşılabilir dijital taraftar kartı (6.5)
- Ülke ve şehir bazlı anonim taraftar istatistikleri
  - Yalnızca sayı gösterilir; kişi gösterilmez.
  - Üye sayısı belirli bir eşiğin altındaki şehirler ayrı gösterilmez, "diğer" altında toplanır (kişinin tanınmasını önlemek için).
- Herkese açık forum bağlantıları
- Uygulama ve web arasında deep link desteği
- Sahte kullanıcı, sahte yorum ve sahte istatistik kesinlikle oluşturulmaz.

---

## 15. Web

- **[DOĞRULANACAK]** Önerilen teknoloji: Next.js + Vercel + mevcut Supabase backend. Kesin seçim öncesinde mevcut Expo web altyapısı, maliyet ve uyumluluk karşılaştırılır (`PLAN.md` F1.5).
- Web forumu arama motorlarıyla uyumludur.
- Herkese açık konu bağlantıları uygulama yüklü değilse web üzerinden açılır.
- Arama motorlarında indekslenmeyenler:
  - Profil ayrıntıları ve özel kullanıcı bilgileri
  - Kart doğrulama sayfaları
  - Kaldırılmış, gizlenmiş veya incelemedeki içerik
  - Yönetim paneli

---

## 16. Moderasyon ve yönetim paneli

### 16.1 Moderasyon

Mevcut altyapı korunur:

- Şikâyet kuyruğu
- İçerik kaldırma ve geri alma
- Susturma ve yasaklama
- Rol yönetimi
- İşlem kaydı
- Üye engelleme

Çok dilli moderasyon eklenir (12.3).

### 16.2 Yönetim paneli

Ayrı bir web yönetim panelidir. Temeli ilk fazda kurulur, her özellik kendi fazında panele eklenir.

Temel:

- Yönetici girişi
- Çok faktörlü doğrulama
- Rol kontrolü
- İşlem kayıtları
- Temel gösterge paneli

Bölümler:

- Kullanıcı ve kart yönetimi
- Forum ve kategori yönetimi
- Maç yönetimi
- Buluşma, organizatör ve mekân yönetimi
- Dil ve moderasyon yönetimi
- Reklam ayarları (gelecek sürüm için; V1'de etkisiz)

---

## 17. Gelir modeli

- Uygulama ücretsizdir.
- Zorunlu abonelik yoktur.
- Dijital taraftar kartı ücretsizdir.
- V1 reklamsızdır.
  - AdMob SDK ilk sürüme eklenmez.
  - SDK bulunmayan sürümde reklam uzaktan açılamaz.
  - Yönetim panelinde gelecekte kullanılacak reklam ayarları hazırlanabilir.
  - Reklam entegrasyonu ayrı bir sürüm ve görev olarak planlanır. O sürümde gizlilik formları, kullanıcı izinleri ve takip politikaları yeniden değerlendirilir.
  - Agresif tam ekran reklam kullanılmaz.
- Anlaşmalı işletmeler ve sponsorlu buluşmalar ilerleyen aşamalarda değerlendirilir.

---

## 18. Performans

- Mevcut çalışan backend korunur. Gereksiz yeniden yazım yapılmaz.
- Supabase plan limitleri ve gerçek zamanlı bağlantı kapasitesi doğrulanır.
- Aşamalı yük testi hedefleri: 1.000, 10.000 ve 50.000 eşzamanlı kullanıcı.
- Maç saatlerindeki yoğunluk özel olarak test edilir.
- Bir hedef, testi geçmeden "destekleniyor" olarak raporlanmaz.

---

## 19. Kapsam dışı (V1)

- Fiziksel kart (üretim, sipariş, adres, kargo, ödeme)
- Telefonla doğrudan giriş
- Reklam ve reklam SDK'sı
- Açık tema
- Özel mesajlaşma
- Lisanslı canlı maç verisi
- Abonelik ve uygulama içi satın alma
- Premium dijital kart tasarımları

---

## 20. Kabul kriterleri (ürün düzeyi)

1. Ziyaretçi, giriş yapmadan herkese açık konuları ve yorumları okuyabilir.
2. Aktif kartı olmayan hesap, API üzerinden bile konu açamaz ve yorum yapamaz.
3. Numara aralıkları doğru statüyü verir: 1.905 → Kurucu Taraftar, 1.906 → Öncü Taraftar, 10.001 → İlk Nesil, 100.001 → GalaForum Taraftarı.
4. Aynı üye, farklı giriş yöntemleriyle girse de tek taraftar numarasına sahiptir.
5. Silinen hesabın numarası başka bir üyeye verilmez.
6. QR doğrulama sayfası yalnızca 6.4'teki dört bilgiyi gösterir ve indekslenmez.
7. Askıya alınan hesabın kartı ve QR sayfası "Askıda" gösterir; statü ve numara değişmez.
8. Kart paylaşım görselinde gerçek ad, telefon veya e-posta yoktur.
9. Uygulama Forum sekmesiyle açılır; ilk açılış dışında video oynamaz.
10. Açılış videosunda koyu hale, siyah kenar veya dikdörtgen sınır görünmez (iOS, Android, web).
11. Arayüz 21 dilin her birinde eksik çeviri olmadan açılır; Arapçada düzen aynalanır.
12. Yazma yetkisi kapalı bir dilde yazma denemesi sunucuda reddedilir.
13. Çeviri servisi kapalıyken forum çalışır ve gönderiler orijinal dilinde görünür.
14. Moderasyon servisi kapalıyken gönderilen içerik kaybolmaz, inceleme kuyruğuna düşer.
15. Moderatör, şikâyet edilen yabancı dildeki içeriği kendi dilinde ve orijinaliyle birlikte görür.
16. 18 yaş beyanı vermeyen kullanıcı üye olamaz ve buluşmaya katılamaz.
17. Konum izni vermeyen kullanıcı, ülke ve şehir seçerek buluşmaları görebilir.
18. Dolu buluşmaya katılmak isteyen kullanıcı bekleme listesine girer; yer açılınca otomatik geçer.
19. Maç sohbetinde yavaş mod açıkken, süre dolmadan gönderilen ikinci mesaj sunucuda reddedilir.
20. Uygulama paketinde reklam SDK'sı yoktur.
21. Taraftar sayacı ve şehir istatistikleri yalnızca gerçek veriden hesaplanır.
22. Hiçbir ekranda resmî kulüp logosu, beş yıldız + 1905 birleşimi veya lisanssız oyuncu fotoğrafı yoktur.
23. Uygulamada fiziksel kartla ilgili hiçbir ekran, düğme, bildirim veya veri tablosu yoktur.
24. Geçiş sonrası kullanıcı, konu, yorum ve rozet sayıları geçiş öncesiyle aynıdır.
