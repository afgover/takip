# EVOLUTION.md — Projenin Evrimi

Proje aşamalar halinde ilerler. Aktif aşamanın bölümü sürekli güncellenir;
aşama kapanınca başlığına ✅ ve tarih eklenir, yeni aşama açılır. Verilen her
önemli karar, gerekçesiyle buraya işlenir — "neden böyle yaptık?" sorusunun
cevabı her zaman bu dosyadadır.

---

## Aşama 0 — Yön Değişikliği ✅ (2026-07-30)

**Hedef:** project-taskr'ın mimari yönünü belirlemek.

**Bağlam:** İlk taskr (Expo app + özel backend: JWT auth, offline kuyruk,
paylaşım, deploy) işletme yükü nedeniyle sürdürülemez bulundu; emek ürün yerine
altyapıya gidiyordu.

**Kararlar:**
- **K-001:** Backend işletmek yerine GitHub omurga olarak kullanılacak. Agent her
  şeyi bir hub reposuna kaydeder; kullanıcı uygulaması bu repoyu izler ve görev atar.
- **K-002:** Hub, kod reposu içinde bir klasör değil **ayrı private repo** olacak.
  Gerekçe: GitHub'da klasör bazlı izin yok; uygulamanın token'ı yalnızca hub'a
  scope'lanarak izolasyon sağlanır. Ayrıca hub verisi main'de yaşar, kod
  repolarının branch akışıyla çakışmaz.
- **K-003:** Anlık bildirim (webhook + relay + push) 2. plana alındı; ilk sürüm
  ETag'li polling kullanacak.
- **K-004:** Görevler dosya-başına-görev modeliyle, durum bilgisi klasörle
  (`inbox/active/done`) tutulacak. Gerekçe: çakışmasız eşzamanlı yazma + ucuz
  listeleme.
- **K-005:** Uygulama Flutter ile yazılacak (kullanıcının geçmiş tecrübesi).

**Sonuç:** Yön netleşti; Faz 0 backlog maddeleri (B-001…B-005) tamamlandı.

---

## Aşama 1 — Hub Kurulumu ✅ (2026-07-30)

**Hedef:** Format sözleşmesinin yazılması, hub reposunun açılması ve sözleşmenin
ilk gerçek oturumla test edilmesi.

**Durum:**
- 2026-07-30: `SYSTEM.md` 1.0, `AGENT_PROTOCOL.md`, `BACKLOG.md`, knowledge
  iskeletleri taslak olarak hazırlandı (taskr kod reposunda).
- 2026-07-30: İskelet hub reposuna taşındı, taskr reposundaki ön çalışma klasörü
  kaldırıldı (B-013 ✅, B-014 ✅). Flutter tasarımı
  `artifacts/reference/flutter-app-design.md` olarak kaydedildi.
- 2026-07-30: İsim düzeltmesi — hub yanlışlıkla `takip` reposuna kurulmuştu;
  tüm geçmiş `afgover/taskr_takip`e taşındı (K-007). Bu repo artık tek doğru
  kaynak; `takip` kullanım dışı bırakıldı, kullanıcı silebilir. → L-003
- 2026-07-30: Sözleşme döngü testi tamamlandı (B-016 ✅, görev T-001);
  revizyon ihtiyacı çıkmadı (B-017 ✅). B-015 (uygulama token'ı) kullanıcı
  kararıyla ertelendi — Faz 2 öncesi tamamlanacak.

**Kararlar:**
- ~~**K-006:** Hub reposunun adı `takip`.~~ (Geçersiz: yanlış repo adı; bkz. K-007)
- **K-007:** Hub reposu `afgover/taskr_takip`. Eski taskr reposu salt tarihçe
  olarak kalır; yeni çalışmalar yalnızca hub üzerinden yürür. `takip` reposu
  kullanım dışıdır. (`takip`in rolü K-011/K-012 ile, `taskr` ve `taskr_takip`in
  rolleri K-013 ile değişti.)
- **K-008:** Uygulama hedefi — önce **kişisel kullanım** (store'suz dağıtım);
  ileride **Android + iOS store** yayını. Onboarding'de PAT girişi kişisel
  aşama için yeterli; store aşamasında GitHub App OAuth değerlendirilecek
  (B-061 ile birlikte).
- **K-009:** Kişisel aşamada hedef platform **Android** (APK ile dağıtım).
  iOS, store aşamasıyla birlikte gelecek.
- **K-010:** Görev kategorileri — 5 sabit varsayılan (`gorev, arastirma,
  gelistirme, hata, fikir`) + **kullanıcı tanımlı** serbest değerler. App,
  seçim listesini varsayılanlar + mevcut görevlerde geçen kategorilerden
  türetir; ek kayıt dosyası gerekmez, R-001 değişmez. → Sözleşme 1.1
- **K-011:** Flutter uygulamasının evi, başta oluşturulan `afgover/takip`
  reposu — **çatı (uygulama) repo** olarak yeniden tanımlandı. Yapı:
  `takip` = uygulama kodu, `taskr_takip` = veri hub'ı, `taskr` = salt tarihçe.
  (`taskr_takip` kısmı K-012 ile, `taskr`ın rolü K-013 ile değişti.)
- **K-012:** `takip` projesi **kendi hub'ını barındırır**: tüm hub içeriği
  `takip/hub/` klasörüne taşındı; `takip_takip` gibi ek repo açılmadı,
  `taskr_takip` kullanım dışı bırakıldı (rolü K-013 ile güncellendi:
  taskr'ın hub'ı olacak). Gerekçe (kullanıcı kararı): tek
  proje-tek repo sadeliği. Bedeli bilinçli kabul edildi: uygulama token'ı
  artık kod+veri içeren `takip`e scope'lanır (R-005) ve commit geçmişinde
  uygulama commit'leriyle hub commit'leri karışır (app aktivite akışı §8
  önekleriyle filtreler). **Diğer projeler için işleyiş değişmez:** ayrı
  `<proje>_takip` hub reposu modeli geçerli kalır. → Sözleşme 1.2

---

## Aşama 2 — Uygulama MVP'si ✅ (2026-08-01)

**Hedef:** Flutter iskeleti + todo döngüsü: app'ten eklenen görevin hub'a düşmesi,
agent'ın ele alması, sonucun app'te görünmesi. (Backlog Faz 2–3.)

**Durum:**
- 2026-07-30: Aşama açıldı. İskelet (B-021) `takip` çatı reposuna yazıldı:
  katmanlı mimari (github → hub → features), Riverpod, tema, alt gezinme,
  onboarding + 4 ekran taslağı; frontmatter parser ve slug üretimi çalışır
  durumda, API katmanı TODO(B-023). Aşama 1'in kapanışında B-015 (token)
  ertelenmiş tek madde olarak Faz 2'ye devroldu.
- 2026-07-30: K-012 uygulandı — hub içeriği `takip/hub/` altına taşındı
  (sözleşme 1.2, R-005); `taskr_takip` kullanım dışı. Uygulama sabitleri
  (`lib/core/constants.dart`) `hub/` önekine, onboarding varsayılanı
  `afgover/takip`e güncellendi.
- 2026-07-30: Repo rolleri kullanıcı cevabıyla netleşti (K-013); K-012 teyit
  edildi, `takip/hub/` yapısında değişiklik gerekmedi. Kayıtlar (K-007/K-011/
  K-012 notları, README, flutter-app-design K-011 notu) güncellendi.
  → S-2026-07-30-repo-yapisi-netlestirme
- 2026-07-30: K-013 uygulandı — `taskr_takip`'teki takip hub geçmişi (12
  commit) tree'yi değiştirmeyen merge ile bu reponun tarihçesine bağlandı
  (8ed8134); dosya karşılaştırmasında eksik kayıt çıkmadı. `taskr_takip`,
  README güncellemesiyle taskr projesinin takip hub'ı olarak rezerve edildi
  (eski commit geçmişi orada kopya olarak duruyor; silinmesi kullanıcı
  onayına bırakıldı). Çalışma branch'i `main`'e merge edildi.
  → S-2026-07-30-gecmis-tasima-ve-merge
- 2026-07-30: B-023 tamamlandı — Contents API katmanı, SHA'lı iyimser kilit ve
  hata modeli yazıldı; R-001 hub katmanında yapısal kapıya bağlandı. Proje ilk
  kez derlendi: iskeletteki 2 derleme hatası düzeltildi, `flutter analyze`
  temiz, 27 test geçiyor. → S-2026-07-30-b023-github-istemci, L-005, L-006
- 2026-07-30: B-025 tamamlandı — frontmatter parser sağlamlaştırıldı (CRLF/BOM,
  bozuk YAML'a dayanıklılık, tipli erişim) ve serializer round-trip güvenli hâle
  getirildi (SK-004): app'in yazdığı sözleşme dosyası her durumda geçerli YAML.
  Tema uyumlu `HubMarkdown` altyapısı eklendi; parser artık gerçek hub
  dosyalarına karşı da test ediliyor. 55 test.
  → S-2026-07-30-b025-frontmatter-markdown
- 2026-07-30: B-022 tamamlandı — onboarding token'ı kaydetmeden önce tek GET
  ile doğruluyor; hata mesajları GitHub'ın 404 belirsizliğini dürüstçe
  anlatıyor (L-007). Yazma izni sınanamadığı için B-026 açıldı. 71 test.
  → S-2026-07-30-b022-onboarding
- 2026-07-30: B-024 tamamlandı — ETag doğrulama önbelleği ve tek commit
  isteğine dayanan ön plan yoklaması. Faz 2'nin **agent tarafı bitti**
  (B-021…B-025); açık kalanlar kullanıcıya bağlı B-015/B-020 ile sonradan
  açılan B-026. 87 test. → S-2026-07-30-b024-etag-polling
- 2026-07-30: Faz 3'ün agent tarafı tamamlandı — B-030 (görev ekleme), B-031
  (bekleyenler + detay), B-032 (outbox), B-033 (çakışma). B-034'ün sözleşme
  ayağı bitti (sahte hub üzerinde gerçek ekranlarla tam döngü + gerçek hub'da
  T-002), cihaz ayağı B-015/B-020'ye bağlı olduğu için madde açık.
  128 test. → S-2026-07-30-faz3-todo-dongusu, L-008
- **Aşama 2'nin durumu:** agent tarafında yapılacak iş kalmadı. Uygulama
  uçtan uca çalışır durumda ama henüz hiç gerçek cihazda koşmadı; aşamayı
  kapatmak için B-015 + B-020 + B-034'ün cihaz ayağı gerekiyor.
- 2026-07-30: Faz 5'in agent tarafı tamamlandı — B-050 (hata UX'i: her hata
  için başlık + yapılabilecek şey, her ekranda duran durum şeridi) ve B-051
  (yoklama aralığı, bağlantı düzenleme, önbellek temizleme, onaylı sıfırlama).
  B-046'nın yoklamayla etkileşiminden doğan hata düzeltildi: önbellekten gelen
  commit yanıtı artık "değişmedi" sayılmıyor, yoksa çevrimdışılık hiç
  görünmüyordu. 184 test. → S-2026-07-30-faz5-cilalama
- 2026-07-30: B-026 tamamlandı — yazma izni onboarding'de sınanıyor. Önerilen
  yöntem (`permissions.push`) araştırmada elendi (L-009); yerine yan etkisiz
  yoklama kondu (SK-006). 191 test. → S-2026-07-30-b026-yazma-izni
- **Agent tarafında açık iş kalmadı.** Kalanların hepsi kullanıcıya bağlı:
  B-015 (token), B-020 (SDK + `android/`), B-034'ün cihaz ayağı, B-052 (bir
  haftalık kullanım) ve ona bağlı B-053/B-035.
- 2026-07-30: Çalışma ortamı kapatıldı; devir notu yazıldı
  (`artifacts/reference/kurulum-ve-devir.md`) — Mac'te kurulum adımları, token
  üretimi, ilk gerçek döngü ve yeni oturum için okuma sırası.
  → S-2026-07-30-kapanis-ve-devir
- Sıradaki: kullanıcı adımlarından sonra B-034'ün cihaz koşumu ve B-035;
  ardından Faz 4 (hub tarayıcı) — B-026 de aradan alınabilir.
- 2026-08-01: **Uygulama ilk kez gerçek cihazda çalıştı.** B-020 tamamlandı:
  SDK kurulumu gerekmedi (Flutter 3.35.4 ve Android Studio hazırdı), `android/`
  üretildi (`us.gover.takip`, domain `gover.us`), debug APK derlenip SM F731B'ye
  (Android 16) kuruldu ve crash'siz açıldı. Sürüm sıçraması (3.27.1 → 3.35.4)
  tek bir deprecation'la atlatıldı; `analyze` temiz, 191 test geçiyor. Üretilen
  manifest'te INTERNET izni eksikti — debug'da görünmeyecek, yalnızca release'te
  patlayacak bir tuzak; bulunup giderildi (L-010). B-015 tamamlandı: kullanıcı
  fine-grained token'ı üretip cihaza girdi, uygulama `afgover/takip`'e bağlandı.
  Bu, B-022'nin okuma doğrulamasının ve B-026'nın yazma yoklamasının **gerçek
  GitHub'a karşı** ilk geçişiydi — ikisi de bugüne dek yalnızca taklit hub'da
  sınanmıştı. **Faz 1 ve Faz 2 kapandı.**
  → S-2026-08-01-b020-mac-kurulum, L-010, L-011, SK-007, SK-008
- 2026-08-01: **İlk gerçek görev döngüsü koştu.** Kullanıcı telefondan görev
  ekledi (`task(pending): inbox'a eklendi (app)`, 45cc3a5); dosya sözleşmeye
  uygun geldi. Agent T-003 ID'sini atayıp `inbox → active → done` geçirdi.
  Görevin içeriği gerçek bir istekti — "birden çok repo eklemek için arayüzü
  geliştir" — ve kullanıcının kararıyla aynı oturumda uygulandı (takip@d5c206e).
  219 test, analyze temiz. → S-2026-08-01-b020-mac-kurulum, K-018, L-012, L-013,
  SK-009
- 2026-08-01: **Aşama kapandı.** Kullanıcı T-003'ün sonucunu app'te
  "Tamamlananlar"da gördü; B-034 ve B-035 tamamlandı, **Faz 3 kapandı**. Aşama
  2'nin hedefi ("app'ten eklenen görevin hub'a düşmesi, agent'ın ele alması,
  sonucun app'te görünmesi") gerçek cihaz ve gerçek GitHub üzerinde uçtan uca
  doğrulandı. Aşamanın açılışından beri süren "hiçbir gerçek cihazda hiç
  çalışmadı" eşiği bugün aşıldı.
  Kapanışta release derlemesi cihaza kuruldu ve çalıştığı doğrulandı; ancak
  derleme türü değişikliği uygulamayı kaldırıp yeniden kurduğu için token
  silindi ve yeniden girilmesi gerekti (→ L-014). Bunun bir yan sonucu:
  T-003'ün eski anahtar göçü **cihazda sınanamadı**, yalnız birim testiyle
  doğrulanmış durumda.

**Kararlar:**
- **K-013:** Repo rolleri netleştirildi (kullanıcı cevabı). `taskr` salt
  tarihçe değil, **kendi kendine devam eden ayrı bir projedir**; içindeki
  `project-taskr` branch'i, bugünkü `takip` projesinin ilk versiyonunun
  geliştirildiği yerdi ve oradan bu repoya evrildi. `taskr_takip`, standart
  `<proje>_takip` modeline uygun olarak **orijinal taskr projesinin takip
  hub'ı** olarak kullanılacak — kullanım dışı değil. (İçinde duran
  takip-projesi hub geçmişi, taskr takibi fiilen başlatılırken ele alınacak.)
  `takip` için K-012 teyit edildi: takip dosyaları `takip/hub/`ta kalır,
  `takip_takip` açılmaz; repo tek kullanıcılı olduğundan risk kabul edilebilir
  (kullanıcı kararı). Diğer tüm projelerde `<proje>_takip` modeli geçerlidir.
- **K-017:** **Ayrı bir "pro" versiyon şimdilik yapılmayacak.** Kullanıcı, ekip
  çalışması için backend'li (webhook, doğrudan içerik aktarımı) ikinci bir
  versiyon önerdi; gerçek kullanım testinden sonra gerekirse yeniden gündeme
  gelmek üzere ertelendi. Gerekçeler: (a) light sürüm henüz hiçbir cihazda
  çalışmadı, "yetmiyor" tespitini yapacak veri yok; (b) L-001 — ilk taskr
  backend yükü yüzünden bırakılmıştı; (c) takım çalışmasının gerektirdiğinin
  çoğu GitHub'da zaten var (commit yazarı = kim yaptı, collaborator izinleri,
  K-004 sayesinde çakışmasız eşzamanlı yazma); geriye kalan gerçek boşluk
  **bildirim gecikmesi**. Tercih edilen yol: iki kod tabanı yerine **tek ürün +
  opsiyonel bileşen** — ürün aslında sözleşmedir (SYSTEM.md), app onun
  istemcisidir; B-060 (stateless relay) veri modeline dokunmadan push
  ekleyebilir. **Kararı yeniden açacak kanıtlar:** GitHub hesabı olmayan
  kullanıcılar, düzenli medya eki (Contents API 1 MB sınırı + git'te binary
  maliyeti), saniyeler mertebesinde bildirim ihtiyacı, repo dışı entegrasyon.
  → S-2026-07-30-versiyon-stratejisi, B-064
- **K-018:** Çoklu proje ihtiyacı **ayrı repo** modeliyle karşılanır: her proje
  kendi reposu, kendi `hub/` klasörü, kendi token'ı. Gerekçe: (1) kullanıcının
  isteği açıkça repo düzeyindeydi; (2) izin izolasyonu, B-003'te ayrı repo
  kararının zaten gerekçesiydi — tek repoda `projects/<ad>/` olsaydı bir
  token'ın kapsamı bütün projeler olurdu ve telefon kaybında kayıp büyürdü;
  (3) sözleşmeye (`SYSTEM.md`) hiç dokunulmadı, çünkü hub kökü tanımı zaten
  repo başına. Tek repoda çoklu proje seçeneği (B-063) kapanmadı: ayrı repo
  modeli gerçek kullanımda (B-052) yetersiz kalırsa yeniden açılır.
  → T-003, S-2026-08-01-b020-mac-kurulum

## Aşama 3 — Hub Tarayıcı ✅ (2026-07-30)

**Hedef:** Agent'ın hub'a kaydettiği her şeyin app'te kategoriler halinde
görüntülenmesi. (Backlog Faz 4.)

**Durum:**
- 2026-07-30: Faz 4 tamamlandı (B-040…B-046). Kategori ekranı, oturum ve
  artifact listeleri, bilgi tabanı, yol haritası, aktivite akışı ve kalıcı
  önbellek. 164 test. → S-2026-07-30-faz4-hub-tarayici

**Kararlar:**
- **K-014:** Tarayıcı listeleri **tek özyinelemeli ağaç isteğinden** üretilir
  (Git Trees API), klasör klasör gezilmez. Gerekçe: alternatifte istek sayısı
  kayıt sayısıyla büyürdü; ağaç isteği sabit sayıdadır ve ETag'lendiği için
  değişiklik yokken limitten düşmez. Ağaç kırpılırsa eksik liste gösterilmez,
  hata verilir.
- **K-015:** Aktivite akışında **kod commit'leri ayrı tür** sayılır ve
  varsayılanda gizlenir (K-012'nin öngördüğü filtre). §8 kalıbına uymayan
  mesaj insan diline çevrilmeye çalışılmaz, olduğu gibi gösterilir.
- **K-016:** Önbellek ağ yokken **son bilinen içeriği** gösterir ve bunu
  işaretler; ama sunucudan gelen hata (401/500) önbellekle gizlenmez —
  sorunu saklamak, bayat veri göstermekten daha kötüdür.

## Aşama 4 — Günlük Kullanım ✅ (2026-08-21)

**Hedef:** Sistemi bir hafta gerçek işle kullanmak ve sürtünme noktalarını
uygulamanın kendi kanalından (inbox) toplamak. (Backlog: B-052 → B-053.)
Bu aşama kod yazmakla değil, **kullanmakla** ilerler; çıkacak işler B-053'te
toplanır ve gerekiyorsa Faz 6 maddelerini (B-060…B-064) yeniden sıralar.

**Durum:**
- 2026-08-01: Aşama açıldı. Uygulama release derlemesi olarak cihazda,
  `afgover/takip`'e bağlı ve çoklu repo destekli.
- 2026-08-01: Günlük kullanımın ilk sürtünmesi daha ilk saatte çıktı ve
  giderildi: her kurulumda ve her yeni repoda token girmek zorunda kalmak.
  Üç iş yapıldı — kaldırmayan kurulum scripti (B-054), parolayla şifreli
  bağlantı yedeği (B-055), yeni repoda kayıtlı token'ı yeniden kullanma
  (B-056). Ölçüm önemliydi: `flutter install`'ın kaldırması yapısal
  sanılmıştı, kaynağa bakılıp cihazda üç senaryo denenince bunun aracın hata
  yolu olduğu görüldü ve L-014 düzeltildi (L-016). 236 test.
- 2026-08-03: Günün tamamı gerçek kullanımdan çıkan sürtünmelerle geçti ve
  sözleşme dört sürüm ilerledi (1.8 → 1.11). Üç şey kalıcı olarak değişti:
  **not, görev değil** (`notes/`, 1.9 — kullanıcının kendine aldığı not agent'ın
  iş kuyruğuna düşüyordu), **güvenlik geçmişi tek yerde** (`SECURITY.md`, 1.10)
  ve **commit önekleri eksiksiz** (1.11 — `note:`/`security:` tanımsız olduğu
  için kullanıcının kendi notu aktivite akışında "kod" görünüyordu).
  Aynı gün üç hata da kaynağında çözüldü: işaretin satır akışını bozması
  (L-032, algoritma değişti), çapraz repo görev detayı (L-031) ve aktif olmayan
  repodaki değişikliğin hiç görünmemesi (L-034). Son ikisi aynı kalıbın iki
  yüzü: bir yeteneği çok kaynaklı yaparken zincirin **tamamını** saymamak.
  Ayrıca agent kurulum talimatı geçmişi olan projeleri de kapsayacak şekilde
  yenilendi, MIT lisansı ve yeni README eklendi, açık kaynak/store kararı
  ayrıştırıldı (K-032). 349 test.
- 2026-08-04: Gün ikiye bölündü. **Sabah — açık güvenlik işleri kapandı.**
  Bağımlılık/zafiyet taraması ilk kez koşuldu (SEC-008): 68 paket OSV'ye
  soruldu, bilinen zafiyet yok; "0 bulgu"yu yazmadan önce sorgunun çalıştığı
  bir kontrol grubuyla doğrulandı (L-035 — doğrulanmamış boş sonuç, olmayan
  bir güvence verir). Sır taraması çalışma ağacı **ve** git geçmişinin
  tamamında temiz çıktı. Tarama iki yeni bulgu üretti: Android otomatik
  yedeklemesi cihazdaki şifresiz hub kopyasını buluta taşıyor (SEC-009) ve
  release derlemesi debug anahtarıyla imzalanıyor (SEC-010 — B-097'nin APK
  adımının ön koşulu). Token kapsamı denetimi eklendi (SEC-006 kapandı):
  kapsam, erişim doğrulamasının **aynı yanıtından** okunuyor, fazladan istek
  yok (SK-011); yorum B-026'daki gibi tek yönlü ve uyarı engellemiyor —
  çalışan bir token'ı reddetmek uygulamayı kullanılamaz hâle getirirdi.
  Kapanmayan kısım dürüstçe ayrıldı (SEC-012) ve ölçümü kullanıcıya soruldu
  (T-006, `waiting/`).
  **Öğleden sonra — kullanımdan gelen iki istek, sözleşme 1.12.** İkisi de
  aynı boşluğun iki yüzüydü: sistem kullanıcıya **soru soramıyordu** ve
  kullanıcı bir yeri **sonra bulmak üzere** işaretleyemiyordu.
  (a) Seçenekli bekleme (T-007/B-104): `waiting/` görevi artık `options`
  taşıyabiliyor; kullanıcı seçiyor, yanına açıklama yazabiliyor, cevap
  `waiting-answer` olarak inbox'a düşüyor. Kural: bir görev = bir soru.
  (b) Yer imi (T-008/B-105): dördüncü işaret (mavi) ve ilk defa **göreve
  dönüşmeyen** bir işaret (R-007); bütün repolardaki işaretler Tarayıcı →
  İşaretler altında tek listede toplanıyor, dokununca kaydın kendi reposundaki
  belge açılıyor. Yer imi ancak sonradan bulunabiliyorsa bir işe yarar.
  Uygulama sırasında sessiz bir veri kaybı yakalandı: dalın koşulu genişleyince
  gövdesinin yazılmamış varsayımı yanlışa döndü ve yer imine yazılan not
  kaydedilmiyordu (L-036). 397 test.
- 2026-08-04 (akşam): Uygulama cihaza kuruldu ve **kullanımın ilk saatinde**
  1.12'nin bir kararı geri alındı: işaretler listesi bütün repoları
  birleştiriyordu, aktif repoya bağlandı (sözleşme 1.13, B-106, K-034).
  Döngünün kendisi kayda değer — özellik sabah yazıldı, akşam cihazda denendi,
  aynı gün düzeltildi ve düzeltme sözleşmeye işlendi. Aşama 4'ün hedefi
  (B-052: kullanımdan gelen sürtünmeyi toplamak) tam olarak bu. 399 test.
- 2026-08-05/06: Güvenlik katmanı tamamlandı ve sistem **çoklu kullanıcıya**
  hazırlandı. SEC-009 (bulut yedeklemesi) ve SEC-011 (tarama tekrarı) kapandı;
  tarama artık `tool/scan.sh` + Dependabot ile iki katmanlı ve tetikleyicisi
  hub'ın kendi kaydının yaşı (K-035). SEC-012'nin bilinmeyeni ölçüldü.
  Ardından sözleşme 1.15 ile kimlik geldi (`author`/`for`/`assignee`,
  `notes/<login>/`) ve ID çakışmaları görünür kılındı (K-036). 418 test.
  → S-2026-08-01-token-kaliciligi, K-019, R-006, L-015, L-016
- 2026-08-01: **Sisteme ikinci proje ekleme yolu açıldı.** Yeni proje ekleme
  prosedürü kalıcı belge oldu (`artifacts/reference/proje-ekleme.md`) ve bunu
  yazarken sözleşmeyle uygulama arasında bir çelişki bulundu: sözleşme "hub
  kökü `<proje>_takip` reposunun kökü" diyordu, uygulama `hub/` klasörünü
  sabit arıyordu — o hâliyle ikinci bir repo hiç eklenemezdi. Sözleşme 1.3'e
  güncellendi (K-020). Ayrıca Project Taskr arşive kaldırıldığı için oradaki
  35 belge takip hub'ına referans arşiv olarak taşındı (K-021); arşivde
  bulunmayan şey de kayda geçti: Project Taskr'ın yönettiği projelerin
  (CoPilot, Financer, Sarraf, DataSources) verisi repoda değil, uygulamanın
  veritabanındaydı. 247 test.
  → S-2026-08-01-proje-ekleme-ve-arsiv, K-020, K-021
- 2026-08-01: **Görev mekanizmasının eksik yönü kapatıldı.** Kullanıcının
  "agent'ın benden beklediği işler bekleyenlerde görünüyor mu?" sorusu
  ölçüldü: görünmüyordu. `inbox` ve `active`'in ikisi de "agent ele alacak"
  demekti; agent→user işleri yalnız `BACKLOG.md`'de `(user)` etiketiyle
  duruyordu (50 maddenin 2'si) ve uygulamada hiçbir yerde yoktu. Sözleşme
  1.4 ile `tasks/waiting/` eklendi (K-022), uygulama bu klasörü de okuyor ve
  "Yaptım" düğmesi kapatma yolunu sohbetten çıkarıyor. 258 test.
  → S-2026-08-01-bekleyen-isler, K-022, L-018

- 2026-08-02: **Kayıt sistemi iki yönden genişledi.** (a) Bekleyenler artık
  bütün repoların işlerini tek listede gösteriyor; repo/öncelik/kategori
  filtresi ve satır etiketleri eklendi (B-067, B-068). Bu, yerel kopya (B-057)
  sayesinde mümkün oldu — etiketler dosya indirilmeden bilinemezdi. (b) Herhangi
  bir belgede metin seçip **görev/yorum/düzeltme/tartışma** kaydı oluşturulabiliyor;
  işaret (sarı/kırmızı) kayıttan türüyor, ayrıca saklanmıyor (B-069, K-023).
  Ayrıca sözleşmenin ana kopyası tanımlandı ve geriden gelen hub'lar hem agent
  hem uygulama tarafından yakalanıyor (B-070, K-024, L-020). Sözleşme 1.5.
  284 test. → S-2026-08-02-secim-filtre-sozlesme
- 2026-08-08: **Dil, hub'ın özelliği oldu ve girişi açıldı.** Sözleşme
  1.19 kendi 1.18 kuralımı tersine çevirdi (K-037); ardından B-118 mekanizmanın
  girişini kırdı (K-038): kurulum talimatına §0, protokole madde 0, iki giriş
  belgesinin İngilizcesi. Sözleşme ve protokolün İngilizcesi hâlâ açık (B-116)
  ve bu, İngilizce belgelerin içinde **açıkça yazılı** — eksiği yumuşatmak
  İngilizce bir hub'ı tam sanmaya yol açardı. `B-097` (repoyu public yapmak)
  buna bağlı bekliyor.
  Kapanışta bir de yapısal boşluk çıktı: dokuz gündür açık duran bir oturum
  (L-042, sözleşme 1.20). Aşamanın kendi dersi de bu — sistemi kullanmak,
  yalnız kullanınca görünen şeyleri gösteriyor.

- 2026-08-08: **Yöntem iki dilde tam** (B-115, B-116; sözleşme 1.21). Arayüz,
  sözleşme ve protokol İngilizce'ye açıldı; hub dili artık yalnız okunan değil,
  **yazılan** tarafta da işliyor. Taşırken arayüz metni ile hub verisi
  arasındaki sınır netleşti (K-039) ve iki sessiz kusur çıktı: `waiting`
  bildirimleri hub diline hiç bakmıyordu, 25 çeviri anahtarı da tanımlıydı ama
  kullanılmıyordu (L-043). İkisi de artık ölçülüyor.
  `B-097` (repoyu public yapmak) böylece **açıldı** — tek kalan ön koşuldu.

- 2026-08-11: **Telefondan açılan dört görev** (T-012…T-015; sözleşme 1.22).
  Aşamanın hedefi tam olarak buydu — sistemi kullanmak, yalnız kullanınca
  görünen şeyleri çıkardı: çevrimdışı okuma yolunun eksikliği, sıralamanın
  yokluğu, "yaptım" demenin yanına bir şey ekleyememek. Üçü de sohbette değil
  **uygulamanın kendi kanalından** geldi (B-053'ün ölçtüğü şey).
  Sözleşmeye §13 (geçici maddeler) eklendi: yöntemin kendisi yaşlandıkça,
  yalnız eski hub'ları ilgilendiren kuralların kalıcı kurallardan ayrı
  durması gerekiyor.

- 2026-08-12: **Çoklu-hub mekanizması ilk gerçek sınavını verdi.** Uygulamanın
  kuyruğu üç bekleyen-görev bildirimini yanlış hub'a (financer) düşürdü; iki
  agent'ın raporu üzerine kök neden bu repoda bulundu — `outbox.add` damgalı
  taslağın damgasını eziyordu (B-126, L-045) — ve sözleşme 1.24 bildirime
  kimlik kazandırdı (`- **Repo:**` satırı + doğrulama kuralı, B-127).
  Değerlendirme: doktrin katmanı hasarı önledi (yabancı kayda dokunmama,
  dosya adıyla doğrulama, §10 yükseltme yolu üç hub'da da işledi); yapısal
  boşluğu bu sürüm kapattı. Düzeltme cihaza kuruldu.
- 2026-08-13: **Repo public oldu ve yöntem kendi izini tutmaya başladı.**
  Üç iş bir arada: (1) [T-011](tasks/done/2026-08-13-repoyu-public-yap.md)
  kapandı — repo public, §10 zinciri ölçülerek doğrulandı (aynı `curl` oturum
  açılışında 404 dönüyordu), sonuçları [SEC-013](SECURITY.md#SEC-013)'e,
  devreye giren kısıt [R-008](knowledge/rules.md#R-008)'e yazıldı.
  (2) **Sözleşme 1.25:** görev ağacı ([`PLAN.md`](PLAN.md), §14) ve belgeler
  arası bağlantı (§15) — ikisi de uygulama tarafıyla birlikte
  ([B-128](BACKLOG.md#B-128), [B-129](BACKLOG.md#B-129)). Bu, R-008'in ilk
  sınavıydı ve ikisi de eklemeli çıktı; eski hub'lar dokunulmadan geçerli.
  Yol boyunca [L-046](knowledge/lessons.md#L-046): `onTapLink` aylardır
  bağlıydı ama hiçbir ekran uygulamıyordu — yarım uzantı noktası "destekleniyor"
  gibi görünüyor. (3) [B-130](BACKLOG.md#B-130): süitin iki entegrasyon testi
  10 dakika zaman aşımına düşüyordu; kırığın bu oturumdan gelmediği **ölçüldü**
  (oturum öncesi commit ayrı worktree'de koşuldu) ve kök neden
  [L-047](knowledge/lessons.md#L-047) olarak yazıldı. 533 test, süre 20+
  dakikadan 26 saniyeye indi. Yapı cihaza kuruldu.
- 2026-08-15: **Kapsam iki kez daraltıldı, sonra aşamanın kendi hedefi
  karşılandı.** (1) Görev kapsamı: Bekleyenler bütün repoları birleştiriyor,
  Ekle ekranı hedefini başka bir ekranın durumundan alıyordu; ikisi tek tek
  doğruydu ama yan yana gelince okuma kapsamı ile yazma kapsamı ayrıldı
  ([B-131](BACKLOG.md#B-131), [B-132](BACKLOG.md#B-132),
  [L-048](knowledge/lessons.md#L-048)). (2) **Token kapsamı**
  ([B-103](BACKLOG.md#B-103)): [SEC-012](SECURITY.md#SEC-012) 11 gün açık
  kalmıştı çünkü sorusunun cevabı yoktu — "All repositories" modu ölçülemez.
  Soru değiştirilerek çözüldü: token'ın *nasıl üretildiği* değil, **fazla
  erişimi** ölçülüyor (N = gördüğü repo, K = bağlı hub; `N > K` → uyarı).
  Eşiğin uygulamanın kendi ihtiyacından türemesi, maddedeki iki itirazı da
  ortadan kaldırdı. Kalan sınır kapatılmadı ama **yazıldı**.
  (3) [B-052](BACKLOG.md#B-052) ve [B-053](BACKLOG.md#B-053) **ölçülerek**
  kapandı: içerikleri çoktan yaşanmıştı, açık kalmalarının sebebi bitiş
  koşulunun hiç yazılmamış olmasıydı — ve arkalarında iki karar (B-063, B-064)
  beklemede duruyordu ([L-049](knowledge/lessons.md#L-049)). İkisi de ölçüldü,
  tetikleyicileri oluşmadığı için kapanmadı. 575 test.

- 2026-08-21: **Aşama kapandı** (kullanıcı kararı,
  [T-017](tasks/done/2026-08-15-asama-4-kapanisi.md)). Kapanmadan önceki altı
  gün, aşamanın kendi mekanizmasının hâlâ çalıştığını gösterdi: üç madde doğup
  kapandı ([B-133](BACKLOG.md#B-133), [B-134](BACKLOG.md#B-134),
  [B-135](BACKLOG.md#B-135)) ve **B-135 uygulamanın kendi inbox'ından geldi** —
  yani "sürtünmeyi uygulamanın kanalından topla" hedefi, hedefin karşılandığı
  ilan edildikten sonra bile iş üretiyordu. Aşamanın kapanma gerekçesi bu
  yüzden "kullanım bitti" değil: **kullanım artık aşama değil, zemin**. Sürtünme
  akmaya devam ediyor ve bundan sonra Aşama 5'in işi olarak kapanıyor.

> **Aşama, hedefi karşılandıktan 6 gün sonra kapatıldı.** Gecikme kasıtlıydı:
> yeni aşamanın hedefini agent kendiliğinden uyduramaz, o bir yön kararıdır ve
> kapanma koşulu olmayan bir hedef yazmak [L-049](knowledge/lessons.md#L-049)'un
> hatasını aşama seviyesinde tekrarlamak olurdu. Karar
> [T-017](tasks/done/2026-08-15-asama-4-kapanisi.md) olarak `waiting/`e kondu ve
> orada bekledi.

**Kararlar:**
- **K-019:** Kolaylık için token'ın korumasız bir dizeye çevrilmesine izin
  verilmez. Çok repolu kurulumda veri kaybı sonrası token'ları tek tek yeniden
  girmek sistemi kullanılamaz kılıyordu; çözüm olarak yedekleme eklendi ama
  **yalnızca parolayla şifreli** biçimde (kullanıcı seçimi). Düz metin dışa
  aktarma, kullanıcı isteseydi bile eklenmeyecek: yedek metni token'ların
  kendisidir, panoya düşen bir dize repolara yazma yetkisinin kendisi olurdu.
  Şifreleme elle yazılmaz, denenmiş bir kütüphaneden gelir. Koşullar R-006'da.
  → B-055, S-2026-08-01-token-kaliciligi
- **K-020:** **Hub kökü her repoda `hub/` klasörüdür** — istisnasız. Sözleşme
  1.2 "diğer projeler için hub, `<proje>_takip` reposunun köküdür" diyordu;
  ikinci proje eklenirken bunun uygulamayla çeliştiği görüldü: app hub kökünü
  `hub/` diye **sabit** tutuyor (`Hub.basePath`) ve bağlantı başına
  ayarlanamıyor, dolayısıyla kök yerleşimli bir repo onboarding'de
  reddedilirdi. İki çıkış vardı — sözleşmeyi uygulamaya uydurmak ya da
  uygulamaya bağlantı başına `basePath` eklemek. Birincisi seçildi (kullanıcı
  kararı): tek kural her repoda geçerli olur, app hiç değişmez ve "yalnız
  `hub/tasks/inbox`'a yazar" garantisi derleme zamanı sabiti olarak kalır.
  Bedeli, yalnız hub verisi içeren bir repoda bir seviye fazladan klasör.
  → Sözleşme 1.3, `artifacts/reference/proje-ekleme.md`
- **K-021:** Arşive kaldırılan bir projenin belgeleri, o proje için ayrı hub
  reposu açılmadan **takip hub'ında referans arşiv** olarak tutulur
  (`artifacts/reference/<proje>/`). Project Taskr'da uygulandı: proje arşive
  kaldırıldığı için `project_taskr_takip` açılmadı, 35 belge kaynak yolları
  belirtilerek olduğu gibi taşındı. Gerekçe: ölü bir proje için ayrı repo +
  token + bağlantı bakımı, salt okunur tarihçe karşılığında fazla yük. Proje
  yeniden canlanırsa belgeler kendi `<proje>_takip` hub'ına taşınır.
  → `artifacts/reference/project-taskr/arsiv-dizini.md`
- **K-022:** Görev akışı **iki yönlü** modellenir: `tasks/waiting/`,
  agent'ın kullanıcıdan somut bir şey beklediği durumdur. Alternatifler
  elendi — (a) frontmatter alanı (`waiting_on: user`): durumun bir kısmı
  klasörde bir kısmı alanda olurdu, "durum = klasör" (K-004) bozulurdu ve
  listeler dosya indirmeden çizilemezdi; (b) yalnız `BACKLOG.md`'nin `(user)`
  maddelerini yüzeye çıkarmak: backlog yol haritası ölçeğinde, günlük
  "token üret" işiyle karışırdı. Ölçek ayrımı korundu: kısa vadeli somut
  işler `waiting/`, yol haritası işleri backlog.
  **R-001 gevşetilmedi:** kullanıcı işi bitirince app dosyayı taşımaz,
  inbox'a bildirim görevi yazar; taşımayı agent yapar. App'in yazma alanı
  tek klasör kalır ve bu garanti derleme zamanı sabitidir.
  → Sözleşme 1.4, B-065, L-018
- **K-023:** Belgeden seçilerek üretilen kayıtlar **normal görevdir**; ayrı
  bir dosya türü veya klasör açılmadı. R-001 korunuyor (app yalnız `inbox/`a
  yazar) ve agent bunları zaten bildiği döngüde ele alıyor. Ayırt edici olan
  `category` (gorev/yorum/duzeltme/tartisma) ve üç bağlam alanı
  (`source`/`quote`/`mark`).
  **İşaret ayrıca saklanmıyor, kayıttan türüyor.** Alternatif — işareti
  cihazda ya da ayrı bir dosyada tutmak — işaret ile kaydın ayrışmasına açıktı:
  kayıt kapanır işaret kalır, ya da cihaz değişir işaret gider. Türetilmiş
  olduğu için böyle bir tutarsızlık **mümkün değil**. Bedeli: alıntı belgede
  bulunamazsa işaret çizilmez; bu kabul edildi çünkü belge değişmesi normal ve
  kayıt yine geçerli kalıyor. → Sözleşme 1.5, B-069
- **K-024:** Sözleşmenin **ana kopyası** `afgover/takip`'tedir; diğer hub'lar
  ondan türer. Bayatlama kaçınılmaz olduğu için **fark edilmesi** iki yerden
  garantiye alındı: agent her oturum açılışında sürümü karşılaştırıp
  güncelliyor, uygulama da geride kalan repoyu Ayarlar → Repolar'da
  işaretliyor. Tek yere bırakılsaydı — yalnız agent'a — atlandığında kimse
  görmezdi; `financer_takip` tam olarak böyle 1.3'te kalmıştı (L-020).
  Sözleşme yalnız ana kopyada değiştirilir. → Sözleşme 1.5 §10, B-070
- **K-025:** Bir projede doğan iyi bir sözleşme kuralı **ana kopyaya taşınır**,
  o projede bırakılmaz. `financer_takip`'in agent'ı `reconstructed` alanını
  kendi kopyasına eklemişti (bağlam sıkıştırması yüzünden geriye dönük yazılan
  oturumu dürüstçe işaretlemek için). Kural iyiydi; ana kopyaya alınıp sürüm
  1.6'ya çıkarıldı, sonra o hub güncellendi — yani yerel ekleme kaybolmadı,
  herkese yayıldı. Alternatif (körü körüne üzerine yazmak) kuralı sessizce
  silerdi. Bu olay §10'daki sürüm kontrolünün eksiğini de gösterdi: iki hub
  aynı numarayı farklı değişikliklerle almıştı (L-022).
  → Sözleşme 1.6, B-072
- **K-026:** App, **kendi yazdığı ve hâlâ `inbox/`ta duran** bir kaydı
  silebilir (sözleşme 1.7). R-001 gevşemedi: app'in dokunduğu tek klasör hâlâ
  `inbox/` ve silme yol değil dosya adı alıyor, yani başka klasöre uzanması
  yapısal olarak mümkün değil. Agent kaydı `active/`e almışsa dosya orada
  değildir ve silme çalışmaz — ele alınmış bir işi sessizce yok etmek agent'ın
  çalışmasını çöpe atardı. Gerekçe: kullanıcı yanlışlıkla koyduğu bir işareti
  geri alabilmeli; bunun için agent'a görev açmak, tek dokunuşluk bir hatayı
  iki tarafın işine çevirirdi. → B-082
- **K-027:** İşaretler artık `MarkdownElementBuilder`'ın döndürdüğü
  `Text.rich` ile çiziliyor; `flutter_markdown` `Text` türündeki satır içi
  çocukları komşu metinle tek bir `RichText`e kaynattığı için işaret, metin
  akışının doğal parçası oluyor. Üç turdur çözülemeyen "alt satıra kayma"
  sorununun kalıcı cevabı bu. Alternatifler (paragrafı blok çiziciyle baştan
  çizmek, stil sözlüğüne özel etiket eklemek) paket tarafından kapalı; ikisi
  de denenip ölçümle elendi. → L-032, B-086
- **K-028:** Çok kaynaklı bir liste, listeden **açılan yolları** da çok
  kaynaklı yapmayı zorunlu kılıyor. Bekleyenler tüm repoları birleştirdiğinde
  detay okuma hâlâ aktif repoya bakıyordu ve başka repodaki görev "bulunamadı"
  diyordu. Artık kayıtla birlikte taşınan `repoSlug`, okuma/yazma/silmenin
  hepsinde hedefi belirliyor. → L-031, B-085
- **K-029:** Not, görev değildir (sözleşme 1.9, §11). Kullanıcı bir belgede
  metin seçip kendine not aldığında bu kayıt `notes/`a gidiyor; agent'ın iş
  kuyruğuna girmiyor. Önceki hâlde tek yazma alanı `tasks/inbox/` olduğu için
  kullanıcının kendine yazdığı her satır otomatik olarak agent'a iş oluyordu ve
  Bekleyenler'de görünüyordu — kullanıcının bildirdiği sorun buydu.
  R-001'in **özü korunarak** genişletildi: alan hâlâ kapalı bir küme
  (`HubFolder` enum'u) ve app yol değil dosya adı veriyor, yani üçüncü bir
  klasöre yazması tip düzeyinde imkânsız.
  Sarı işaret ve kırmızı çizgi bilinçli olarak **göreve gitmeye devam ediyor**:
  onlar agent'a sinyaldir ("buraya bak", "burası yanlış"). Ayrımı kullanıcının
  niyeti belirliyor, işaretin rengi değil. → B-088
- **K-030:** Güvenlik geçmişi tek bir canlı dosyada tutuluyor (`SECURITY.md`,
  sözleşme 1.10 §12): taramalar, alınan önlemler, bilinen açıklar ve yapılacak
  güvenlik işleri ID'li kayıtlar hâlinde. Gerekçe: bu bilgi şimdiye kadar
  oturum kayıtlarına ve `knowledge/rules.md`'ye dağılmıştı ve "bu konuda ne
  yapmıştık" sorusunun tek bir cevabı yoktu. Biçim `knowledge/` ile bilinçli
  olarak ortak — ayrı bir çözümleyici yazmak aynı fikrin iki yerde
  ayrışmasına yol açardı; nitekim ilk denemede kopyalanan regex bozuktu.
  Uygulamada Tarayıcı → Security altında, açık kayıtlar üstte listeleniyor.
  Tarayıcıdaki "Bekleyen görevler" kutusu kaldırıldı: alt menüde kendi sekmesi
  var ve aynı ekrana iki kapı, ikisinden birinin bayat kalmasına yol açıyor.
  → B-090
- **K-031:** Yeni bir kayıt türü eklenirken commit öneki de sözleşme §8'e
  yazılır. `notes/` (1.9) ve `SECURITY.md` (1.10) eklenirken bu atlanmıştı;
  sonuç, kullanıcının kendi notunun aktivite akışında "kod commit'i" olarak
  görünmesiydi — sessiz, çünkü hiçbir şey hata vermiyor, yalnız yanlış
  etiketleniyor. 1.11'de `note:` ve `security:` önekleri sözleşmeye ve
  uygulamanın ayrıştırıcısına eklendi. Test artık öneki **sözleşme dosyasından
  okuyup** uygulamanın tanıdığını doğruluyor, yani listeyi elle senkron tutmak
  gerekmiyor. → B-093
- **K-032:** Açık kaynak ve store dağıtımı **ayrı kararlar** olarak ele alındı;
  aynı kefeye konmaları yanlış olurdu çünkü maliyet profilleri temelden farklı.
  Repoyu açmak tek seferliktir ve kimse ilgilenmezse sürekli bir yükü yoktur.
  Store ise **tekrar eden bir taahhüt**: Google'ın yıllık hedef SDK yükseltmesi
  yapılmazsa uygulama listeden gizlenir, Apple periyodik yeniden derleme ve her
  güncellemede inceleme ister, gizlilik politikası güncel tutulmalıdır. Bakımsız
  bir store uygulaması durmaz, **çürür ve kaldırılır** — "koyup unutmak"
  seçeneği yok.
  Beklenen kazanç da ayrıştırıldı. Asıl varlık uygulama değil, **yöntem**:
  sözleşme + protokol + kurulum talimatı, hiçbir şey kurmadan benimsenebiliyor.
  Açık kaynağın somut getirisi bu yöntemin yayılması ve reponun yargı kanıtı
  olması (31 oturum kaydı, 34 numaralı ders, kendi açıklarını dürüstçe listeleyen
  güvenlik logu). Store'un bu getiriye katkısı yok denecek kadar az; karşılığında
  getireceği kullanıcı da bugünkü hâliyle (Türkçe tek dil, PAT ile onboarding)
  onlarca mertebesinde.
  Gelir beklenmiyor: ücretsiz + backend yok + MIT. MIT ayrıca üçüncü birinin
  aynı uygulamayı kendi adıyla yayımlamasına izin verir; bilinerek kabul edildi.
  **Bu projeye özel bedel:** §10 zinciri bu reponun raw adresini işaret ettiği
  için benimsenme, sözleşmede hızlı iterasyon özgürlüğünü bitirir — bugün bir
  günde 1.8→1.11 yapıldı, bu esneklik bugünkü en büyük avantaj.
  **Karar:** sıra bozulmayacak — önce repo + yöntemi anlatan yazı + GitHub
  Releases'ta APK; store yalnız **gerçek talep** gelirse ve ancak B-061 (GitHub
  App/OAuth) ile SEC-006 kapandıktan sonra. Talep gelmezse hiçbir şey kaybedilmiş
  olmaz. → B-097

- **K-033:** Sözleşme 1.12 iki eksiği kapattı ve ikisi de aynı boşluğun
  yüzleriydi: sistem kullanıcıya **soru soramıyordu** ve kullanıcı bir yeri
  **sonra bulmak üzere** işaretleyemiyordu.
  **(a) Seçenekli bekleme.** 1.4'ten beri `waiting/` vardı ama kullanıcının tek
  cevabı "Yaptım"dı; bir *karar* sorulduğunda karşılığı yoktu ve cevap
  sohbette kalıyordu — yani `waiting/`in var oluş sebebine (sohbet kapanır,
  kayıt kalır) aykırı bir yerde birikiyordu. Agent artık `options` yazıyor,
  kullanıcı seçiyor. Seçimin yanında **her zaman** isteğe bağlı açıklama var:
  seçenek listesi cevabı makinece okunur kılar, serbest metin listede olmayan
  durumu söyler; biri diğerinin yerine geçmez. Seçenek yoksa 1.11 davranışı
  aynen sürüyor — eski görevler bozulmadı. "Bir görev = bir soru" kuralı
  bilinçli: aynı dosyaya ikinci cevap, agent'ın kuyruğunda hangisinin geçerli
  olduğu belirsiz iki kayıt bırakırdı.
  **(b) Yer imi.** Dördüncü işaret (mavi) ve ilk defa **göreve dönüşmeyen** bir
  işaret (R-007). B-099'da ayrımı notun varlığı yapıyordu (notsuz → not, notlu
  → görev); yer iminde niyet zaten adında, o yüzden notlu olsa bile `notes/`a
  gidiyor. Asıl iş işaretin kendisi değil **listesi**: bütün repolardaki
  işaretler tek yerde toplanmadan yer imi işe yaramaz — "burayı sonra bulayım"
  ancak sonradan bulunabiliyorsa bir anlam taşır. Liste çok kaynaklı olduğu
  için açılan yol da çok kaynaklı yapıldı (`docContentForProvider`); L-031 ve
  L-034'ün üçüncü tekrarı, bu sefer baştan doğru kuruldu. → B-104, B-105
- **K-034:** Bir listenin kapsamı, listedeki **kaydın ne işe yaradığına** göre
  seçilir; "birleştirebiliyoruz" bir gerekçe değildir. İşaretler listesi 1.12'de
  bütün repoları birleştiriyordu ve aynı gün, ilk kullanımda ters teptiği
  görüldü: işaret bir belgedeki **yeri** hatırlatır, belge de bir projeye aittir
  — hepsi tek listede olunca ekran bağlam yığınına dönüyor. 1.13'te liste aktif
  repoya bağlandı (K-028'in çoklu-repo yönünü tersine çeviren değil,
  **tamamlayan** bir karar: teknik olarak birleştirebilmek, birleştirmenin doğru
  olduğu anlamına gelmiyordu).
  Ayrım şu soruyla yapılıyor: kayıt **nereye** ait? Bekleyenler birleşik kalıyor
  çünkü oradaki soru "hangi projede olursa olsun **bende** bekleyen ne var" —
  kaydın sahibi kullanıcı. İşaretler tek repoya bağlı çünkü oradaki soru "**bu
  belgede** ne işaretlemiştim" — kaydın sahibi belge.
  Tek repoya bağlı her listenin **hangi repo olduğunu yazması** da bu kararın
  parçası: yazmazsa kullanıcı eksik bir listeyi tam sanar ve bu, boş liste
  görmekten kötüdür. → B-106
- **K-035:** Tekrarlanması gereken bir işin **hatırlatıcısı, işin kaydının
  kendisinde** durur. Tarama tekrarı için üç seçenek vardı: takvim (haftalık
  cron), olay (her sürüm öncesi) ve kaydın yaşı. Kaydın yaşı seçildi: agent
  oturum açılışında `SECURITY.md`'deki son `tarama` kaydının tarihine bakıyor,
  30 günden eskiyse yeniliyor.
  Gerekçe, "daha az altyapı"dan fazlası. Takvime bağlı bir hatırlatıcının
  kendisi bakım ister ve sustuğunda **sessizce** susar — kimse "cron çalışmadı"
  diye bir bildirim almaz. Kaydın yaşı ise hub'ın içinde duruyor: hem agent hem
  kullanıcı aynı dosyaya bakıyor, tarama gecikmişse bu, uygulamanın Security
  ekranında da görünür bir veri. Yani hatırlatma, unutulduğunda **görünür**
  kalıyor — bu sistemin geri kalanıyla aynı ilke ("hub'a yansımayan iş,
  yapılmamış sayılır").
  Kapsam da katmanlara ayrıldı: bilinen zafiyet Dependabot'a devredildi (sürekli
  ve bakımsız), otomatik gözcüsü olmayan parçalar (sır, Android yapılandırması)
  `tool/scan.sh`'ta kaldı. Zamanlanmış bir GitHub Actions işi elendi çünkü
  Dependabot'un kapsadığı yeri ikinci kez kapsayıp geriye yalnız kendi bakımını
  bırakırdı.
  **Yan karar:** `AGENT_PROTOCOL.md` değişikliği de sözleşme sürümünü artırır.
  §10'un yayılma mekanizması yalnız `SYSTEM.md`'nin sürüm numarasına bakıyor;
  protokol tek başına değiştirilseydi diğer hub'lar yeni kuralı **hiç** almaz
  ve bunu fark eden bir kontrol de olmazdı. → B-102, SEC-011
- **K-036:** Çoklu kullanıcıda **kimlik**, eşzamanlılıktan önce gelir. İlk
  bakışta sorun "iki kişi aynı anda yazarsa ne olur" gibi görünüyor; ölçünce
  asıl boşluk başka çıktı: sistemde "kim" diye bir kavram **hiç yoktu**.
  `created_by` bir roldü (`user`/`agent`), kimlik değil; `waiting/`in tanımı
  ("agent **kullanıcıyı** bekliyor") birkaç kişide öznesiz kalıyordu ve herkes
  "herhalde diğeri bakar" diye geçerdi. Karmaşanın büyük kısmı çakışmadan değil
  bu belirsizlikten gelir, ve çözümü en ucuz olan katmandır.
  Eşzamanlılık ikinci sırada ele alındı ve **imkânsız kılınmadı, görünür
  kılındı.** ID biçimini değiştirmek (kullanıcı öneki, rastgele ID) çakışmayı
  yapısal olarak bitirirdi ama bugüne kadarki yüzlerce çapraz atfı ikinci
  sınıfa düşürür, iki biçimi kalıcı olarak yan yana yaşatırdı. Bunun yerine
  hub'ı okuyan bir test tekrarlı ID'yi yakalıyor — projenin tekrar eden ilkesi
  (sessiz bozulma, gürültülü bozulmadan kötüdür; L-035, L-039, K-035) burada da
  ölçü oldu.
  **Yapısal olanı yapısal bırakmak:** notlar `notes/<login>/` altına alındı,
  alan değil klasör. Alanla ayırmak daha az işti ama "agent notlara dokunmaz"
  garantisini bir kurala indirgerdi; klasörle sahiplik dosya açılmadan
  okunabiliyor. R-001'in kapalı kümesi korundu — app hâlâ yol değil **ad**
  veriyor ve ad, yol parçasına dönüşmeden temizleniyor.
  **Ertelenen:** `assignee` yazımı ve paylaşılan dosya kuralları (Katman 3-4)
  ikinci kişi gelene kadar bekliyor. Kullanılmayan bir soyutlamayı önceden
  taşımak, onu test edilmemiş hâlde eskitir. → B-108, B-109, B-110
- **K-037:** Dil, **hub'ın özelliğidir**; cihazın tercihi değil. Kurulumda
  seçilir ve üç şey birden onu izler: sözleşme (agent referansı oradan alır),
  uygulama arayüzü, ve o andan sonra üretilen kayıtlar.
  Bu karar 1.18'i **tersine çevirdi**. Orada "arayüz dili ≠ kayıt dili; gövde
  başlıkları Türkçe sabit" demiştim ve gerekçem geçerliydi: aynı hub'da iki
  başlık şeması oluşursa mevcut kayıtlar ayrıştırılamaz. Ama çözümü yanlış
  yerden almışım — tutarlılığı **şemayı tek bir dile sabitleyerek** değil,
  **hub başına tek dil** ile sağlamak gerekiyordu. Benimki İngilizce çalışan
  birine Türkçe başlıklı kayıtlar yazdırırdı, yani dil seçeneğini eklemenin
  sebebini (yöntemin başka dilleri konuşanlara açılması) baştan çürütürdü.
  **Genelleştirilebilir kısım:** bir tutarlılık sorununu çözerken "neyi sabit
  tutayım" diye sormak, çoğu zaman yanlış soru. Doğrusu "tutarlılığın sınırı
  nerede" — burada sınır hub'dı, şema değil. Sınırı doğru koyunca sabitlemeye
  gerek kalmadı.
  **İki yan karar:** (a) ayrıştırıcı hub'ın ilan ettiği dille sınırlanmıyor,
  bütün dillerin başlıklarını tanıyor — dil alanı eklenmeden önceki kayıtlar,
  elle düzenlemeler ve dili değişmiş hub'lar var; geniş kabulün maliyeti yok,
  dar kabulün maliyeti okunamayan kayıt. (b) Ayarlardaki dil seçici bir tercih
  olmaktan çıkıp **bilgi**ye dönüştü: uygulama `SYSTEM.md`'ye yazamaz (R-001),
  dolayısıyla dili değiştiremez. Hiçbir şeyi sürmeyen ama sürüyormuş gibi duran
  ayar silindi. → B-117
- **K-038:** Bir mekanizmanın **girişi**, mekanizmanın kendisi kadar iş.
  Dil alanı okunuyordu, sözleşme onu tanımlıyordu, arayüz onu izliyordu — ama
  alanı **yazan yol yoktu** ve yazılmasını anlatan belgenin kendisi Türkçe'ydi.
  Yani özellik teknik olarak tamdı ve pratikte kullanılamazdı: İngilizce
  konuşan biri ne dili seçebiliyor ne de nasıl seçeceğini okuyabiliyordu.
  Kırılma noktası, girişin **kullanıcının bulunduğu yerden** başlaması:
  README → kurulum talimatı → agent'ın ilk sorusu. Zincirin her halkası, bir
  öncekini okuyamayan için işe yaramaz.
  **Genelleştirilebilir kısım:** "özellik bitti mi" sorusunun cevabı,
  özelliğin ilk kullanıcısının onu nereden bulacağıyla ölçülür. Mekanizmayı
  yazan kişi girişi zaten bildiği için, eksik olduğunu **fark edemeyecek tek
  kişi** odur. → B-118
- **Sözleşme 1.20 (2026-08-08):** Aynı anda yalnız bir oturum açık olabilir, o
  da en yeni tarihli olan. Kural, kapanışta 30 Temmuz'dan beri `open` duran bir
  oturum bulunmasıyla kondu — projenin kurucu kararlarını (K-008…K-012)
  taşıyan, özetsiz bir oturum. Kapanış listesi "bu oturumu kapat" diye
  soruyordu; "açık kalan var mı" diye sormuyordu, yani hiçbir oturum bütüne
  bakmakla yükümlü değildi. Kural `session_state_test`'e bağlandı: cevabı
  repoda duran bir soru insana bırakılmaz (L-041, L-042).
- **K-039:** Aynı metin, **kim okuyacağına** göre farklı yerden gelir.
  Bir ekranda görünen her Türkçe cümle "arayüz metni" değil: güvenlik kaydının
  `Tür`/`Durum` alanları ve `waiting/` bildirimlerinin gövdesi ekranda görünüyor
  ama **dosyada duruyor**. İkisini aynı çeviri katmanına koymak, dosyada duran
  bir alan adını okuyanın diline göre değiştirmek demekti — aynı hub'da iki
  yazım birikir ve eski kayıtlar okunamaz hâle gelir.
  Ayrım sorunun kendisinde: arayüz "**okuyan** hangi dili konuşuyor" sorusuna,
  kayıt "bu dosya **hangi hub'a** yazılıyor" sorusuna cevap veriyor. Çoklu
  repoda ikisinin cevabı farklı olabiliyor, o yüzden arayüz aktif hub'ın,
  kayıt yazılacak reponun dilini izliyor (L-019'un aynı gerekçesi).
  Okuma tarafı ise bilerek **geniş**: ayrıştırıcı bütün dillerin alan adlarını
  tanıyor. Geniş kabulün maliyeti yok, dar kabulün maliyeti okunamayan kayıt.
  **Genelleştirilebilir kısım:** "bunu çevirelim mi" sorusunun cevabı metnin
  göründüğü yerde değil, **durduğu** yerde. Ekranda görünen bir şey veri
  olabilir; veri, onu okuyan kişinin diline göre değişmez.
- **Sözleşme 1.21 (2026-08-08):** Dil varyantları. Ana kopya `SYSTEM.md` (tr,
  **kanonik**) ve `SYSTEM.en.md` (en) olarak iki dosyada; her hub kendi diline
  uyanı çeker ama kendi hub'ında **düz adla** saklar. Dil ekini hub tarafına
  taşımak, sözleşmedeki her yolu dile bağımlı kılardı ve uygulamanın dosyayı
  bulmak için önce dili bilmesi gerekirdi — ama dili o dosyadan okuyor.
  Kanonik olanın Türkçe olması belgelerin **içinde** yazılı: dışarıda dursa,
  belgeyi tek başına okuyan iki eşit otorite görürdü (L-022).
- **Sözleşme 1.22 (2026-08-11):** §13 **Geçici maddeler**. Yalnız belirli bir
  sürümden önce kurulmuş hub'ları ilgilendiren ve işi bitince kaldırılacak
  kurallar için ayrı bölüm; ilk madde G-001 (1.12 öncesi `waiting/` sorularına
  seçenek ekleme).
  Ayrım yapısal: sıfırdan kurulan bir hub'da bu maddeler hiçbir şey yapmaz ve
  sözleşmenin gövdesinde dursalardı, yöntemi ilk kez okuyan biri için kalıcı
  kural gibi görünürlerdi. Bölüm her maddeden **kalkma koşulu** istiyor —
  koşulu olmayan geçici bir madde, kalıcı bir maddedir.
- **Sözleşme 1.23 (2026-08-11):** 30 dakika ritmi. Açık oturumun kayıtları en
  geç 30 dakikada bir push'lanır; aynı ritimde ve uzun aradan dönüşte
  `tasks/inbox/` kontrol edilir. Tek sayı, üç sayaç yerine — ve gerekçe
  sözleşmede zaten yaşıyordu: `reconstructed: true` (v1.6) tam bu boşluktan
  doğmuştu, ara kayıt boşluğu daraltıp o istisnayı ihtiyaç olmaktan çıkarmayı
  hedefliyor.
- **Sözleşme 1.24 (2026-08-12):** Bildirim hedef hub'ını kendisi söyler
  (`- **Repo:**` satırı) ve agent kapatmadan önce doğrular. Gerekçe yaşanmış
  vaka: uygulamanın kuyruğu üç bildirimi yanlış hub'a düşürdü (B-126, L-045)
  ve hub başına verilen ID'ler çakıştığı için az kalsın yanlış görevler
  kapatılıyordu (goverco L-009). Doktrin katmanı (yabancı kayda dokunmama,
  dosya adıyla doğrulama, §10 yükseltme yolu) hasarı önledi; yapısal boşluğu
  bu sürüm kapattı.
- **Sözleşme 1.25 (2026-08-13):** İki ekleme. **`PLAN.md` — görev ağacı (§14):**
  çok adımlı işlerin adımları, durumuyla birlikte tek dosyada. Bugüne kadar bu
  bilgi oturum kaydının düzyazısında duruyordu; "iş şu an hangi adımında"
  sorusu, cevabı bilen tek yerin bütününü okumayı gerektiriyordu. Eşik bilinçli
  (3+ adım) — her mikro adımı yazan bir ağaçta müdahale edilmesi gereken madde
  görünmez olur; ağacın değeri seyrekliğinde. Ağaç diğer akışların yerine
  geçmiyor, onlara **bağlantı veriyor**: aynı bilgi iki yerde tutulmuyor.
  **Bağlantılar (§15):** kayıtlar arası ID atıfları artık
  `[SEC-010](SECURITY.md#SEC-010)` biçiminde yazılıyor ve uygulamada
  tıklanabiliyor. Çapa **ID**, başlık metni değil: başlıklar yeniden yazılır,
  ID'ler yazılmaz. GitHub'ın çapayı başlığın tamamından üretmesi yüzünden orada
  bölüme kaydırma olmuyor (dosya doğru açılıyor); sınır sözleşmeye açıkça
  yazıldı — ölçülmeden "çalışıyor" denmemesi kuralının aynısı.
  Uygulama tarafı aynı sürümde bitti: görev ağacı ekranı (açık planlar üstte,
  kendiliğinden açık) ve hub içi bağlantı gezinmesi (belge çapada ikiye
  bölünüp aradaki işarete kaydırılıyor). İlk plan olarak
  [P-001](PLAN.md) yazıldı: bu işin kendisi.
  Bu, [R-008](knowledge/rules.md#R-008)'in ilk sınavıydı — repo public olduğu
  için sözleşme artık kırıcı değişikliğe kapalı. İkisi de eklemeli çıktı:
  `PLAN.md` **opsiyonel** dosya (yokluğu hata değil), bağlantı kuralı eksik
  bağlantıyı ihlal saymıyor. Eski hub'lar dokunulmadan geçerli kalıyor.
- **Sözleşme 1.26 (2026-08-15):** Geriye dönük plan. 1.25 ağacı getirdi ama
  adımları yalnız "uygulanmadan önce" yazılabiliyordu; iş geç fark edildiğinde
  agent'ın önünde **uydur** (yasak) ya da **atla** vardı. Hepsi atladı: ağaçlar
  boş kaldı, üstelik sözleşmeyi yazan hub'ın kendisinde de
  ([S-2026-08-15-gorev-kapsami](sessions/2026-08-15-gorev-kapsami/session.md)'deki
  sapma kaydı). Boşluğu kullanıcı fark etti — "hiçbir repo ağacı doldurmamış".
  Çözüm **uydurma** ile **türetme**yi ayırmak oldu: geriye dönük plan serbest
  ama `Türetilmiş: true` taşıyor ve `Kaynak:` adımların nereden okunduğunu
  gösteriyor; türetilemeyen adım yazılmıyor. Kalıp yeni değil — oturumlarda
  `reconstructed: true` (v1.6) ve sonradan yazılan özetlerin türetilme notu
  aynı ayrımı zaten taşıyordu; bu sürüm onu ağaca taşıdı.
  İki ek kural aynı ölçümden çıktı: **adım satırı kısadır** (gerekçe bağlantı
  verilen kayda gider — ölçüm, P-003'ün adımlarının telefonda duvara dönmesi)
  ve **geriye dönük plan kapalıların arasına tarih sırasıyla girer**, üste
  değil; yoksa altı ay önceki bir iş bugün yarım kalanın üstünü örterdi.
  R-008 yine korundu: yeni alan opsiyonel, yokluğu "önceden yazılmış" demek.
  Sözleşme yazıldıktan sonra `takip`'in geçmişi de dolduruldu — dört plan
  (P-005…P-008) oturum kayıtlarından türetildi, böylece diğer repoların
  agent'ları boş değil **dolu** bir örnek görüyor. 581 test.

## Aşama 5 — Bakım ve Sağlamlaştırma (aktif)

**Hedef:** Kullanımdan gelen sürtünmeyi kapatmaya devam ederken, **biriken
bakım borcunu ölçülebilir biçimde görünür kılmak ve kapatmak.** Aşama 4'ten
farkı yön: orada iş *keşfediliyordu*, burada zaten ölçülmüş bir liste
kapatılıyor.

**Kapanma koşulu** (üçü birden — koşulsuz hedef yazmamak L-049'un dersi):

1. **Doğrudan bağımlılıklarda geride kalan her satır** ya güncellenmiş ya da
   **gerekçesi ve tetikleyicisi kayda yazılmış**. "Güncel" demek "en son sürüm"
   demek değil; demek ki *bilinçli* — sessiz borç kalmıyor.
2. **Kapanmış işe işaret eden işaretçi kalmamış.** Kodda duran bir `TODO(B-045)`
   gibi kayıtlar, kapanmış bir işi açıkmış gibi gösterir ve okuyanı yanıltır.
3. **30 günlük `tarama` kaydı süresi içinde koşulmuş** ve sonucu yazılmış
   (`AGENT_PROTOCOL.md` madde 4; sıradaki eşik ~2026-09-03).

Kullanımdan gelen sürtünme bu koşulun parçası **değil**: o aşamanın sürekli
işi, bitiş çizgisi değil. Bitiş çizgisi olsaydı aşama hiç kapanmazdı — B-052'yi
15 gün açık tutan hatanın aynısı.

**Durum:**
- 2026-08-21: Aşama açıldı. Açılış ölçümü:
  [B-136](BACKLOG.md#B-136) (kırıcı olmayan sürüm yükseltmeleri),
  [B-137](BACKLOG.md#B-137) (ölü işaretçi), [B-138](BACKLOG.md#B-138)
  (major geçişler — **bilinçli ertelendi**, tetikleyicisi yazıldı).
  Test kapsamı ölçüldü ve aşama hedefi yapılmadı: 604 test, doğrudan testi
  olmayan tek dosya `lib/hub/categories.dart`.
- 2026-08-21: **Kapanma koşulunun 1 ve 2'si aynı gün karşılandı.**
  [B-136](BACKLOG.md#B-136): 15 paket yükseldi, `flutter_lints` 6'ya çıktı ve
  yeni kural hiçbir yeri kırmadı. `intl` yükseltilemedi ama **sessiz kalmadı** —
  SDK'nın `flutter_localizations` paketi onu tam eşitlikle sabitliyor, gerekçe
  ve tetikleyici (SDK yükseltmesi) kayda yazıldı. Kalan iki major
  ([B-138](BACKLOG.md#B-138)) bilinçli ertelendi ve üç tetikleyicisi yazıldı.
  [B-137](BACKLOG.md#B-137): tek ölü işaretçi doğrusuyla değiştirildi; kodda
  başka `TODO`/`FIXME` kalmadı. 604 test.
  **Aşamanın kısa olacağı baştan görünüyor ve bu şişirilmedi:** geriye yalnız
  koşul 3 (tarama, ~2026-09-03) kaldı. Ölçülmüş borç gerçekten küçüktü; aşamayı
  uydurma maddelerle uzatmak, kapanma koşulunu yazmanın amacını bozardı.
- 2026-08-21: **Koşul 3 de karşılandı** — tarama kullanıcı isteğiyle, 30 günlük
  eşik dolmadan koşuldu ([SEC-014](SECURITY.md#SEC-014)). `tool/scan.sh`'in
  ilk otomatik koşumu: 70 pakette bilinen zafiyet yok (kontrol grubu 3/3
  doğrulandı), sır taraması çalışma ağacında ve git geçmişinin tamamında temiz,
  SEC-009'da gerileme yok. İki bulgu çıktı ve **ikisi de yeni değil** —
  SEC-010 → [B-101](BACKLOG.md#B-101) → T-010 zincirinin görünümü.

- 2026-08-28: APK **ilk kez makineden çıktı** — `5f3b6db` derlemesi kullanıcının
  Drive'ına yüklendi ([SEC-015](SECURITY.md#SEC-015),
  [P-013](PLAN.md#P-013)). Aşamanın hedefine yeni bir borç eklemiyor ama
  duran bir borcun **maliyetini değiştiriyor**: [B-101](BACKLOG.md#B-101)/T-010
  ertelenirken yazılan tetikleyici ("APK'nın bu makineden çıkacağı gün") bugün
  gerçekleşti ve karar yeniden soruldu. Kullanıcı debug imzasını seçti; gerekçe
  ve **daralmış** yeni eşik (üçüncü kişiye/halka verilme) kayda geçti.
  Bu, aşamanın 1. kapanma koşulunun uygulanışıdır — borç kapanmadı ama
  sessiz de kalmadı.

- 2026-08-28: **Sistemin A'dan Z'ye denetimi ve sözleşme 1.27.** 10 hub mekanik
  olarak denetlendi ([A-2026-08-28-001](artifacts/S-2026-08-28-apk-drive/hub-denetimi.md),
  [P-014](PLAN.md#P-014)) ve yedi senaryoluk kontrollü bir simülasyon koşuldu.
  **Sonuç aşamanın hedefiyle doğrudan ilgili:** biriken borç kod tarafında
  değil, *prosedürün tetiklenmeyen yarısında* çıktı. Simülasyon 7/7 verdi —
  yani sözleşme anlaşılıyor; gerçek hub'lardaki atlamaların tamamı
  **kapanış** adımlarında ve hepsinin ortak özelliği ajanın "bir sıra daha"
  almasına bağlı olmaları. Kural kendini kilitliyordu: açık oturumları
  temizleyen madde bir kapanış maddesiydi.
  Sözleşme [1.27](SYSTEM.md)'ye çıktı ([P-015](PLAN.md#P-015)): kontrol
  açılışa taşındı (§2 zaten orayı istiyordu), hub denetimi taramanın kardeşi
  olarak prosedüre girdi (madde 4b, `tool/audit.sh`), ve saat madde 3'ün zaten
  yaptığı ağ isteğiyle doğrulanır oldu ([L-052](knowledge/lessons.md#L-052)).
  Üçü de **ölçülmüş** vakalardan doğdu, tahminden değil.

- 2026-08-29: Bekçi/denetçi script'leri güvenlik incelemesinden geçti
  ([SEC-016](SECURITY.md#SEC-016) — bir yol-süzme bulgusu kapatıldı, güvenlik
  sözleşmesi tablosu kayda geçti) ve **bekçi pilotu** `datasources_takip`e
  kuruldu ([P-017](PLAN.md#P-017), [B-141](BACKLOG.md#B-141)). Değerlendirme
  ~2026-09-05, ölçüt sayısal: %74 ritim ihlali / %59 `reconstructed` tabanı.

- 2026-09-11: Sözleşme [1.29](SYSTEM.md): **artifact yazım biçimi** §3'e
  yazıldı. Tetikleyici iki bozuk rapor ekran görüntüsüydü; sebepleri ayrı
  çıktı ve ikisi de ölçüldü ([A-2026-09-11-001](artifacts/S-2026-09-11-artifact-bicimi/artifact-yazim-bicimi.md)):
  tablo sıkışması uygulamanın yazılmamış bir render ayarı
  ([L-055](knowledge/lessons.md#L-055)), kutuya dönen işaretler ise anlamı
  emojiye yükleyen bir belgenin kodlama hatasında okunamaz hâle gelmesi
  ([L-054](knowledge/lessons.md#L-054)). Kural dokuz madde + ASCII işaret
  sözlüğü; `tool/artifact-lint.sh` ile makinece koşuyor ve `tool/audit.sh`
  §11'den her açılışta ölçülüyor. Yürürlük 2026-09-11; öncesi denetlenmez.

- 2026-09-12: **Sözleşmenin yükü ve getirisi gerçek kayıtlardan ölçüldü**
  ([A-2026-09-12-001](artifacts/S-2026-09-12-sozlesme-analizi/sozlesme-yuku-ve-getirisi.md),
  [P-024](PLAN.md#P-024)): 10 hub, 366 oturum, 2.289 commit; 28 ajan, 1.258
  araç çağrısı. Ağustos'taki A/B simülasyonunun ikizi — bu kez simülasyon
  değil iz. İki taraf da ölçüldü: defter `takip`te yazılan satırların
  %39,5'ini alıyor ve kayıtların %70'i geri okunuyor; artifact'ların yarısı
  ise bir daha hiç okunmuyor. Asıl bulgu ikisinin ortasında: **metin
  yayılıyor, uygulama yayılmıyor** — 1.28'in tur azaltan tedbiri dokuz hub'a
  hiç ulaşmadı, denetim en büyük sapmayı (%59 ritim ihlali) bulgu saymıyor,
  muafiyetler korpusun dörtte birini kapsam dışında tutuyor. Yedi manşet
  iddia çürütme turundan geçti; ikisi düştü
  ([L-056](knowledge/lessons.md#L-056), [L-057](knowledge/lessons.md#L-057)).
  Açılan maddeler: B-143..B-146.

> **Üç koşulun üçü de karşılandı; aşama yine de kendiliğinden kapatılmadı.**
> Aynı gerekçe T-017'dekiyle bir: sıradaki aşamanın hedefi bir **yön kararıdır**
> ve agent onu uyduramaz. Ayrıca burada sorulacak ikinci bir soru var — aşama
> bir günde kapandığına göre kapanma koşulu **dar mı yazıldı**? Cevap "evet"se
> düzeltilecek yer bir sonraki aşamanın koşulu, geçmişe dönük bir rötuş değil.

- 2026-09-12: Sözleşme [1.30](SYSTEM.md): **madde numaralarında depo öneki**
  `AGENT_PROTOCOL.md`'nin değişmezlerine yazıldı. Kural `DataSources_takip`'te
  2026-09-06'da yerel olarak yazılmıştı ve ana kopyaya taşınmamıştı; bu
  oturumda taşındı — aksi hâlde o hub'ın bir sonraki §10 güncellemesi kuralı
  sessizce silecekti. Vaka: aynı numara (`B-219`) iki hub'da iki farklı işti,
  karşıya çıplak yazıldı ve karıştı; iki taraf da kendi hub'ında kuralı
  çiğnememişti — eksik olan **karşıya yazma** kuralıydı. Kural bilerek **tek
  yere** kondu (protokolün değişmezleri), §15'e kopyalanmadı: bu projenin en
  çok tekrarlayan hatası "aynı kural iki yerde, biri güncellendi öteki
  unutuldu".

- 2026-09-19: Sözleşme [1.31](SYSTEM.md): **ID atarken "en büyük", komşu giriş
  değil, dosyanın tamamıdır** — `AGENT_PROTOCOL.md`'nin v1.15 bloğuna eklendi
  ([T-024](tasks/done/2026-09-19-id-numarasi-cakismasi-sozlesme.md)).
  Vaka: `vault_takip/hub/BACKLOG.md`'de B-123/B-124 numaraları ikişer kez
  verildi (2026-09-18) — yeni giriş ilgili maddenin (B-122) hemen altına
  eklenmiş ve numara oradan türetilmişti, oysa dosya kronolojik sıralı değil
  ve B-123..B-127 başka bir oturumdan daha aşağıda duruyordu. Kural
  (v1.15) zaten "dosyadaki en büyükten türet" diyordu ve okunmuştu; eksik
  olan **nerede aranacağıydı**. Sürüm artırıldı çünkü ek, salt açıklama değil
  iki yeni zorunlu komut getiriyor (en büyüğü bulma + çakışma denetimi) —
  v1.29/v1.30 emsaliyle aynı ölçekte bir prosedür değişikliği. Ders:
  [L-058](knowledge/lessons.md#L-058). `vault_takip` ayrıca iki sürüm geride
  kalmıştı (1.28, §10 diff'i koşulmamış); bu da senkron gündemine eklendi.

- 2026-09-20: Sözleşme [1.32](SYSTEM.md): **doğrudan `done/`'da doğan görev**
  istisnası `AGENT_PROTOCOL.md` madde 8'e yazıldı. Vaka:
  [T-016](tasks/done/2026-08-11-filtre-menuleri.md) `inbox/`/`active/`'den
  hiç geçmeden `done/`de doğmuştu; denetim (`audit.sh` §5) bunu her
  koştuğunda bulgu olarak veriyordu. İnceleme gösterdi ki `inbox → active →
  done` akışının var oluş nedeni **devir** (isteğin görülmesiyle ele
  alınması arasındaki boşluk) — istek ve tamamlanma aynı canlı oturumda
  olduğunda bu boşluk hiç oluşmuyor, akışı zorlamak biçimi taklit etmekten
  öteye geçmiyor. Aynı denetim turunda ikinci bir bulgu da işlendi:
  `audit.sh` §3 ("tek commit'te biriktirme") art arda iki oturumda aynı
  ihlali yakaladı ama davranışı hiç değiştirmedi çünkü yalnız açılışta
  okunuyordu — bu bir sözleşme maddesi değil, ders (`L-059`) ve denetim
  kör noktası (`B-144`) olarak kaydedildi, çünkü `audit.sh`'ın kendisini
  değiştirmek gerekiyor, prosedür metnini değil.

- 2026-09-28: Sözleşme [1.33](SYSTEM.md): **dışarıdan alınan üç fikir.**
  `rohitg00/agentmemory` incelendi ve takip ile kıyaslandı
  ([A-2026-09-28-001](artifacts/S-2026-09-28-agentmemory-kiyas/agentmemory-kiyas.md),
  [P-027](PLAN.md#P-027)). Sonuç benimseme değil: o bir geri çağırma servisi,
  takip git üzerinde denetlenebilir bir iş defteri. Ama kıyas takip'in zayıf
  yanını açıkça gösterdi — yazmakta güçlü, geri okumakta zayıf (B-145).
  Alınanlar: (1) **`tool/ara.sh`** — servissiz hub içi arama; her koşumda
  BM25, Türkçe harf katlama, ilk 5 harf kökü; protokole "konuya girerken
  ara" bloğu. (2) **Bekçinin tur sonu modu** — `hub-guard.sh --stop`
  (Claude Code Stop kancası), kayıt o turda yazılmadıysa ajanı bir kez
  durduruyor; L-059'un "kuralı hatırlamaya bırakma" sonucunun uygulaması,
  madde 4'e tek cümleyle bağlandı. (3) **`Yerine geçen:` alanı** (§5,
  isteğe bağlı) — yanlış çıkan kayıt üstü çizilir, inceltilen kayıt yeni
  kayda yönlendirilir; ikisi artık ayrı. Alınmayanlar ve nedeni artifact'ta:
  otomatik ham yakalama (public repo, SEC-017), servis bağımlılığı (K-001).
  Kıyasın kendisi de bir hata üretti: bekçi zaten kuruluydu ama kendi
  tarafımız dosyadan değil hafızadan anlatıldığı için atlandı
  ([L-060](knowledge/lessons.md#L-060)).

- 2026-09-29: **Uygulamanın sözleşme sabiti 1.29'da kalmıştı** ([P-028](PLAN.md#P-028)).
  Sabit, Repolar ekranındaki "sözleşmen eski" uyarısının ölçütü; 1.30-1.33
  dört artış boyunca güncellenmediği için geride kalan hub'lar "güncel"
  görünüyordu. Bunu yakalayan Flutter testi vardı ve kırmızıydı, ama
  sözleşmeye dokunan oturumlar Flutter koşmuyor. Sabit 1.33 yapıldı (630/630
  test), `audit.sh` §12 sabiti açılışta `SYSTEM.md` ile karşılaştırıyor, APK
  `fd93fa6` Drive'a kondu (veri korunumu ölçüldü, SEC-015). Ders aynı:
  aynı bilgi iki yerde tutuluyorsa, ikincisini hatırlamak değil ölçmek
  gerekir.


- 2026-10-09: Sözleşme [1.34](SYSTEM.md#16): **Claude Projects ile çalışma.**
  financer bir Claude Project'e taşındı: proje sohbetine yazılan her iş ayrı
  bir thread, her thread kendi oturumu, aynı anda birden çok thread, hepsi
  aynı Mac'te aynı klasörde. Bu düzen üç kuralı yapısal olarak çiğniyordu:
  tek açık oturum (§2, v1.20), tek çalışma ağacı varsayımı (ID'ler) ve her
  oturumda kullanıcının sohbette olması. İnceleme ve karar financer
  hub'ında (financer#S-2026-10-09-projects-entegrasyonu). Kullanıcı kararı:
  thread'ler oturum olarak kaydedilmeye, görevler (`tasks/`) uygulamadan
  çevrimdışı okunup cevaplandığı için aynen sürmeye devam eder; Projects
  kullanmayan hub'lar için hiçbir şey değişmez. Getirilenler: (1) isteğe
  bağlı **`ORTAM.md`** — hub'ın çalışma ortamı; `SYSTEM.md`'ye değil ayrı
  dosyaya, çünkü `SYSTEM.md` ana kopyayla birebir karşılaştırılıyor;
  (2) **§16** — oturum = thread (`surface`, `thread` alanları), birden çok
  açık thread oturumu meşru, 7 gün terk eşiği, bekleyen soru hem thread'de
  hem `waiting/`de, paylaşılan çalışma ağacı kuralları (yolla `git add`,
  `-A` yok), tek thread'lik iş için `PLAN.md` zorunlu değil, proje hafızası
  yalnız işaretçi; (3) protokole "Projects ortamında" bloğu. Betikler:
  `acilis.sh --hub` (başka hub'a koşulabiliyor, ortamı okuyor, thread
  oturumlarını ayırıyor, yerel kopyanın uzaktan geride olup olmadığını
  ölçüyor; yerel sözleşme dosyası hep `SYSTEM.md`),
  `audit.sh` ortamı okuyor. Yolda bulunan iki eski kusur da kapandı:
  BACKLOG deseni kalın numaralı biçimi (`- [ ] **B-298**`, financer) hiç
  yakalamıyordu — açılış sayımı da çift ID kontrolü de o hub'da boş
  dönüyordu; `audit.sh` macOS'un Python 3.9'unda GitHub'ın `Z` sonekli
  commit zamanında çöküyordu (takip'te §9–§12 hiç koşmuyordu). Uygulama
  sabiti 1.34 yapıldı; APK yeniden derlenmedi (bu makinede Flutter yok).

- 2026-10-13: Sözleşme [1.35](SYSTEM.md#2-sessions--oturum-kayıtları): **Devam
  oturumu.** Kullanıcı oturuma ilk mesaj olarak yalnız proje adını yazıyor
  (`sekuvo`). Sebebi, sohbet başlığının ilk mesajdan alınması ve sonradan
  değiştirmekle uğraşmak istememesi. Bu mesaj "devam edelim" anlamına
  geliyor. Ölçülen vaka: vault'ta tek kelimelik açılış belirsiz sayıldı ve
  agent bir soru turu harcadı. Protokolün madde 1'i bu durumda açık oturumu
  kapatıp yenisini açtırıyordu, oysa kullanıcı kaldığı yerden sürmek
  istiyordu. Kural: açık oturum varsa ona `### [devam] <tarih>` başlığıyla
  eklenir. 2 günden eskiyse önce kullanıcıya sorulur; bu eşiği agent önerdi
  ve kullanıcı onayladı. Açık oturum yoksa açılış olağan şekilde yapılır ve
  kalınan yer özetlenir. Tek açık oturum kuralı (§2, v1.20) değişmedi.
  `acilis.sh` tek açık oturumda yaşını ölçüp hangi yolun geçerli olduğunu
  yazıyor. Uygulama sabiti 1.35 yapıldı; APK yeniden derlenmedi.

- 2026-10-14: Sözleşme [1.36](SYSTEM.md): **"Önce eşitle" her hub için.**
  1.34'te yalnız Claude Projects hub'larına (§16) yazılan kural protokolün
  açılış bölümünün başına taşındı; §16'da yalnız işaretçi kaldı. Gerekçe:
  ölçülen sorun (yerel kopyanın uzaktan geride kalması, 225 commit) her
  hubda olabilir — telefon uygulaması görevleri doğrudan GitHub'a yazıyor
  ve `acilis.sh` geride kalmayı zaten her hubda ölçüyordu; kural ölçüme
  hizalandı. Aynı incelemede ([S-2026-10-14-apk-ve-denetim](sessions/2026-10-14-apk-ve-denetim/session.md),
  [P-029](PLAN.md#P-029)) iki kusur da kapandı: 1.34-1.35 sabiti
  değiştirmiş ama APK derlenmemişti (kurulu uygulama 1.33 biliyordu) ve
  `77bc7aa` sözleşme metnini sürüm satırına dokunmadan değiştirmişti
  (R-008). İkisi için `audit.sh`'a mekanik kontrol eklendi; dağıtılan APK
  artık `apk/<tarih>-<sha>` etiketiyle izleniyor.

- 2026-10-15: Sözleşme [1.37](SYSTEM.md): **yorum ve atama — olay dosyaları**
  ([P-032](PLAN.md#P-032), A-2026-10-14-001 Aşama 2). Kullanıcı kararı R-001'i
  korumaktı: "yalnız inbox'a yazmayla istediklerimizi yapabiliyorsak bu
  kuralı bozmayalım". Yapabiliyoruz — bekleyen soruya cevap zaten aynı
  desendi. Yorum ve atama inbox'a yazılan olay dosyaları (`tags: [comment]`,
  `[assign]`), hedef yeni `target` alanında **dosya adıyla** (klasör
  değişince sabit, app'in açtığı görevin ID'si henüz yok). Ajan olayı hedefe
  işler (`## Yorumlar`, `assignee`) ve `tasks/events/`e arşivler; app hiçbir
  dosyayı değiştirmez, işlenmemiş olayları hedefin üstüne bindirir — yani
  yorum ve atama ajan çalışmasa da ekipte anında görünür. Reddedilen:
  app'e var olan dosyayı düzenleme izni (R-001 ve çakışmasız yazma kaybolur),
  dış sohbet uygulaması (karar iki yerde yaşar), işlenmiş olayın `done/`a
  gitmesi (Tamamlananlar listesi yorumlarla dolardı).

- 2026-10-17: Sözleşme [1.38](SYSTEM.md#16): **koordinatör ve paylaşılan kod
  klasörü.** vault Claude Projects'e geçerken iki boşluk ölçüldü. (1) §16
  koordinatörü hiç anmıyordu; financer'da kural yalnız koordinatörün
  brifinginde yaşıyordu (hiçbir dosyada, talimatta ya da hafızada yazılı
  değildi) ve vault onu bulamadı: `ORTAM.md` yoktu, hub klasik sayıldı,
  aynı gün açılan bir thread oturum kaydı açmadı. Kural yazıldı:
  koordinatör hub'a yazmaz ve oturum açmaz, brifing hub protokolünü
  taşır, kuralın yeri proje talimatıdır (hafıza thread'lerden görünmez).
  (2) §16 yalnız hub'ın paylaşılan çalışma ağacını ele alıyordu; vault'ta
  kod klasörü başka bir thread'in dalında duruyordu. Kural: kodu
  değiştirmeden önce dal ve `git status`, başkasının değişikliği varsa
  dal değiştirilmez, aynı kod klasöründe aynı anda tek yazan thread.
  Kullanıcı kararı ("Evet, 1.38 olarak"); inceleme
  vault#S-2026-10-17-hub-projects-duzeni, karar vault#K-041. Uygulama
  sabiti 1.38; APK yeniden derlenmedi.

- 2026-10-19: Sözleşme [1.39](AGENT_PROTOCOL.md#değişmez-kurallar): **kullanıcının e-postasından
  gönderim yok (ana kural).** financer'da bir üyeye özür e-postası Gmail bağlayıcısıyla kullanıcının
  kişisel adresinden gönderildi. Kullanıcı: "ana kural olarak tüm agentları kapsayacak şekilde bu
  kuralı yaz, benim mailimden bir şey gönderme, çok lazımsa sor muhakkak". Değişmez kuralların başına
  yazıldı: kullanıcının posta hesaplarından yeni ileti, yanıt ya da iletme yok; zorunluysa önce sorulur,
  önceki izin sonrakini kapsamaz; üyelere e-posta projenin kendi kanalından ve yalnız kullanıcı isteyince
  (portfoy.info: Resend, contact@portfoy.info, financer#R-013). Kaynak
  financer#S-2026-10-19-sifre-sifirlama-ekrani. Uygulama sabiti 1.39; APK yeniden derlenmedi.

- 2026-10-22: Sözleşme [1.40](AGENT_PROTOCOL.md#değişmez-kurallar): **GitHub Actions sınırı dolunca kapılar
  yerelde (ana kural).** Copilot'ta PR #10, #11 ve `main`'in CI işleri runner almadan 2–3 sn'de, log'suz düştü.
  Kullanıcı ücretsiz planda; dakikalar hesap genelinde paylaşılıyor ve ay başında sıfırlanıyor. Kullanıcı:
  "CI konusunu global olarak kurallara işle … tüm projelerde işlem kesildiyse limit dolmuş demektir, self olarak
  mümkün mertebe devam edilsin". Değişmez kuralların başına yazıldı: teşhis (runner yok + başka projeler de
  düşüyor), CI'ın kapıları yerelde koşulur ve PR'a/kayda yazılır, "CI yeşil" denmez, sınır doluyken yeniden
  çalıştırma yok, ay başında bir kez yeniden çalıştırma, tek projede düşüyorsa kök neden aranır. Kaynak
  Copilot#S-2026-10-22-rota-degisikligi-navaid. Uygulama sabiti 1.40; APK yeniden derlenmedi.

- 2026-10-24: Sözleşme [1.41](SYSTEM.md#17): **asistan katmanı (isteğe bağlı §17).** Kullanıcı birden çok projeyi
  tek başına yürütüyor ve hub'ların üstüne, hepsini okuyup günü planlayan bir asistan kurdu
  (asistan#S-2026-10-24-asistan-kurulumu). Kullanıcı: "takip sözleşmesine asistan kullanımı ile ilgili eklemeler
  yapmamız gerekir mi? bu genel takip işleyişini bozmamalı, bu tarz bir asistan uygulaması kullananlar için ek
  maddeler olarak ekleyebilirsin". Analiz (asistan#A-2026-10-24-002) altı boşluk buldu: sözleşme birden çok hub'ı
  okuyan rolü, kullanıcının cevabı için ikinci kanalı, kod reposunda duran hub'ı, rutin koşunun oturum sayılıp
  sayılmadığını, son tarihi ve birleşik çıktının gizliliğini hiç tanımlamıyordu. Eklenenler, hepsi isteğe bağlı
  (R-008): §17 (rol; okuma; tek yazma kapısı — kullanıcının açık sözü uygulamanın şemasıyla `tasks/inbox/`a,
  `via: asistan`; salt-okur rutin oturum açmaz; gizlilik; uyum görünürlüğü), §4 `due` ve `via` alanları ile "aynı
  soruya birden çok cevap" kuralı, hub kökü notu (hub kod reposunda durabilir; CI yol filtresi ve token kapsamı),
  §8 asistan commit örnekleri, protokole "Asistan rolündeysen" bölümü. Reddedilen: proje hub'larına durum alanı
  (her hub'a iş çıkarırdı; durum asistanın defterinde), öncelik değerlerinin yeniden tanımı (eski kayıtları ikinci
  sınıfa düşürürdü), asistanın geride kalan hub'ların sözleşmesini güncellemesi (sahiplik; beklemedeki hub ilk
  oturumunda yakalar), yeni bir rutin dosyası (ortak ihtiyaç henüz kanıtlanmadı). Referans:
  [asistan-katmani.md](artifacts/reference/asistan-katmani.md), İngilizcesi assistant-layer.en.md; README'lere işaret
  eklendi ve 1.28'de kalmış sürüm satırı sürüm tekrarlamayan bir cümleye çevrildi. Uygulama sabiti 1.41, 668 test
  geçti; APK yeniden derlenmedi. Uygulama `due` ve `via`'yı henüz göstermiyor, bilinmeyen alanı yok sayıyor
  ([B-148](BACKLOG.md#B-148)); denetimin şema dışı `priority`'yi görmemesi [B-149](BACKLOG.md#B-149).

- 2026-11-10: Sözleşme [1.42](SYSTEM.md#4): **karar kaydı, öncelik puanı, karar serisi ve Merkez görev
  işlemleri (hepsi isteğe bağlı).** Üç öneri tek sürümde çıktı: inbox'taki "1.42 karar kaydı biçimi ve öncelik
  puanı" (2026-11-08, asistan), "1.43 Merkez görev işlemleri" (2026-11-09; kullanıcı kararı 2026-11-09T18:19Z
  "önerildiği gibi yapabilirsin", asistan#T-018) ve karar serisi / `supersedes` eki
  (asistan#S-2026-11-10-karar-eskime). 1.43 numarası kullanılmadı. Eklenenler: §4 "Karar kaydı" (zorunlu
  `recommended`, `importance`, `blocks`, `reversible`, `for`, `asked_by`; seçenek kartlı gövde; ajanın kendi
  kararı; P = W×U×B×Y puanı ve günlük deste; `waiting-info` ek bilgi isteme; seri, lider, "yinelenen soru" ve
  "geçersiz" kapanışı; okuyucuda bayatlık), §4 "Görev işlemleri" (`op` olayları `edit|close|cancel|reopen|defer`,
  `actor`, `request_id`, `uid`, `base`, `closed_as`, `defer_until`, `via: merkez`; hub'ın `ORTAM.md`'de beyan
  ettiği görev işleyici — §4 "taşımayı yalnız ajan yapar" kuralının tek istisnası; tek commit, uca bağlı
  commit, numara verme, çakışma), §8 Merkez commit örnekleri, §13 G-002 (eski kararların göçü), §16 ORTAM
  satırı, §17 `via: merkez`; protokolde inbox ve waiting maddeleri. Biçim denetimi: `tool/audit.sh --karar`
  (commit öncesi kapı) ve hub denetiminde 1.42 sonrası kararlar. Merkez'in `main`'deki koduna (#32'ye kadar)
  karşı yazıldı; öneriden iki ayrılık kodun davranışına hizalandı: çakışmanın ölçüsü `base` blob SHA'sı değil
  alan karşılaştırması (SHA dosyanın tamamına bağlı, ilgisiz bir not satırı da bozar; `base` isteğe bağlı
  kaldı), `importance` taşımayan eski karar hep `orta` değil `priority`'den türer ve başlangıcı sabit
  2026-11-08 (iki okuyucu aynı puanı versin). Değerler sabit belirteç, hub diline çevrilmez. Reddedilen: alt
  görev ve bağımlılık (döngü denetimi ayrı iş, sonraki sürüm). Uygulama sabiti 1.42; uygulama yeni alanları
  henüz göstermiyor ([B-150](BACKLOG.md#B-150)); APK yeniden derlenmedi.
- 2026-12-07: Sözleşme [1.43](SYSTEM.md#4): **yönetim başlığı (`topic`), `op: topic` ve G-003 (hepsi isteğe
  bağlı).** Merkez proje panosu açık konuları yönetim başlıklarına bölüyor ve kişilere proje × başlık yetkisi
  verecek (asistan K-019, K-021; kullanıcı kararı 2026-12-07T10:21Z ve 10:24Z, "takip sözleşmesini (merkez
  kullananlar için) bu minvalde yenileyebilirsin"). Eklenenler: §4 "Konu" (dokuz başlık + `atanmamis`, tek değer,
  dilden bağımsız tanıtıcılar; görevde `topic:`, güvenlik kaydında `Konu`/`Topic`, backlog maddesinde
  `[konu: …]`/`[topic: …]`; atanmamış kayıt yalnız "tüm başlıklar" yetkilisine görünür), §4 `op: topic`
  (görev, güvenlik kaydı ve backlog maddesi hedefi), §6 backlog katmanı (sayıya ve renge girmez), §12 `Konu`
  alanı, §13 G-003 (önce backlog temizliği, sonra açık kayıtlara başlık). Alan adı İngilizce (dil kuralı), değer
  tanıtıcıları Türkçe ASCII ve her dilde aynı. Uygulama ve denetim aracı henüz alanı okumuyor.
