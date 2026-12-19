# GalaForum — Geliştirme Planı V1.2

Durum: Onay bekliyor
Ürün tanımı: `SPEC.md` (V1.2)
Temel: `main` dalındaki çalışan uygulama (faz 0–9 ve sonrası tamamlandı; en son 83 birim testi Mac'te geçti)

Kurallar:

- Mevcut çalışan kod, veritabanı verisi ve testler onaysız silinmez veya değiştirilmez.
- Dosyalar Mac'teki projeye taşınıp depo doğrulanmadan (F0.2) kod geliştirmeye başlanmaz.
- Her ekran, geliştirilmeden önce tasarım onayına sunulur.
- Veritabanı değişiklikleri yeni migration dosyalarıyla yapılır. Eski migration dosyalarına dokunulmaz.
- Her görev, kabul kriterleri doğrulanmadan ve mevcut testler geçmeden "tamamlandı" sayılmaz.
- Her özellik, yönetim paneli bölümüyle birlikte kendi fazında tamamlanır.
- Fiziksel kart hiçbir görevde yer almaz.

İşaretler:

- **[DOĞRULANACAK]**: Karar verildi, ama uygulamadan önce teknik doğrulama gerekiyor.

---

## 1. Mevcut özelliklerin sınıflandırması

### 1.1 KORUNACAK

| Özellik | Bugünkü yeri |
|---|---|
| Konu açma, yorum, alıntı, beğeni, @bahsetme | `services/forum`, `forum_interactions` migration |
| Ziyaretçi okur, üye yazar kuralı (RLS) | `forum_core` migration |
| Arama (sıralı, filtreli) | `app/ara.tsx`, `forum_search_*` |
| Mesaja doğrudan bağlantı, kaldırılan mesaj yer tutucusu | `post_links` migration |
| Şikâyet kuyruğu, içerik kaldırma/geri alma, susturma, yasaklama, rol, işlem kaydı, engelleme | `moderation` migration, `app/moderasyon` |
| Bildirim kutusu, bildirim ayarları, telefona anlık bildirim, `push-dispatch` | `notifications` migration, `supabase/functions/push-dispatch` |
| Moderatörün maç, skor ve olay girişi | `match_admin` migration, `app/mac-yonetimi` |
| Takip (üye, konu, kategori) | `community` migration |
| Hesap silme (silinmiş üye kaydı korunur, kişisel veri silinir) | `delete_my_account` |
| Hukuki sayfalar, kayıt onayı | `app/bilgi`, `lib/legal.ts` |
| Küfür uyarısı (Türkçe) | `lib/profanity.ts` |
| Hata ekranı, sürüm kontrol testleri | `AppErrorBoundary`, `release.sql` |

### 1.2 REVİZE EDİLECEK

| Özellik | Değişiklik |
|---|---|
| Tasarım sistemi | Yeni palet, yalnızca koyu tema, yazı sistemi bazlı fallback |
| Alt menü | Gündem / Maç / Transfer / Topluluk / Daha → Forum / Maç Merkezi / Kartım / Buluşmalar / Profil |
| Gündem ana sayfası | Kalkar; içeriği Forum ana ekranındaki "Gündem" filtresine geçer |
| Açılış | Katmanlı yapı: yazısız şablon + video + marka yazısı + kodla metin |
| Kategoriler | 12 → 7, konular taşınır, panelden düzenlenebilir |
| Otomatik maç konusu | `mac-taktik` yerine `futbol` kategorisine açılır |
| Rozetler | "Kurucu Üye" yeni üyelere verilmez, mevcut sahiplerinde kalır; kategori rozetleri yeni kategorileri sayar |
| Üyelik | E-posta korunur; Apple ve Google eklenir; 18 yaş beyanı; taraftar taahhüdü; ad-soyad isteğe bağlı |
| Profil fotoğrafı | `avatar_url` alanı var, yükleme yok → yükleme eklenir |
| Anket | Tek seçim → tek/çoklu seçim + bitiş süresi |
| İlk 11 | Mevcut kurucu korunur, maça bağlı tahmin olur |
| Canlı maç odası | Tepkiler korunur; sohbet, yavaş mod, hız sınırı eklenir |
| Buluşmalar | Ülke, mekân, organizatör onayı, bekleme listesi, takvim, katılımcı gizliliği |
| Harita | OpenStreetMap ücretsiz karoları → ticari sağlayıcı |
| Moderasyon | Çok dilli inceleme |
| Bildirimler | Metinler kullanıcının dilinde |
| Mobil maç yönetimi ekranı | Korunur; aynı işlevler web paneline de eklenir |
| Bütün arayüz metinleri | Koda gömülü Türkçe → çeviri dosyaları |

### 1.3 YENİ GELİŞTİRİLECEK

- Çeviri altyapısı (21 dil, RTL, yazı tipi fallback)
- Web yönetim paneli (MFA, rol, işlem kaydı, gösterge paneli ve bölümler)
- Apple ve Google ile giriş, hesap bağlama
- Risk bazlı telefon doğrulaması
- Dijital taraftar kartı: numara, kalıcı statü, kart durumu, QR doğrulama
- Kart paylaşımı (9:16, kare, WhatsApp, X, kaydet, bağlantı)
- Yoruma cevap, yorum düzenleme/silme, kaydetme, görsel ekleme, yorum sıralama
- Skor tahmini, oyuncu puanlama, maçın oyuncusu
- Mekânlar, organizatör başvurusu, bekleme listesi
- Gönderi çevirisi, çeviri önbelleği, çok dilli içerik filtresi, inceleme kuyruğu
- Web forumu (SEO), deep link
- Gerçek taraftar sayacı, Kurucu Taraftar kampanyası, anonim ülke/şehir istatistikleri
- Yük testi altyapısı
- Uçtan uca test altyapısı

### 1.4 KALDIRILACAK

- Fiziksel kartla ilgili kod yoktur.
- Eski sekme dosyaları (`app/(tabs)/index.tsx`, `transfer.tsx`, `topluluk.tsx`, `daha.tsx`) içerikleri yeni ekranlara taşındıktan sonra kaldırılır (F2.1). İçerik kaybı olmaz.

---

## 2. Kategori taşıma tablosu

Konu kimlikleri değişmez; yalnızca `category_id` güncellenir. Eski kategori satırları silinmez, gizlenir.

| Eski kategori (slug) | Yeni kategori |
|---|---|
| `serbest` | Genel Gündem |
| `mac-taktik` | Futbol |
| `takim-oyuncular` | Futbol |
| `avrupa` | Futbol |
| `altyapi-akademi` | Futbol |
| `transfer` | Transfer |
| `yonetim-kulup` | Yönetim |
| `basketbol` | Diğer Branşlar |
| `diger-branslar` | Diğer Branşlar |
| `galatasaray-tarihi` | Tarihimiz |
| `taraftar-tribun` | Taraftar Köşesi |
| `mac-oncesi-bulusmalar` | Taraftar Köşesi |

---

## 3. Mevcut üye ve rozet geçiş planı

### 3.1 Koddaki mevcut durum

- Hesap silinince `profiles` satırı "silinmiş üye" kaydı olarak kalır (`deleted_at` dolu), giriş kimliği silinir.
- "Kurucu Üye" rozeti, kayıt anında aktif üye sayısı 1.000 veya altındaysa veriliyor.
- Kategori rozetleri (Taktikçi, Transfer Uzmanı, Tarihçi, Tribün Müdavimi) eski kategori adlarını sayıyor.

### 3.2 Yeni tablo

`fan_cards` (her üye için tek satır):

| Alan | Açıklama |
|---|---|
| `user_id` | Profil; benzersiz |
| `fan_number` | Benzersiz; bir diziden alınır; asla güncellenmez |
| `tier` | Kalıcı statü; numaradan bir kez hesaplanır; asla güncellenmez |
| `state` | `pledge_pending` / `active` / `suspended` |
| `pledged_at` | Taahhüt onay zamanı |
| `created_at` | Numaranın ayrıldığı an |

- Satırlar silinmez. Hesap silinince satır kalır, böylece numara asla yeniden kullanılmaz.
- `fan_number` ve `tier` değişikliğini veritabanı tetikleyicisi reddeder.

### 3.3 Geçiş adımları

1. **Yedek:** Geçişten önce veritabanı yedeği alınır.
2. **Ön sayım:** Kullanıcı (aktif ve silinmiş ayrı), konu, yorum ve rozete göre rozet sayıları bir denetim tablosuna yazılır.
3. **Numara ayırma:** Aktif üyelere `profiles.created_at` sırasıyla (eşitlikte `id`) numara verilir. Statü numaradan hesaplanır. Durum `pledge_pending` olur.
   - Silinmiş üyelere numara verilmez; taahhüt veremezler.
4. **Dizi:** Numara dizisi, verilen en büyük numaradan devam edecek şekilde ayarlanır.
5. **Rozetler:**
   - "Kurucu Üye" rozeti kimseden silinmez.
   - Rozet sahibi her üyenin numarasının 1.905 veya altında olduğu kontrol edilir. Üstünde çıkan olursa rozeti yine korunur ve rapora yazılır.
   - Yeni üyelere "Kurucu Üye" rozeti verilmez (tetikleyici güncellenir); yeni üyeler statü alır.
   - Kazanılmış kategori rozetleri korunur; bundan sonraki sayım yeni kategorilere göre yapılır.
6. **Son sayım:** Aynı sayımlar tekrarlanır. Herhangi bir sayı farklıysa geçişin tamamı geri alınır (tek işlem içinde).
7. **Taahhüt:** Mevcut üye bir sonraki girişinde taahhüt ekranını görür. Onaylayınca kart `active` olur.
   - Onaylamayan üye okumaya devam eder; yazamaz.

### 3.4 Uygulama sırası

1. Yerel test veritabanı
2. Supabase test projesi
3. Üretim (yedekle)

### 3.5 [DOĞRULANACAK]

Gerçek üye verisinin nerede olduğu (canlı bir Supabase projesi var mı, varsa kaç üye var) F0.3'te tespit edilir.

---

## 4. Fazlar ve görevler

Her görevde "Bağımlı" satırı, başlamadan bitmesi gereken görevleri gösterir.

### Faz 0 — Doküman ve doğrulama

**F0.1 SPEC.md V1.2 ve PLAN.md V1.2**

- Bağımlı: —
- Kabul:
  - Fiziksel kart hiçbir bölümde kapsam içi değil.
  - Açık noktalar kapandı; kalanlar [DOĞRULANACAK] olarak işaretli.
  - Plan onaylandı.

**F0.2 Mac deposunun doğrulanması**

- Bağımlı: F0.1
- Kabul:
  - SPEC.md ve PLAN.md Mac'teki projede, commit'li ve GitHub'a gönderilmiş.
  - Mac'teki `main` ile GitHub'daki `main` aynı.
  - TypeScript kontrolü, 83 birim testi ve web/iOS/Android dışa aktarımı hatasız.

**F0.3 Mevcut veri envanteri**

- Bağımlı: F0.2
- Kabul: Canlı Supabase projesi olup olmadığı ve varsa üye, konu, yorum, rozet sayıları yazılı.

### Faz 1 — Temel altyapı

**F1.1 Çeviri altyapısı**

- Bağımlı: F0.2
- Kabul:
  - Arayüz metinleri çeviri dosyalarında; kodda gömülü arayüz metni kalmadığı otomatik testle taranır.
  - Eksik çeviri anahtarı testte hata verir.
  - Cihaz dili otomatik seçilir; Profil'den değiştirilir.
  - Mevcut testler geçer.

**F1.2 21 dil arayüz çevirisi, RTL ve yazı tipleri**

- Bağımlı: F1.1
- Kabul:
  - 21 dilin her birinde eksik anahtar yok.
  - Arapçada düzen aynalanır; geri okları, sekmeler ve listeler doğru yöne döner.
  - 8 yazı sisteminin her birinde örnek ekran kutucuksuz görünür (ekran görüntüsüyle).

**F1.3 Tasarım sistemi V2**

- Bağımlı: F0.2
- Kabul:
  - Yeni renk tokenları; tüm metin/zemin çiftleri WCAG AA testini geçer.
  - Açık tema kodu yok.
  - Tasarım onaylandı.

**F1.4 Görsel varlıklar**

- Bağımlı: F0.2
- Logo (yıldızsız, 1905'siz), uygulama ikonu, bildirim ikonu, yazısız açılış şablonu, metinsiz buton zemini, GalaForum marka yazısı katmanı, 9:16 aslan videosu.
- Kabul:
  - Hiçbir varlıkta beş yıldız + 1905 birleşimi yok.
  - Hiçbir varlığın içinde çevrilmesi gereken metin yok.

**F1.5 Web teknolojisi doğrulaması [DOĞRULANACAK]**

- Bağımlı: F0.2
- Next.js + Vercel ile mevcut Expo web dışa aktarımı karşılaştırılır.
- Kabul: SEO (sunucuda üretilen sayfa), paylaşılan kod miktarı, barındırma maliyeti ve Supabase uyumluluğu yazılı; seçim onaylandı.

**F1.6 Yönetim paneli temeli**

- Bağımlı: F1.5
- Yönetici girişi, çok faktörlü doğrulama, rol kontrolü, işlem kayıtları, temel gösterge paneli.
- Kabul:
  - Çok faktörlü doğrulaması olmayan yönetici panele giremez.
  - Rol kontrolü sunucuda; moderatör yalnızca yetkili bölümleri görür.
  - Panelden yapılan her işlem mevcut işlem kaydına düşer.
  - Gösterge paneli gerçek verileri gösterir (üye, konu, yorum, açık şikâyet).
  - Service role anahtarı tarayıcıya gönderilmez.
  - Tasarım onaylandı.

**F1.7 Deep link altyapısı**

- Bağımlı: F1.5
- Kabul:
  - iOS Universal Links ve Android App Links alan adı doğrulaması geçer.
  - Konu, mesaj ve kart bağlantıları uygulama yüklüyse uygulamada açılır.
  - Mevcut `?mesaj=` bağlantıları çalışmaya devam eder.

### Faz 2 — Navigasyon, açılış ve forum ana ekranı

**F2.1 Beş sekme**

- Bağımlı: F1.1, F1.3
- Kabul:
  - Uygulama Forum ile açılır.
  - Eski sekmelerin içeriği yeni yerlerinde (Gündem → Forum filtresi, Transfer → kategori, Topluluk → Buluşmalar ve Profil, Daha → Profil).
  - Eski bağlantılar çalışır.
  - Tasarım onaylandı.

**F2.2 Açılış**

- Bağımlı: F1.4, F2.1
- Kabul:
  - Katmanlar ayrı: şablon, video, marka yazısı, kodla çizilen metinler.
  - İlk açılışta bir kez oynar; sonra Forum doğrudan açılır.
  - Atla düğmesi var.
  - Sessiz modda ses yok; "Hareketi azalt" açıkken son kare.
  - iOS, Android ve web'de hale, siyah kenar veya dikdörtgen sınır görünmez [DOĞRULANACAK: şeffaf veya opak video seçimi].
  - Tasarım onaylandı.

**F2.3 Forum ana ekranı**

- Bağımlı: F2.1
- Üst başlık, dört filtre, konu kartları, konu açma düğmesi.
- Kabul:
  - Filtreler: Gündem, En Yeni, Kategoriler, Takip (giriş yapmamışsa Takip, girişe yönlendirir).
  - Konu kartında SPEC 8.1'deki dokuz bilginin hepsi var; profil fotoğrafı yoksa baş harf gösterilir.
  - Konu açma düğmesi her kaydırma konumunda tek dokunuşla erişilebilir.
  - Liste, 1.000 konuluk test verisiyle takılmadan kayar.
  - Tasarım onaylandı.

### Faz 3 — Üyelik ve dijital kart

**F3.1 Apple ve Google ile giriş**

- Bağımlı: F0.2
- Kabul: Her iki yöntemle hesap açılır; e-posta girişi çalışmaya devam eder.

**F3.2 Hesap bağlama [DOĞRULANACAK]**

- Bağımlı: F3.1
- Kabul:
  - Aynı doğrulanmış e-posta ile gelen sağlayıcılar aynı üyeye bağlanır.
  - Apple "e-postamı gizle" adresiyle açılan hesap, Profil > Giriş yöntemleri'nden elle bağlanır.
  - Bağlama sonrası üyenin tek taraftar numarası vardır (testle).

**F3.3 Kayıt akışı**

- Bağımlı: F3.1, F1.1
- Kabul:
  - Benzersiz kullanıcı adı, isteğe bağlı ad-soyad, 18 yaş beyanı, taraftar taahhüdü, koşullar onayı.
  - 18 yaş beyanı ve taahhüt olmadan hesap aktif karta ulaşmaz (sunucuda).
  - Kimlik belgesi veya T.C. kimlik numarası istenmez.
  - Tasarım onaylandı.

**F3.4 Kart şeması: numara, statü, durum**

- Bağımlı: F0.3
- Kabul:
  - Eşzamanlı 100 kayıtta çift numara oluşmaz (testle).
  - Statü sınırları doğru: 1.905, 1.906, 10.000, 10.001, 100.000, 100.001.
  - Numara ve statü güncellenemez; satır silinemez (veritabanı testiyle).

**F3.5 Mevcut üye ve rozet geçişi**

- Bağımlı: F3.4
- Bölüm 3'teki adımlar.
- Kabul:
  - Geçiş öncesi ve sonrası kullanıcı, konu, yorum ve rozet sayıları aynı.
  - Mevcut üyelerin numara sırası kayıt sırasıyla aynı.
  - Kurucu Üye rozetleri korunmuş.
  - Taahhüt vermemiş mevcut üye yazamaz, okuyabilir.

**F3.6 Yazma yetkisi kart şartına bağlanır**

- Bağımlı: F3.4
- Kabul: Kartı `active` olmayan hesabın konu, yorum ve sohbet isteği veritabanında reddedilir.

**F3.7 Risk bazlı telefon doğrulaması**

- Bağımlı: F3.3
- Kabul:
  - Risk kuralı tetiklenmeyen hesaba SMS gönderilmez.
  - Tetiklenen hesap doğrulamadan yazamaz (sunucuda).
  - SMS isteklerine kullanıcı, cihaz ve ülke bazlı hız sınırı uygulanır.

**F3.8 Kartım ekranı ve QR doğrulama**

- Bağımlı: F3.4, F1.7
- Kabul:
  - QR yalnızca imzalı anahtar taşır; sahte anahtar "geçersiz" döner.
  - Doğrulama sayfası yalnızca dört bilgiyi gösterir ve `noindex` taşır.
  - Askıdaki kart "Askıda" görünür; numara ve statü aynı kalır.
  - Tasarım onaylandı.

**F3.9 Kart paylaşımı**

- Bağımlı: F3.8
- Kabul:
  - 9:16 ve kare görseller üretilir; Instagram hikâyesi, WhatsApp, X, kaydet ve bağlantı paylaşımı çalışır.
  - QR görsele isteğe bağlı eklenir.
  - Görselde gerçek ad, telefon, e-posta yok (testle).
  - Paylaşılan bağlantı uygulamayı veya web sayfasını açar.
  - Tasarım onaylandı.

**F3.10 Profil fotoğrafı**

- Bağımlı: F3.1
- Kabul: Boyut ve tür sınırı sunucuda; meta veri (konum dahil) temizlenir; moderatör kaldırabilir.

**F3.11 Panel: kullanıcı ve kart yönetimi**

- Bağımlı: F1.6, F3.4
- Kabul:
  - Üye arama, kart durumunu askıya alma ve geri açma, ek doğrulama isteme.
  - Numara ve statü panelden de değiştirilemez.
  - Her işlem işlem kaydına düşer.

### Faz 4 — Forum

**F4.1 Yedi kategori ve taşıma**

- Bağımlı: F3.5
- Kabul:
  - Taşıma öncesi ve sonrası konu ve yorum sayıları aynı.
  - Otomatik maç konusu Futbol'a açılır.
  - Kategori rozetleri yeni kategorileri sayar; kazanılmış rozetler korunur.

**F4.2 Yoruma cevap**

- Bağımlı: F2.3
- Kabul: Cevap bağlı olduğu yorumu gösterir; yorum sahibine bildirim gider; engellenen üyenin cevabı gizli kalır.

**F4.3 Yorum düzenleme ve silme**

- Bağımlı: F2.3
- Kabul:
  - Yalnızca sahibi düzenler ve siler (sunucuda).
  - "Düzenlendi" işareti görünür.
  - Silinen yorum yer tutucu bırakır; mesaj bağlantıları bozulmaz.

**F4.4 Kaydetme**

- Bağımlı: F2.3
- Kabul: Kaydedilenler yalnızca sahibine görünür (RLS testi).

**F4.5 Görsel ekleme**

- Bağımlı: F3.10
- Kabul: Boyut ve tür sınırı sunucuda; meta veri temizliği; şikâyet edilen görsel kaldırılabilir; kaldırılan görsel depodan da silinir.

**F4.6 Anket: çoklu seçim ve süre**

- Bağımlı: F2.3
- Kabul: Süresi dolan ankete oy verilemez (sunucuda); mevcut tek seçimli anketler çalışır.

**F4.7 Yorum sıralama**

- Bağımlı: F4.2
- Kabul: En eski / en yeni / en çok beğenilen; mesaj bağlantısı her sıralamada doğru mesaja gider.

**F4.8 Panel: forum yönetimi**

- Bağımlı: F1.6, F4.1
- Kabul: Kategori ekleme, düzenleme, sıralama, gizleme; konu sabitleme, kilitleme, taşıma; şikâyet kuyruğu. Kategori silme yoktur, yalnızca gizleme.

### Faz 5 — Maç Merkezi

**F5.1 Skor tahmini**

- Bağımlı: F3.6
- Kabul: Maç başladıktan sonra tahmin değiştirilemez (sunucuda).

**F5.2 İlk 11 tahmini**

- Bağımlı: F3.6
- Kabul: Mevcut kurucu korunur; tahmin maça bağlanır; maç başlayınca kilitlenir.

**F5.3 Oyuncu puanlama ve maçın oyuncusu**

- Bağımlı: F3.6
- Kabul: Yalnızca maç bittikten sonra açılır; kişi başı oyuncu başına bir puan, maç başına bir oy.

**F5.4 Canlı maç sohbeti**

- Bağımlı: F3.6
- Kabul:
  - Yavaş mod ve hız sınırı sunucuda.
  - Moderatör mesaj kaldırır ve susturur.
  - Sohbet yükü F10.2'de ölçülmüş.

**F5.5 Panel: maç yönetimi**

- Bağımlı: F1.6
- Kabul: Mobildeki maç yönetimi işlevlerinin hepsi panelde de var; sohbet ayarları (yavaş mod süresi, hız sınırı) panelden değişir.

### Faz 6 — Buluşmalar

**F6.0 Harita sağlayıcı karşılaştırması [DOĞRULANACAK]**

- Bağımlı: F0.2
- MapLibre ve ticari karo sağlayıcıları.
- Kabul: Kullanım limitleri, ticari lisans, atıf, mobil/web uyumu, aylık maliyet ve küresel kapsama yazılı; seçim onaylandı.

**F6.1 Ülke ve şehir**

- Bağımlı: F0.2
- Kabul:
  - Mevcut şehir alanları veri kaybı olmadan ülke + şehir yapısına taşınır.
  - Konum izni olmadan elle seçimle bölüm kullanılır.

**F6.2 Mekânlar**

- Bağımlı: F6.1
- Kabul: Mekân yalnızca panelden eklenir ve onaylanır; özel ev adresi kabul edilmez.

**F6.3 Organizatör onayı**

- Bağımlı: F3.6
- Kabul: Onaysız üye buluşma oluşturamaz (sunucuda); başvuru sonucu bildirimle gider.

**F6.4 Bekleme listesi**

- Bağımlı: F6.3
- Kabul: Yer açılınca sıradaki kişi otomatik katılımcı olur ve bildirim alır; eşzamanlı iptallerde kapasite aşılmaz (testle).

**F6.5 18 yaş kontrolü**

- Bağımlı: F3.3
- Kabul: 18 yaş beyanı olmayan hesap katılamaz (sunucuda).

**F6.6 Harita, liste ve takvim**

- Bağımlı: F6.0, F6.1
- Kabul: Harita ve liste aynı sonuçları gösterir; iOS ve Android takvimine doğru saat dilimiyle eklenir.

**F6.7 Katılımcı listesi gizliliği**

- Bağımlı: F6.4
- Kabul: SPEC 10.1'deki üç görünürlük seviyesi RLS testiyle doğrulanır.

**F6.8 Panel: organizatör ve mekân yönetimi**

- Bağımlı: F1.6, F6.2, F6.3
- Kabul: Başvuru onay/ret, mekân onay/kaldırma, buluşma iptali panelden; her işlem kayda düşer.

### Faz 7 — Çeviri ve çok dilli moderasyon

**F7.0 Servis karşılaştırması [DOĞRULANACAK]**

- Bağımlı: F0.2
- Çeviri: Google Cloud Translation ilk aday. Moderasyon: sağlayıcı karşılaştırması.
- Kabul: Her aday için 21 dil desteği, Türkçe kalite, futbol terimleri (örnek set), maliyet, veri gizliliği, ticari şartlar ve yanıt süresi yazılı; seçim onaylandı.

**F7.1 Gönderi dili**

- Bağımlı: F7.0
- Kabul: Her yeni gönderide dil kodu saklanır; yazar düzeltebilir.

**F7.2 Çeviri ve önbellek**

- Bağımlı: F7.1
- Kabul:
  - Aynı gönderi aynı dile bir kez çevrilir.
  - "Orijinali göster" her zaman çalışır.
  - Düzenlenen gönderinin eski çevirisi kullanılmaz.
  - Çeviri servisi kapalıyken forum çalışır, gönderi orijinal dilinde görünür (testle).
  - Çeviri anahtarı istemcide yok.

**F7.3 Çok dilli içerik filtresi ve inceleme kuyruğu**

- Bağımlı: F7.0
- Kabul:
  - Sonuç üç durumlu: geçer / uyarı / inceleme kuyruğu.
  - Moderasyon servisi kapalıyken içerik kaybolmaz, inceleme kuyruğuna düşer (testle).
  - Mevcut Türkçe küfür uyarısı çalışır.

**F7.4 Moderatör dili**

- Bağımlı: F7.2
- Kabul: Şikâyet kuyruğunda içerik moderatörün dilinde ve orijinaliyle yan yana.

**F7.5 Dil bazlı yazma yetkisi**

- Bağımlı: F7.3
- Kabul:
  - Kapalı dilde yazma sunucuda reddedilir.
  - Her dil için filtre test seti var; test seti geçmeyen dil açılamaz.

**F7.6 Panel: dil ve moderasyon yönetimi**

- Bağımlı: F1.6, F7.5
- Kabul: Dil anahtarları, moderatör dilleri ve inceleme kuyruğu panelde; her işlem kayda düşer.

### Faz 8 — Web ve panel bütünleştirme

**F8.1 Web forumu**

- Bağımlı: F1.5, F1.7, F4.1
- Kabul:
  - Konu sayfaları sunucuda üretilir; JavaScript olmadan başlık ve içerik görünür.
  - Uygulama yüklü değilse paylaşılan bağlantı web'de açılır.
  - Alt bilgide bağımsızlık beyanı var.

**F8.2 İndeksleme kuralları**

- Bağımlı: F8.1
- Kabul: Profil ayrıntıları, kart doğrulama, kaldırılmış/gizli/incelemedeki içerik ve panel `noindex` ve site haritası dışında.

**F8.3 Panel bütünleştirme ve son doğrulama**

- Bağımlı: F3.11, F4.8, F5.5, F6.8, F7.6
- Kabul:
  - Tüm panel bölümleri tek menüde.
  - Her rol için erişim matrisi testle doğrulandı.
  - Reklam ayarları bölümü hazır ama etkisiz (uygulamada SDK yok).

### Faz 9 — Organik büyüme

**F9.1 Gerçek taraftar sayacı**

- Bağımlı: F3.5
- Kabul: Sayı yalnızca `active` kartlardan hesaplanır; elle değiştirilemez.

**F9.2 Kurucu Taraftar kampanyası**

- Bağımlı: F9.1
- Kabul: Kalan Kurucu Taraftar sayısı gerçek veriden; 1.905 dolunca kampanya otomatik kapanır.

**F9.3 Anonim ülke ve şehir istatistikleri**

- Bağımlı: F6.1, F9.1
- Kabul: Eşiğin altındaki şehirler "diğer" altında; hiçbir kişi tanınabilir değil.

**F9.4 Paylaşım ve deep link akışlarının uçtan uca kontrolü**

- Bağımlı: F3.9, F8.1
- Kabul: Konu, mesaj ve kart bağlantıları; uygulama yüklü / yüklü değil, iOS / Android / masaüstü tarayıcı kombinasyonlarında doğru yere gider.

### Faz 10 — Kapasite ve maliyet

**F10.1 Plan limitleri**

- Bağımlı: F0.3
- Kabul: Supabase planının bağlantı, gerçek zamanlı, depolama ve Edge Function limitleri yazılı.

**F10.2 Aşamalı yük testi**

- Bağımlı: F5.4, F10.1
- Kabul: 1.000 → 10.000 → 50.000 eşzamanlı kullanıcı ve maç saati senaryosu için yanıt süresi ve hata oranı raporlandı. Geçmeyen aşama "destekleniyor" yazılmaz.

**F10.3 Maliyet tablosu**

- Bağımlı: F6.0, F7.0, F10.1
- Kabul: Bölüm 6'daki veriler toplandı; ölçek bazlı tablo hazır.

### Faz 11 — QA ve yayın

**F11.1 Mağaza içerikleri**

- Bağımlı: F1.2
- Kabul: 21 dilin her biri için mağaza karşılığı kontrol edildi [DOĞRULANACAK]; karşılığı olmayan için fallback uygulandı.

**F11.2 Fikrî mülkiyet değerlendirmesi**

- Bağımlı: F1.4
- Kabul: Logo, ad, aslan videosu ve tüm görseller için değerlendirme sonucu yazılı.

**F11.3 Mağaza formları**

- Bağımlı: F11.2
- Kabul: Gizlilik etiketleri, veri güvenliği formu ve yaş derecelendirmesi doldurulmuş; reklam SDK'sı olmadığı için takip beyanı yok.

**F11.4 Uçtan uca iOS testleri**

- Bağımlı: Faz 2–9
- Kabul: Bölüm 5'teki 15 akış gerçek iPhone'da ve simülatörde geçti.

**F11.5 Uçtan uca Android testleri**

- Bağımlı: Faz 2–9
- Kabul: Bölüm 5'teki 15 akış gerçek Android cihazda ve emülatörde geçti.

**F11.6 Web ve yönetim paneli testleri**

- Bağımlı: F8.3
- Kabul: Web forumu ve her panel bölümü masaüstü ve mobil tarayıcıda test edildi.

**F11.7 21 dil ve RTL kalite kontrolü**

- Bağımlı: F1.2, F7.5
- Kabul: Her dilde ana ekranların ekran görüntüsü kontrol edildi; taşma, kesilme, kutucuk yok; Arapça aynalı.

**F11.8 Güvenlik ve yetkilendirme testleri**

- Bağımlı: F8.3
- Kabul: Bölüm 9'daki her risk için en az bir test; RLS, kart şartı, rol matrisi ve hız sınırları API seviyesinde doğrulandı.

**F11.9 TestFlight ve Google Play kapalı test**

- Bağımlı: F11.4, F11.5
- Kabul: TestFlight dağıtımı yapıldı; Google Play kapalı testi 12 test kullanıcısı ve 14 gün şartını tamamladı.

**F11.10 Üretim yayın kontrol listesi**

- Bağımlı: F11.1–F11.9
- Kabul: `docs/RELEASE.md` V1.2'ye göre güncellendi; listedeki her madde işaretli.

### V1 sonrası

**R1 Reklam entegrasyonu (ayrı sürüm)**

- AdMob SDK, gizlilik formları, kullanıcı izinleri (iOS takip izni dahil), takip politikaları yeniden değerlendirilir.
- Agresif tam ekran reklam yoktur.

---

## 5. Uçtan uca test edilecek kritik akışlar

1. İlk açılış
2. Ziyaretçi olarak forum okuma
3. Üyelik (Apple, Google, e-posta)
4. Dijital kart oluşturma
5. Kart paylaşma
6. Konu açma
7. Yorum yapma
8. Şikâyet ve engelleme
9. Maç merkezi
10. Canlı maç sohbeti
11. Buluşmaya katılma
12. Bekleme listesi
13. Buluşma iptali
14. Dil değiştirme
15. Hesap silme

---

## 6. Maliyet hesabı için gereken veriler

Her biri 1.000 / 10.000 / 100.000 / 1.000.000 kayıtlı üye ölçeğinde toplanır.

**Kullanım varsayımları**

- Günlük aktif kullanıcı oranı
- Maç saatindeki en yüksek eşzamanlı kullanıcı
- Kullanıcı başına günlük konu, yorum ve sohbet mesajı
- Gönderi başına ortalama karakter
- Görselli gönderi oranı ve ortalama görsel boyutu
- Kendi dilinden farklı dildeki gönderiyi okuyan kullanıcı oranı
- Kullanıcı başına günlük anlık bildirim
- Kart paylaşım sayısı ve paylaşımlardan gelen web ziyareti
- Harita açılış sayısı
- Risk kuralına takılıp SMS alan hesap oranı

**Servis fiyatları (yayın öncesi güncel fiyattan alınacak)**

- Supabase: plan, işlem gücü, veritabanı boyutu, depolama, veri çıkışı, gerçek zamanlı bağlantı ve mesaj, Edge Function çağrıları
- Vercel: plan, trafik, sunucu işlem süresi
- SMS: ülke bazında mesaj başı ücret
- Çeviri: karakter başı ücret
- Moderasyon servisi: istek başı ücret
- Harita: karo veya yükleme başı ücret
- Hata takibi: olay başı ücret

---

## 7. Dış servis bağımlılıkları

| Servis | Ne için | Durum |
|---|---|---|
| Supabase | Veritabanı, giriş, gerçek zamanlı, depolama, Edge Functions | Var; canlı proje durumu F0.3'te doğrulanacak |
| Apple Developer | Apple ile giriş, Universal Links, App Store | Hesap var |
| Google Cloud | Google ile giriş, Cloud Translation (aday) | Kurulacak |
| Firebase Cloud Messaging | Android anlık bildirim | Kurulacak |
| Expo / EAS | Derleme, bildirim gönderimi | Var |
| SMS sağlayıcı | Risk bazlı telefon doğrulaması | Seçilecek |
| Moderasyon servisi | Çok dilli içerik filtresi | Seçilecek (F7.0) |
| Harita karo sağlayıcı | Buluşma haritası | Seçilecek (F6.0) |
| Vercel | Web forumu ve yönetim paneli (önerilen) | Seçim F1.5'te |
| Alan adı | Web forumu, deep link doğrulaması | Belirlenecek |
| Hata takibi | Çökme raporları | Seçilecek |
| Google AdMob | — | V1'de kullanılmaz (R1) |

---

## 8. 21 dil ve moderasyon — teknik çözüm

**Arayüz**

- Çeviri anahtarları dil başına ayrı JSON dosyasında.
- Cihaz dili `expo-localization` ile okunur.
- Çoğul, tarih ve sayı biçimleri `Intl` ile dilin kurallarına göre.
- RTL için React Native'in yerleşik desteği; dil RTL'ye geçince uygulama yeniden başlatılır.
- Eksik anahtar ve gömülü metin testte yakalanır.

**Gönderi dili ve yazma yetkisi**

- Her gönderide dil kodu (yazarken algılanır, yazar düzeltebilir).
- Dil bazlı yazma anahtarı veritabanında; kapalı dilde yazma reddedilir.
- Bir dil, filtre o dildeki test setini geçmeden açılamaz.
- İlk açılış seçeneği Türkçe, İngilizce, Almanca; diğer diller test geçtikçe açılır. Bu teknik bir geçiştir, kalıcı kısıtlama değildir.

**Çeviri**

- Okuyucunun dili farklıysa çeviri istenir.
- Çeviri Edge Function'da yapılır; servis anahtarı istemcide yok.
- Sonuç `post_translations` tablosunda (gönderi + dil + içerik sürümü) önbellekte.
- Servis hata verirse veya yanıt gecikirse orijinal metin gösterilir.

**Filtre ve kuyruk**

- Yeni içerik kaydedilirken filtreden geçer: geçer / uyarı / inceleme kuyruğu.
- Filtre servisine ulaşılamazsa içerik "inceleniyor" durumunda kuyruğa alınır; silinmez.
- Otomatik filtre tek başına yeterli sayılmaz; şikâyet ve insan moderasyonu sürer.

**Moderasyon**

- Moderatörün çalışma dili(leri) profilinde.
- Şikâyet kuyruğu içeriği bu dile çevirip orijinaliyle yan yana gösterir.

---

## 9. Güvenlik riskleri

| Risk | Önlem |
|---|---|
| QR sayfasından kişisel veri sızması | Yalnızca dört alan; imzalı anahtar; hız sınırı; `noindex` |
| Taraftar numarasıyla hesap avı | Doğrulama sayfası numarayla arama yapmaz, yalnızca imzalı anahtar kabul eder |
| Kart şartının API ile aşılması | Kural RLS ve tetikleyicide |
| Numara veya statünün değiştirilmesi | Güncelleme ve silmeyi reddeden tetikleyici |
| Hesap birleştirmede çift numara | Numara üyeye bağlı, benzersiz kısıt |
| Toplu sahte hesap | Risk bazlı telefon doğrulaması, cihaz/ağ hız sınırı |
| SMS pompalama | SMS isteğine kullanıcı/cihaz/ülke hız sınırı, bot koruması |
| Görselde gizli konum verisi | Yüklemeden önce meta veri temizliği |
| Buluşmada reşit olmayan kullanıcı | 18 yaş beyanı (beyana dayalı), kamuya açık mekân, onaylı organizatör, şikâyet |
| Katılımcı listesinden kişi tespiti | Üç seviyeli görünürlük (RLS) |
| Anonim istatistikten kişi tespiti | Eşik altı şehirler "diğer" altında |
| Paylaşım görselinde özel bilgi | Görsel yalnızca izin verilen alanlardan üretilir |
| Servis anahtarlarının sızması | Çeviri, moderasyon, SMS anahtarları yalnızca Edge Function'da |
| Canlı sohbette spam | Yavaş mod, hız sınırı, susturma |
| Yönetim panelinin ele geçirilmesi | Zorunlu çok faktörlü doğrulama, sunucuda rol kontrolü, işlem kaydı |
| Service role anahtarı | İstemcide ve tarayıcıda hiçbir zaman yok |

---

## 10. Mağaza yayın riskleri

| Risk | Önlem |
|---|---|
| Apple 5.2 — kulüp markasını taklit izlenimi | Yıldızsız/1905'siz logo, bağımsızlık beyanı, mağaza adında ve altyazısında "Galatasaray" kullanılmaması |
| Apple 4.8 — Google ile giriş varsa Apple ile giriş zorunlu | F3.1'de ikisi birlikte |
| Apple 1.2 / Google Play UGC politikası | Şikâyet, engelleme, filtre, moderasyon, iletişim bilgisi |
| Hesap silme zorunluluğu | Var (korunur) |
| 18+ üyelik ve yaş derecelendirmesi | Ürün kararı ile mağaza derecelendirmesi ayrı değerlendirilir; buluşma özelliği ve kullanıcı içeriği beyan edilir |
| Gizlilik etiketleri / veri güvenliği formu | E-posta, profil fotoğrafı, görsel, yaklaşık konum (buluşma), risk durumunda telefon beyan edilir |
| Yapay zekâ ile üretilmiş görseller ve aslan videosu | Kullanım hakları F11.2'de |
| 21 dilde mağaza içeriği | Platformun desteklediği dil kodları; fallback |
| Google Play kişisel hesap kapalı test şartı | F11.9 (12 test kullanıcısı, 14 gün) |

---

## 11. V1.1 → V1.2 değişiklik özeti

- 21 dil listesi ve kodları eklendi; ilk yayında arayüz 21 dilde zorunlu.
- Dört kalıcı statü eklendi; numara, statü ve kart durumu ayrı alanlar oldu.
- Mevcut üye ve rozet geçiş planı eklendi (bölüm 3).
- Telefonla doğrudan giriş V1'den çıktı; telefon yalnızca risk bazlı doğrulama.
- Hesap bağlama kuralları ve tek numara kuralı eklendi.
- Genel üyelik sınırı 18 yaş oldu; kimlik toplanmaz.
- V1 reklamsız; AdMob SDK yok; reklam R1 olarak ayrı sürüme alındı (eski Faz 9 reklam yerine Faz 9 organik büyüme).
- Web için Next.js + Vercel önerisi doğrulama görevine (F1.5) bağlandı.
- Çeviri ve moderasyon servis seçim kriterleri ile servis kesintisi davranışları eklendi.
- Harita sağlayıcı karşılaştırması (F6.0) ve konum izni olmadan kullanım eklendi.
- Forum ana ekranının başlık, filtre ve kart içeriği netleşti (F2.3).
- Kart paylaşımı eklendi (F3.9).
- Yönetim paneli temeli Faz 1'e alındı (F1.6); her fazın kendi panel görevi var; bütünleştirme F8.3.
- Organik büyüme özellikleri geri eklendi (Faz 9).
- Deep link altyapısı Faz 1'e alındı (F1.7).
- Profil fotoğrafı yüklemesi eklendi (F3.10); konu kartları için gerekli.
- QA görevleri F11.4–F11.10 eklendi.
- Katmanlı görsel varlık yapısı eklendi.
- Doğrulama görevleri eklendi: Mac deposu (F0.2), mevcut veri envanteri (F0.3).
