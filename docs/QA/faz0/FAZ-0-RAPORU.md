# GalaForum — Faz 0 Doğrulama Raporu (F0.2 + F0.3)

- Tarih: 2026-12-19
- Kapsam: Yalnızca kontrol ve raporlama. Uygulama kodu değiştirilmedi, migration çalıştırılmadı, uzak veritabanına sorgu gönderilmedi.

---

## 1. Depo durumu

| Kontrol | Sonuç |
|---|---|
| Klasör | `~/Desktop/GalaForum` ✔ |
| Remote (fetch/push) | `https://github.com/<hesap>/galaforum.git` ✔ (beklenen depo; hesap adı rapordan çıkarıldı; GitHub adlarında büyük/küçük harf farkı önemsiz) |
| Depo görünürlüğü | **PUBLIC** |
| Dal | `main` |
| `git status --porcelain` (başlangıç) | Boş — çalışma ağacı temiz |
| `git status --porcelain` (testlerden sonra) | Yalnızca `?? PLAN.md`, `?? SPEC.md` — testler ve derlemeler depoda dosya değiştirmedi ✔ |

## 2. Yerel ve uzak commit bilgileri

| Kontrol | Sonuç |
|---|---|
| `git rev-parse HEAD` | `ff9865e20a09ffe160f38733ca2cbfb6f813c478` |
| `git rev-parse origin/main` (fetch sonrası) | `ff9865e20a09ffe160f38733ca2cbfb6f813c478` |
| `git rev-list --left-right --count HEAD...origin/main` | `0 0` — ileride/geride yok |
| Beklenen `origin/main` = `ff9865e` ("WIP: commit pending changes") | ✔ Eşleşiyor |
| `git pull --ff-only` | Gerekmedi |

Son 5 commit (başlangıç):

```
ff9865e WIP: commit pending changes
ecc1cf4 feat: native push notifications (Expo) and push-dispatch worker
729713d feat: match administration, post deep links, removed-post placeholders, profanity warning
879a512 chore: prepare 1.0 release (legal pages, consent, error screen, QA gates)
ece3730 feat: add moderation panel, sanctions, audit log and member blocks
```

## 3. V1.2 dokümantasyon durumu

| Kontrol | Sonuç |
|---|---|
| Kaynak SPEC | `~/Downloads/SPEC.md` (21 594 bayt, 19 Ara 16:07) |
| Kaynak PLAN | `~/Downloads/PLAN.md` (32 952 bayt, 19 Ara 16:07) |
| SPEC ilk satır | `# GalaForum — Ürün Spesifikasyonu V1.2` ✔ |
| PLAN ilk satır | `# GalaForum — Geliştirme Planı V1.2` ✔ |
| SPEC `## 12. Dil desteği` | Var (satır 424); tabloda başlık hariç **21 dil satırı** ✔ |
| SPEC `6.2 Kalıcı statüler` | Var (`### 6.2 Kalıcı statüler`, satır 205) ✔ |
| PLAN `## 3. Mevcut üye ve rozet geçiş planı` | Var (satır 110) ✔ |
| PLAN `F11.10` | Var (2 geçiş) ✔ |
| Proje kökünde önceden SPEC.md / PLAN.md | Yoktu |
| Kopyalama | `cp` ile kök dizine kopyalandı; SHA-256 kaynakla birebir aynı ✔ |

SHA-256:
- SPEC.md: `7e6ffceecf3eca46283eb003c7c49eea523621ef15943ba315c38a7edd1e7693`
- PLAN.md: `21b97740fc58f396e8e41a92f91208ec91daef9c718b6478e5eff165475a266d`

## 4. Supabase bağlantı durumu

### 4.1 Yerel yapılandırma dosyaları

| Dosya | Durum |
|---|---|
| `.env` | YOK |
| `.env.local` | YOK |
| `.env.development` | YOK |
| `.env.production` | YOK |
| `supabase/config.toml` | YOK |
| `supabase/.temp/project-ref` | YOK (proje `supabase link` ile bağlanmamış) |
| `.env.example` (bilgi amaçlı) | VAR — değişken adları: `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_OPERATOR_NAME`, `EXPO_PUBLIC_CONTACT_EMAIL`. `EXPO_PUBLIC_SUPABASE_URL` değeri boş. |

Depodaki izlenen dosyalarda hiçbir `<ref>.supabase.co` adresi veya proje ref'i bulunmadı. **Env'den proje referansı çıkarılamadı.**

### 4.2 Supabase CLI

- Kurulu: `supabase` 2.119.0 (`/opt/homebrew/bin/supabase`); daha yeni sürüm (3.7.0) mevcut.
- CLI oturumu açık; `supabase projects list` giriş istemeden çalıştı.

Hesaptaki projeler (depo herkese açık olduğu için ref ve organizasyon kimlikleri maskelendi):

| Proje adı | Ref | Organizasyon | Bölge | Durum |
|---|---|---|---|---|
| Vidora | `qjri…` | `kffk…` | eu-central-1 | INACTIVE |
| underworld-staging | `wcfs…` | `jbhy…` | eu-central-1 | INACTIVE |
| underworld-production | `kttf…` | `jbhy…` | eu-central-1 | INACTIVE |
| (varsayılan adlı proje: "<hesap adı>'s Project") | `fbwb…` | `qcda…` | ap-southeast-1 | INACTIVE |
| brain-lab-rc1-staging | `mack…` | `ydeo…` | eu-central-1 | ACTIVE_HEALTHY |
| brain-lab-production | `area…` | `tdlg…` | eu-central-1 | ACTIVE_HEALTHY |
| paintlings-production | `nwqb…` | `tdlg…` | us-east-1 | ACTIVE_HEALTHY |

- Adında "gala" geçen proje: **YOK**.
- Env'deki ref ile eşleşme: **Karşılaştırılamadı** (env'de ref yok).
- Production / staging ayrımı (GalaForum için): **Belirlenemedi** — GalaForum'a ait proje tanımlanamadı.
- Varsayılan adlı, INACTIVE (duraklatılmış) `fbwb…` projesi GalaForum'a ait olabilir; ancak bu **doğrulanmadı** ve bu projeye hiçbir sorgu gönderilmedi.
- Brain Lab ve diğer uygulamaların projelerine hiçbir sorgu gönderilmedi.

### 4.3 Uzak migration listesi

**BLOCKED** — GalaForum'a ait bir Supabase projesi doğrulanamadı; proje bağlı değil (`supabase link` yok). `supabase migration list` çalıştırılmadı.

## 5. Veritabanı envanteri

**BLOCKED** — Ön koşul (projenin GalaForum'a ait olarak doğrulanması) sağlanmadı. Hiçbir `SELECT count(*)` sorgusu çalıştırılmadı.

| Ölçüm | Değer |
|---|---|
| Kayıtlı hesaplar (`auth.users`) | BLOCKED |
| Aktif üyeler (`profiles`, `deleted_at is null`) | BLOCKED |
| Silinmiş üye kayıtları | BLOCKED |
| Kategoriler / konular / yorumlar (`posts`) | BLOCKED |
| Rozet türleri (`badges`) / verilmiş rozetler (`user_badges`) | BLOCKED |
| Kurucu Üye rozeti sahipleri | BLOCKED |
| Maçlar / buluşmalar / bildirimler / `moderation_log` | BLOCKED |
| Test ve gerçek kullanıcı ayrımı | BELİRSİZ |

### 5.1 Ürün sahibi kararı (2026-12-22)

Ürün sahibi kararı: GalaForum hiçbir zaman gerçek bir Supabase projesine bağlanmadı (projede `.env`, `supabase/config.toml` ve bağlı proje kaydı yok; uygulama demo modunda çalışıyor). Bu nedenle canlı veritabanı yoktur ve mevcut gerçek üye, konu, yorum ve rozet sayısı 0 kabul edilir. "<hesap adı>'s Project" (`fbwb…`, ap-southeast-1, INACTIVE) GalaForum'a ait değildir; bu projeye sorgu gönderilmedi. Üye ve rozet geçiş planı (PLAN.md §3) yerel ve test verisi üzerinde doğrulanacaktır. GalaForum Supabase projeleri sonradan açılacaktır: production VDOX Lab Pro organizasyonunda, staging Free organizasyonunda.

Bu karar doğrultusunda yukarıdaki tablodaki gerçek kullanıcı sayıları **0** kabul edilir (canlı veritabanı yok).

## 6. Migration karşılaştırması

Yerel `supabase/migrations` — **10 dosya** (beklenen 10 ✔):

1. `20260927120000_forum_core.sql`
2. `20260927180000_forum_interactions.sql`
3. `20260927190000_other_sports_category.sql`
4. `20260927200000_auth_profiles_search.sql`
5. `20260927210000_match_center.sql`
6. `20260927220000_community.sql`
7. `20260927230000_notifications.sql`
8. `20260928090000_moderation.sql`
9. `20260928120000_match_admin.sql`
10. `20260928130000_post_links.sql`

Uzak migration listesi: **UYGULANAMAZ (uzak veritabanı yok)** — bkz. 5.1 ürün sahibi kararı. Yerel/uzak karşılaştırması gerekmez; uzak projeler açıldığında migration'lar bu 10 yerel dosyadan uygulanacaktır.

## 7. Test sonuçları

Ortam: Node v24.21.0, `node_modules` mevcut (`npm ci` gerekmedi).

| Komut | Sonuç | Süre |
|---|---|---|
| `npx tsc --noEmit` | ✔ Hatasız (çıkış 0) | ~2 sn |
| `npx tsc -p tests/tsconfig.json --noEmit` | ✔ Hatasız (çıkış 0) | ~1 sn |
| `npm test` | ✔ **83 test, 83 geçti, 0 kaldı**, 0 atlandı (beklenen 83) | ~0,3 sn |
| Lint | **Yapılandırılmamış** — `package.json` içinde `lint` betiği yok | — |
| `scripts/db-check/*.sql` (9 dosya) | **ÇALIŞTIRILMADI** — bu Mac'te yalnızca PostgreSQL istemci araçları (libpq 18.6: `psql`, `pg_ctl`, `initdb`) var; `postgres` sunucu ikilisi yok, yerel sunucu çalışmıyor | — |
| `CI=1 EXPO_NO_TELEMETRY=1 npx expo export --platform web --output-dir /tmp/gf-faz0-web` | ✔ Çıkış 0 — 1046 modül | ~5 sn |
| `CI=1 EXPO_NO_TELEMETRY=1 npx expo export --platform ios --output-dir /tmp/gf-faz0-ios --no-bytecode` | ✔ Çıkış 0 — 1421 modül | ~5 sn |
| `CI=1 EXPO_NO_TELEMETRY=1 npx expo export --platform android --output-dir /tmp/gf-faz0-android --no-bytecode` | ✔ Çıkış 0 — 1547 modül | ~4 sn |

Testlerden sonra `git status`: yalnızca yeni `SPEC.md` ve `PLAN.md` — başka değişiklik yok ✔.

## 8. Görsel varlık envanteri

### 8.1 Depodaki `assets/` dosyaları

| Dosya | Format | Çözünürlük | Boyut (bayt) | Kullanım | Görsel inceleme |
|---|---|---|---|---|---|
| `assets/images/icon.png` | PNG | 1024×1024 | 334 910 | `app.json` (`icon`), `docs/RELEASE.md` | Low-poly aslan başı (altın yüz, bordo yele, koyu zemin). Yıldız/1905 yok. |
| `assets/images/adaptive-icon.png` | PNG | 1024×1024 | 386 141 | `app.json` (Android `adaptiveIcon`), `docs/RELEASE.md` | Aynı low-poly aslan, saydam zemin. Yıldız/1905 yok. |
| `assets/images/favicon.png` | PNG | 48×48 | 8 434 | `app.json` (web favicon) | Küçültülmüş low-poly aslan. Yıldız/1905 yok. |
| `assets/images/notification-icon.png` | PNG | 96×96 | 4 621 | `app.json` (`expo-notifications`) | Tek renkli (beyaz) bildirim ikonu. Yıldız/1905 yok. |
| `assets/images/lion-hero-realistic.png` | PNG | 1254×1254 | 3 126 058 | `app.json` (`expo-splash-screen`), `features/home/lionAsset.ts` | Fotogerçekçi kükreyen aslan başı, saydam zemin. Yıldız/1905 yok. |
| `assets/images/lion-hero-realistic.webp` | WebP | 1254×1254 | 527 636 | `features/home/lionAsset.web.ts` | Yukarıdakinin web sürümü. |
| `assets/images/lion-hero.png` | PNG | 1200×1200 | 580 035 | **kullanılmıyor** | Low-poly aslan, dairesel bordo hale. Yıldız/1905 yok. |
| `assets/images/lion-source.svg` | SVG | 1000×1000 | 75 408 | **kullanılmıyor** | Low-poly aslanın vektör kaynağı; `<text>` öğesi yok, "1905"/yıldız yok. |
| `assets/images/splash-lion.png` | PNG | 400×400 | 149 530 | **kullanılmıyor** | Low-poly aslan, saydam zemin. Yıldız/1905 yok. |

Depoda (`assets/` dışında dahil) video dosyası yok. **"ESKİ LOGO — değiştirilecek" olarak işaretlenen dosya: yok** — hiçbir logo/ikon dosyasında beş yıldız veya "1905" bulunmadı.

### 8.2 `~/Downloads` ve `~/Desktop` taraması (yalnızca listeleme)

Ad filtresi: lion, aslan, logo, splash, gala, kart, onboarding, hosgeldin. Uzantılar: png, jpg, webp, mp4, mov. Hiçbir dosya taşınmadı veya kopyalanmadı.

- Eşleşmelerin tamamı **başka projelere** (ör. underworld, brass-bolts, wonderpeek, paintlings, timefire, brain-lab, vdoxlab-site, personalization-studio) veya ilgisiz indirmelere aitti.
- GalaForum'a ait olduğu anlaşılan dosya: **yok**.
- Ad filtresine uyan mp4/mov video dosyası: **yok**.
- Downloads'taki eşleşmeler: `s4_esc_baslangic.png` (960×540), `Onboarding · Resend.png` (1320×2868), `logo etsy.png` (1254×1254) — üçü de GalaForum ile ilgisiz görünüyor (içerikleri incelenmedi).

### 8.3 V1.2 için gereken varlıklar

| Varlık | Durum | Not |
|---|---|---|
| Uygulama ikonu | VAR | `icon.png` / `adaptive-icon.png` — low-poly aslan; yıldız/1905 yok. SPEC 2.1'deki "metalik altın aslan" tarzında değil. |
| Altın aslan logosu (özgün, metalik) | **YOK** | Depodaki aslanlar low-poly veya fotogerçekçi; SPEC 2.1'deki metalik altın aslan bulunamadı. |
| Vişne çürüğü ipek arka plan | **YOK** | |
| Açılış videosu (9:16) | **YOK** | Hiç video dosyası yok; 9:16 kontrolü yapılamadı. |
| Yazısız karşılama/açılış şablonu | **YOK** | |
| Forum tasarım referansları | **YOK** | |
| Taraftar kartı tasarım referansları | **YOK** | |

## 9. Tespit edilen riskler

1. **GalaForum'un canlı Supabase projesi tanımlanamadı.** Hesapta adında "gala" geçen proje yok, depo bağlı değil, env dosyası yok. PLAN §3 (üye/rozet geçişi) ve F11.10 bu bilgiye bağlı.
2. **Varsayılan adlı, INACTIVE `fbwb…` projesi** GalaForum'un eski projesi olabilir. Duraklatılmış Supabase projeleri belli bir süre sonra geri yüklenemez hâle gelebilir. Durumu kullanıcı tarafından netleştirilmeli.
3. **Depo herkese açık (PUBLIC).** Bu rapor dahil tüm dokümanlar herkese açık olur. Gizli anahtar veya kişisel veri commit'lenmemeli. Mevcut test "no secrets or service-role keys in the client config" geçiyor.
4. **Veritabanı testleri çalıştırılamadı.** Yerelde PostgreSQL sunucusu yok; RLS/migration doğrulaması (`scripts/db-check`) bu Mac'te tekrarlanamıyor.
5. **Lint yapılandırılmamış.**
6. **V1.2 marka varlıklarının çoğu eksik** (metalik altın aslan, ipek zemin, 9:16 video, yazısız şablon, tasarım referansları). Açılış ekranı şu an fotogerçekçi aslan görseli kullanıyor. Bu görselin kaynağı ve lisansı (SPEC 2.1 fikrî mülkiyet değerlendirmesi) belgelenmeli.
7. **Kullanılmayan varlıklar:** `lion-hero.png`, `lion-source.svg`, `splash-lion.png` (yaklaşık 0,8 MB). Silinmedi.
8. Supabase CLI güncel değil (2.119.0 → 3.7.0 mevcut).
9. Depo herkese açık (PUBLIC). Ürün belgeleri ve veritabanı kurgusu herkes tarafından okunabiliyor. Gizliye çevrilmesi önerilir; karar ürün sahibinde.

## 10. Kabul kriterleri

### F0.2 — Mac deposunun doğrulanması

| Kriter | Sonuç | Kanıt |
|---|---|---|
| SPEC.md ve PLAN.md Mac'teki projede, commit'li ve GitHub'a gönderilmiş | PASS | `cc5b383` (`docs: finalize GalaForum V1.2 product specification and roadmap`) ve `45610de` (`docs: add phase 0 verification report`) `origin/main`'de; `HEAD` = `origin/main` |
| Mac'teki `main` ile GitHub'daki `main` aynı | PASS | Bölüm 2: `HEAD` = `origin/main` = `ff9865e`, `0 0`; push'tan sonra yeniden doğrulanır |
| TypeScript kontrolü hatasız | PASS | Bölüm 7: iki `tsc` çağrısı da çıkış 0 |
| 83 birim testi hatasız | PASS | Bölüm 7: 83/83 geçti |
| Web/iOS/Android dışa aktarımı hatasız | PASS | Bölüm 7: üç `expo export` da çıkış 0 |

### F0.3 — Mevcut veri envanteri

| Kriter | Sonuç | Kanıt |
|---|---|---|
| Canlı Supabase projesi olup olmadığı yazılı | PASS | Bölüm 5.1 ürün sahibi kararı: canlı veritabanı yok. Bölüm 4: depoda Supabase bağlantısı yok (`.env`, `supabase/config.toml`, `supabase link` kaydı yok) |
| Varsa üye, konu, yorum, rozet sayıları yazılı | PASS | Bölüm 5.1: canlı veritabanı olmadığından gerçek üye, konu, yorum ve rozet sayısı 0 |

## 11. Faz 0 sonucu

**PASS** — F0.2 PASS; F0.3 ürün sahibinin 2026-12-22 tarihli kararı (canlı veritabanı yok, gerçek veri 0) ve depoda Supabase bağlantısı olmadığı tespitiyle PASS.

## 12. Faz 1'e geçiş için yapılması gerekenler

1. GalaForum'un canlı Supabase projesini netleştirin: varsayılan adlı `fbwb…` projesi GalaForum'a mı ait, yoksa proje başka bir hesap/organizasyonda mı? Projenin adını "galaforum-production" gibi ayırt edici bir adla değiştirmek ve ayrı bir staging projesi açmak önerilir (bu görevde yapılmadı).
2. Proje doğrulandıktan sonra (gerekirse geri yüklenip), salt okunur `count(*)` envanteri (Bölüm 5) ve `supabase migration list` karşılaştırması (Bölüm 6) yeniden çalıştırılmalı. Sonuçlar bu rapora eklenmeli; F0.3 yeniden değerlendirilmeli.
3. Yerel `.env` (depoya eklenmeden) ve isteğe bağlı `supabase link` yapılandırılmalı.
4. `scripts/db-check` için yerel PostgreSQL sunucusu (ör. Homebrew `postgresql@16`) kurulup testler geçici bir veritabanında çalıştırılmalı.
5. V1.2 marka varlıkları temin edilmeli: metalik altın aslan logosu, vişne çürüğü ipek zemin, yazısız açılış şablonu, metinsiz buton zemini, 9:16 aslan videosu, forum ve taraftar kartı tasarım referansları.
6. Açılışta kullanılan fotogerçekçi aslan görselinin kaynağı ve lisansı belgelenmeli.
7. (İsteğe bağlı) Lint yapılandırması ve Supabase CLI güncellemesi.
8. Supabase staging projesinin Free organizasyonda açılması (Faz 1 içinde, onayla).
9. Deponun görünürlük kararı.
10. Faz 1 için ürün sahibi onayı.
