# SYSTEM.md — Taskr Hub Format Sözleşmesi

Bu doküman, hub reposundaki her dosyanın **nerede duracağını, nasıl adlanacağını
ve hangi şemaya uyacağını** tanımlar. Agent ve kullanıcı uygulaması bu sözleşmenin
dışına çıkmaz. Sözleşme değişiklikleri `EVOLUTION.md`'ye kaydedilir ve bu dosyanın
başındaki sürüm numarası artırılır.

**Sözleşme sürümü:** 1.43
**Ana kopya (master):** `afgover/takip` → `hub/SYSTEM.md` (tr, **kanonik**) ·
`hub/SYSTEM.en.md` (en)
(bkz. §10 — her hub kendi kopyasını, kendi dilindeki varyanttan günceller)
**Zaman biçimi:** her yerde ISO 8601, UTC (`2026-07-30T14:05:00Z`)
**Hub dili:** tr
**Dil kuralı:** alan adları (frontmatter anahtarları) her zaman İngilizce; her
şeyin dili **hub dilidir**
**Dosya adları:** küçük harf, Türkçe karakter yok, boşluk yerine tire (`gorev-adi`)

> **Bir hub'ın tek dili vardır (v1.19).** Dil, hub kurulurken seçilir ve
> `**Hub dili:**` alanında yazılır. Üç şey birden onu izler:
>
> 1. **Sözleşme ve protokol** — agent referansı buradan aldığı için, hub dili
>    ne ise `SYSTEM.md` ve `AGENT_PROTOCOL.md` o dildedir.
> 2. **Uygulama arayüzü** — aktif hub'ın diline göre çizilir.
> 3. **Sonradan üretilen kayıtlar** — gövde başlıkları dâhil (aşağıdaki tablo).
>
> Dil sonradan değiştirilebilir ama **geriye dönük bir şey yapmaz**: eski
> kayıtlar yazıldıkları dilde kalır. Bu kabul edilmiş bir durumdur, hata değil
> — dil değiştirmek kurulum anına ait bir karardır.
>
> ~~v1.18: arayüz dili ile kayıt dili birbirinden bağımsızdır; gövde başlıkları
> Türkçe sabittir.~~ Geçersiz: tutarlılığı şemayı Türkçe'ye sabitleyerek
> sağlamak, İngilizce çalışan birine Türkçe başlıklı kayıtlar yazdırırdı ve
> dil seçeneğinin varlık sebebiyle (yöntemin başka dilleri konuşanlara da
> açılması) çelişirdi. Tutarlılık artık **hub başına tek dil** ile sağlanıyor.
>
> **Gövde başlıkları dile göre:**
>
> | Alan | tr | en |
> |---|---|---|
> | İstek | `## İstek` | `## Request` |
> | Notlar | `## Notlar` | `## Notes` |
> | Nerede | `## Nerede` | `## Where` |
> | Alıntı | `## Alıntı` | `## Quote` |
> | Karar (v1.42) | `## Soru`, `## Bağlam`, `## Seçenekler`, `## Öneri`, `## Kaynaklar`, `## Ek bilgi` | `## Question`, `## Context`, `## Options`, `## Recommendation`, `## Sources`, `## More information` |
>
> **Ayrıştırıcı hepsini tanır.** Hub'ın ilan ettiği dille sınırlanmaz: dil
> alanı eklenmeden önce yazılmış kayıtlar, elle düzenlenmiş dosyalar ve dil
> değiştirilmiş hub'lar var. Bir kümeyi kabul etmenin maliyeti yok, dar
> kabulün maliyeti okunamayan kayıt.
>
> `**Hub dili:**` yazılmamışsa **`tr`** varsayılır — bu, alan eklenmeden
> önceki bütün hub'ların gerçek durumu.
>
> **Gövde içi alan adları da aynı kurala tabi:** `Seçim`/`Choice`,
> `Açıklama`/`Explanation`, `Dosya`/`File`, `Bölüm`/`Section`,
> `Tür`/`Type`, `Durum`/`Status`; (v1.42) karar kartında `Ne olur`/`What
> happens`, `Maliyet`/`Cost`, `Risk`/`Risk`, `Geri alınır mı`/`Reversible`,
> `Kimi etkiler`/`Who is affected`, işlem olayında `Gerekçe`/`Reason`.


> **Hub kökü (v1.3, K-020):** Bu sözleşmedeki tüm yollar hub köküne görelidir
> ve hub kökü **her zaman** reponun içindeki **`hub/`** klasörüdür — istisnasız.
>
> - Varsayılan olarak her proje için ayrı bir takip reposu açılır:
>   **`<proje>_takip`** (örn. `financer_takip`), hub içeriği o reponun
>   `hub/` klasörüne kurulur.
> - `takip` projesi kendi hub'ını kendi reposunda barındırır (K-012); yapı
>   aynıdır, `takip/hub/`.
> - **(v1.41) Hub projenin kendi reposunda da durabilir** — ayrı bir takip
>   reposu gerekmeyen kişisel ya da tek kişilik projede (asistan hub'ı böyle,
>   §17). Kök yine `hub/`. İki sonucu kurulumda bilinir: uygulamanın token'ı
>   kod reposunu da kapsar (yazma yine yalnız `tasks/inbox/` ve `notes/`,
>   R-001); repoda CI varsa `hub/**` tetikleyiciden çıkarılır, yoksa her kayıt
>   commit'i bir CI koşusu yer (Actions sınırı, `AGENT_PROTOCOL.md` v1.40).
>   Kod commit'leri uygulamanın aktivite akışında "kod" olarak görünür (§8).
>
> ~~v1.2: diğer projeler için hub, `<proje>_takip` reposunun köküdür.~~
> Geçersiz: uygulama hub kökünü `hub/` diye sabit tutuyor ve bağlantı başına
> ayarlanamıyor; kök yerleşimli bir repo onboarding'de reddedilirdi. Tek kural
> her repoda geçerli olsun diye sözleşme uygulamaya uyduruldu (K-020).

---

## 1. Kök dosyalar

| Dosya | Amaç | Kim yazar |
|---|---|---|
| `SYSTEM.md` | Bu sözleşme | agent (kullanıcı onayıyla) |
| `AGENT_PROTOCOL.md` | Agent'ın kayıt prosedürü | agent (kullanıcı onayıyla) |
| `BACKLOG.md` | Yapılacak işler listesi — tek doğru kaynak | agent |
| `EVOLUTION.md` | Projenin aşama aşama evrimi | agent |
| `SECURITY.md` | Güvenlik logu — taramalar, önlemler, açıklar (§12) | agent |
| `PLAN.md` | Görev ağacı — çok adımlı işlerin adımları ve durumu (§14) | agent |
| `ORTAM.md` | (v1.34, isteğe bağlı) Çalışma ortamı — yoksa klasik (§16) | agent (kullanıcı onayıyla) |

## 2. `sessions/` — oturum kayıtları

Her çalışma oturumu için **bir klasör**:

```
sessions/<YYYY-MM-DD>-<slug>/
  session.md          # oturumun tam kaydı
```

`session.md` şeması:

```markdown
---
id: S-2026-07-30-altyapi-tasarimi
date: 2026-07-30
status: open            # open | closed
reconstructed: false    # (v1.6) opsiyonel; true = sıkıştırma sonrası geriye
                        # dönük yazıldı
author: afgover         # (v1.15) oturumu kimin yürüttüğü
topics: [mimari, github-api]
artifacts:              # bu oturumda üretilen dosyaların yolları
  - artifacts/S-2026-07-30-altyapi-tasarimi/rapor.md
tasks_touched: [T-001, T-002]   # bu oturumda ele alınan görev ID'leri
---

# Oturum: <başlık>

## Özet
(Oturum kapanırken agent tarafından yazılır: ne konuşuldu, ne kararlaştırıldı,
ne üretildi — 5-10 satır.)

## Kayıt

### [14:05] Kullanıcı
> (kullanıcının mesajı — kısaltılmadan, anlamı bozulmadan)

### [14:07] Agent
(agentın cevabının özü: verilen kararlar, bulgular, yapılan işler. Uzun kod/rapor
çıktıları buraya değil `artifacts/`e gider, buradan link verilir.)
```

Kurallar:
- Oturum **açılır açılmaz** dosya oluşturulur (`status: open`).
- Her kullanıcı mesajı ve her agent cevabı, **cevap verildiği anda** dosyaya eklenir;
  oturum sonuna bırakılmaz.
- Oturum kapanırken `status: closed` yapılır ve `## Özet` doldurulur.
- Bir oturum dosyası kapandıktan sonra değiştirilmez (düzeltme gerekirse yeni
  oturumdan link verilir).
- **(v1.6) Yeniden kurulmuş oturum.** Bir oturum bağlam sıkıştırması yüzünden
  gerçek zamanlı kaydedilemediyse geriye dönük yazılabilir; ama o zaman
  frontmatter'a `reconstructed: true` konur. Bu, "kayıt dışı iş yok" kuralının
  istisnası **değil** — kaydın nasıl üretildiğini dürüstçe işaretlemek içindir:
  geriye dönük yazılmış bir kayıt, gerçek zamanlı kaydın taşıdığı zaman damgası
  doğruluğunu iddia edemez. Zaman damgaları atlanabilir ya da yaklaşık verilir.
  *(Kural `financer_takip`'te doğdu, ana kopyaya oradan alındı — K-025.)*
- **(v1.23) Ara kayıt (30 dakika ritmi).** Açık bir oturumda biriken kayıt
  en geç **30 dakikada bir** güncellenip push'lanır — oturum `open` kalır,
  `## Özet` yine kapanışta yazılır. Bu, "push'lanmamış kayıt yapılmamış
  kayıttır" kuralına bir **zaman sınırı** koyar: sohbet beklenmedik biçimde
  ölürse (bağlam sıkıştırması, kapanan pencere) kaybolan en fazla 30
  dakikadır. `reconstructed: true` istisnası (v1.6) tam bu boşluktan
  doğmuştu; ara kayıt o boşluğu daraltır ve geriye dönük yazma ihtiyacını
  azaltır.
  Aynı ritimde `tasks/inbox/` da kontrol edilir: kullanıcı oturum sürerken
  telefondan görev atabilir ve bunu sohbette söylemek zorunda olmamalı —
  uygulamanın var olma sebebi bu. Ek tetikleyici: kullanıcı **30 dakikadan
  uzun bir aradan sonra** ilk mesajını yazdığında ya da oturum sıfırdan
  başlamadıysa (sıkıştırma sonrası devam), açılıştaki inbox kontrolü
  tekrarlanır.
- **(v1.20) Aynı anda yalnız bir oturum açık olabilir**, o da en yeni tarihli
  olan. Yeni bir oturum açarken daha eski bir oturum `open` duruyorsa önce o
  kapatılır: özeti kendi kaydından türetilir ve `## Özet` içinde **türetildiği
  belirtilir** (yeni bilgi eklenmez).
  Kural, bir oturumun dokuz gün açık kalmasından sonra kondu (L-042). Özeti
  olmayan oturum arayan için yok demektir — sonraki agent oturumları tarar,
  özete bakar, "burada bir şey yok" der. O oturum projenin kurucu kararlarını
  taşıyordu.
  **(v1.34)** `ORTAM.md`'si `projects` diyen hub'da birden çok **thread
  oturumu** aynı anda açık olabilir; bu kural orada yalnız klasik oturumlar
  arasında geçerlidir (§16). `ORTAM.md`'si olmayan hub'da kural aynen
  geçerlidir.
  **(v1.35) Devam oturumu.** Kullanıcının bir sohbetteki ilk mesajı yalnız
  proje adıysa (`sekuvo`, `financer` gibi) bu **"devam edelim"** demektir:
  kullanıcı onu sohbetin başlığı o kelime olsun diye yazar. Açık bir oturum
  varsa **kapatılmaz ve yeni oturum açılmaz**. Kayıt aynı `session.md`'ye
  `### [devam] <YYYY-MM-DD>` başlığıyla sürer. Açık oturum 2 günden
  eskiyse (son commit'ine göre) devam etmeden önce kullanıcıya "bu oturuma
  mı devam, kapatıp yenisi mi?" diye sorulur. Açık oturum yoksa açılış olağan
  şekilde yapılır ve son oturumun kaldığı yer kullanıcıya özetlenir. Tek açık
  oturum kuralı değişmez: devam edilen oturum zaten tek açık oturumdur.

- **(v1.27) Denetim, taramanın kardeşidir.** §12'nin `tarama` kaydı **koda**
  bakar; hub'ın kendisine bakan kontrol ayrıdır ve `AGENT_PROTOCOL.md`
  madde 4b'de tanımlıdır: tekrarlanan ID, `inbox` dışında kalmış
  `id: pending`, özeti boş kapanmış oturum, `result`ı boş kapanmış görev,
  açık kalmış oturum, kaydın kendi commit'inden ileri tarihli olması.
  Hiçbiri düzyazıya bakmaz — kaydı yazan taraf denetlenen tarafın kendisidir.
  Ayrıca **saat**, madde 3'ün zaten yaptığı ağ isteğiyle doğrulanır
  (v1.27, L-052): hub'ın tamamı tarihe bağlı ve yanlış bir saat hub'ın
  içinden görülemez.

- **(v1.28) Açılış tek komuttur, tanım maddededir.** Protokolün açılış
  ölçümleri `tool/acilis.sh` ile tek çağrıda koşulur ve `BACKLOG.md`'ye
  açılışta seçici bakılır (açık maddeler desenle, gövde iş yapmadan önce).
  Gerekçe ölçüldü (A-2026-08-30-001): açılış maliyetinin kaynağı tur sayısı.
  Script maddelerin uygulamasıdır, tanımı değil; koşamayan kontrol elle
  yapılır ve asla "koştu" yazılmaz.

## 3. `artifacts/` — üretilen dosyalar

Oturumlarda üretilen her rapor, plan, analiz, info dosyası buraya kaydedilir:

```
artifacts/<session-id>/<dosya-adi>.md
```

Her artifact dosyasının başında frontmatter bulunur:

```markdown
---
id: A-2026-07-30-001
session: S-2026-07-30-altyapi-tasarimi
type: report            # report | plan | info | analysis | design
title: "GitHub izin modeli araştırması"
created: 2026-07-30T14:20:00Z
---
```

Oturumdan bağımsız, kalıcı referans dokümanlar (mimari kararlar gibi)
`artifacts/reference/` altına konur; frontmatter'da `session: none` yazılır.

### Yazım biçimi (v1.29)

Artifact'ın okunduğu yer **telefondaki uygulama**dır; GitHub ikincildir. Bu
yüzden biçim bir zevk meselesi değil, render'ın koyduğu bir sınır. Sınırlar
`flutter_markdown` 0.7.7 kaynağından **ölçüldü**, tahmin edilmedi:

| Ölçülen sınır | Ekrandaki sonucu |
|---|---|
| Builder'da HTML işleyen kod yok | `<table>`, `<div>`, `<br>` etiketin kendisi olarak görünür |
| `h4`–`h6` gövde metniyle aynı stile düşer | dördüncü seviye başlık, başlık gibi görünmez |
| Kod bloğu sarmaz, yatay kayar | uzun satırın sonu kaydırılmadan görünmez |
| Tablo genişliği içeriğe göre açılır | dar ekranda yatay kaydırma gerekir |

Kurallar bağlayıcıdır; artifact üreten her agent bunlara uyar.

1. **Biçim markdown'dır; HTML yazılmaz.** "HTML gibi okunaklı" olan şey etiket
   değil **düzen**dir: kısa satır, dar tablo, net başlık. HTML yazmak
   okunaklılığı artırmaz, belgeyi ekranda etiket çöplüğüne çevirir.

2. **İskelet sabittir:** frontmatter → `# Başlık` → `## Özet` → gövde
   bölümleri → `## Sonuç`. `## Özet` en çok **beş satır**dır ve üç şeyi
   söyler: ne soruldu, ne bulundu, ne öneriliyor. Telefonda ilk ekran odur;
   raporun tamamı okunmadan da karar verilebilmeli.

3. **Başlık en çok üç seviye:** `#` (yalnız bir kez, belgenin adı), `##`,
   `###`. `####` ve altı gövde metniyle aynı boyutta çizilir — yani başlık
   olmayan bir başlık üretir, belgenin yapısını okunamaz kılar.

4. **Tablo en çok üç sütun, her hücre tek satır (~40 karakter).** Tablo
   yalnızca gerçekten kısa ve aynı türden alanların karşılaştırıldığı yerde
   kullanılır. Daha genişi **listeye** çevrilir: her satır kendi başlığı,
   altında maddeleri. Gerekçe ölçüldü: telefonda gövde genişliği ~45
   karakterdir; yedi sütunlu bir tablo sütun başına üç-dört karaktere iner ve
   her hücre karakter karakter sarar. Yatay kaydırma bunu kurtarmaz, yalnız
   okuma maliyetini satır başına iki geçişe çıkarır.

5. **Hücrenin içine dosya yolu, kod parçası ya da uzun kimlik konmaz.** Yol,
   tablonun altındaki maddeye `dosya.dart:93` biçiminde tek tek yazılır. Tek
   bir yol hücresi, tablonun bütün genişliğini yutar.

6. **Durum ve önem işaretleri ASCII sözlüğünden seçilir; emoji kullanılmaz.**

   | İşaret | Anlamı |
   |---|---|
   | `[BLOKER]` | bu bitmeden ilerlenmez |
   | `[EKSIK]` | var, ama yetersiz ya da riskli |
   | `[TAMAM]` | bitti ve doğrulandı |
   | `[DOGRULANMALI]` | iddia var, ölçüm yok |
   | `[RISK]` | ölçülmüş olumsuz olasılık |
   | `[KARAR]` | kullanıcının kararını bekliyor |

   Gerekçe ölçülmüş bir vakadır: emojiyle işaretlenmiş bir denetim raporu
   kodlaması bozulduğu için ekranda `â` ve boş kutu olarak çıktı; anlamın
   tamamı işaretin içinde olduğundan belge **okunamaz** hâle geldi, yalnız
   çirkinleşmedi. Metin işareti hiçbir kodlamada bozulmaz, aranabilir ve ekran
   okuyucuda okunur. Aynı sebeple gövdede emoji, kutu çizim karakteri ve
   ASCII sanat kullanılmaz.

7. **Satır 80 karakteri geçmez; kod bloğu satırı 72'yi.** Kod bloğu ekranda
   sarmaz, yatay kayar: sığmayan kısım kaydırılmadan görünmez.

8. **Her artifact oturumuna bağlanır:** `session.md`'nin `artifacts:` listesine
   yazılır ve oturum kaydında bağlantıyla anılır. Bağlanmamış artifact, bir
   sonraki oturumda bulunmaz.

9. **Uzun çıktı sohbette bırakılmaz.** Rapor, plan, inceleme, karşılaştırma —
   bir ekranı aşan her üretilmiş metin **önce dosya olur**:
   `artifacts/<session-id>/<ad>.md`. Kullanıcıya bağlantısı verilir, özeti
   (en çok beş satır) sohbette söylenir. Gerekçe yapısal: sohbet hub'a
   girmez, dosya girer — yazılmamış rapor bir sonraki oturumda **hiç
   yaşanmamıştır**.

**Bitmeden önce** (`tool/artifact-lint.sh <dosya>` bu listeyi makinece koşar):

- [ ] frontmatter tam (`id`, `session`, `type`, `title`, `created`)
- [ ] `## Özet` var ve beş satırı geçmiyor
- [ ] `####` ve altı başlık yok
- [ ] tablo üç sütunu, hücre bir satırı geçmiyor
- [ ] emoji yok, işaretler ASCII sözlükten
- [ ] satır 80 karakteri geçmiyor
- [ ] dosya `artifacts/<session-id>/` altında ve `session.md`'ye bağlı

## 4. `tasks/` — görevler

**Durum = klasör.** Görev dosyası yaşam döngüsü boyunca klasör değiştirir:

```
tasks/inbox/     # yeni: kullanıcı (app) veya agent ekledi, henüz ele alınmadı
tasks/active/    # agent ele aldı, üzerinde çalışılıyor
tasks/waiting/   # agent kullanıcıyı bekliyor — top kullanıcıda (v1.4)
tasks/done/      # tamamlandı (arşiv — silinmez)
tasks/events/    # (v1.37) işlenmiş yorum, atama ve (v1.42) işlem olayları (arşiv)
```

> **`waiting/` neden var (v1.4, K-022):** Sözleşme 1.3'e kadar sistem yalnız
> **kullanıcı → agent** yönünü modelliyordu; `inbox` ve `active`'in ikisi de
> "agent ele alacak" demekti. Agent'ın kullanıcıdan beklediği işler (token
> üret, cihazı bağla, karar ver, onayla) yalnızca `BACKLOG.md`'de `(user)`
> etiketiyle duruyordu ve uygulamada hiçbir yerde görünmüyordu — kullanıcı
> ancak sohbette söylenirse haberdar oluyordu. `waiting/`, bu yönü de
> klasörle temsil eder ve "durum = klasör" ilkesini korur.
>
> Ölçek ayrımı: `waiting/` **somut ve kısa vadeli** işler içindir ("token
> üret"). Yol haritası ölçeğindeki kullanıcı işleri (`(user)` maddeleri,
> örn. "bir hafta gerçek kullanım") `BACKLOG.md`'de kalır.

Dosya adı: `<YYYY-MM-DD>-<slug>.md` (örn. `2026-07-30-market-listesi.md`).

Görev şeması:

```markdown
---
id: T-001                    # benzersiz, artan; agent atar. App geçici olarak
                             # id: pending yazar, agent ilk işleyişte gerçek ID verir.
title: "Market listesi hazırla"
created_by: user             # user | agent
created: 2026-07-30T14:05:00Z
updated: 2026-07-30T16:00:00Z
priority: normal             # low | normal | high | urgent
category: gorev              # varsayılanlar: gorev, arastirma, gelistirme, hata,
                             # fikir, yorum, duzeltme, tartisma (son üçü v1.5) —
                             # serbest değer de geçerli (kullanıcı tanımlı).
                             # App, seçim listesini varsayılanlar + mevcut
                             # görevlerde geçen kategorilerden türetir. (v1.1)
tags: []
session: none                # ele alındığı oturumun ID'si (agent doldurur)
result: none                 # tamamlanınca: sonucun 1 satır özeti veya artifact linki
author: afgover              # (v1.15) kaydı oluşturan GitHub hesabı
for: mehmet                  # (v1.15) yalnız waiting/: kimden bekleniyor
assignee: afgover            # (v1.15) active/'e alan kişi
due: 2026-11-15              # (v1.41) isteğe bağlı: dışarıdan konmuş son
                             # tarih (YYYY-MM-DD) — bkz. "Son tarih"
via: asistan                 # (v1.41) yalnız asistanın kullanıcı adına
                             # yazdığı kayıtta (§17); (v1.42) `merkez`:
                             # Merkez'in yazdığı kayıtta
uid: 01JCXK3M9V6R2T8Y4QW7N5B0FH   # (v1.42) isteğe bağlı kalıcı kimlik (ULID)
actor: "ayse"                # (v1.42) Merkez kaydında işlemi yapan
closed_as: done              # (v1.42) yalnız done/: done | cancelled
defer_until: 2026-12-01      # (v1.42) isteğe bağlı: o güne kadar gündemden
                             # düşer — bkz. "Görev işlemleri"
topic: hukuk                 # (v1.43) isteğe bağlı: yönetim başlığı — bkz. "Konu"
# Karar alanları (v1.42: recommended, importance, blocks, reversible,
# involves, asked_by, effort, supersedes) — bkz. "Karar kaydı"

# --- Bağlam alanları (v1.5) — yalnızca bir belgeden seçilerek üretilmiş
# kayıtlarda bulunur; normal görevlerde hiç yazılmaz. Üçü birlikte anlamlıdır.
source: hub/sessions/2026-08-01-x/session.md   # kaydın bağlı olduğu belge
quote: "işaretlenen metnin tamamı"             # o belgeden birebir alıntı
mark: highlight              # highlight (sarı) | underline (kırmızı) |
                             # comment (yeşil, v1.8) | bookmark (mavi, v1.12)
                             # — belgede nasıl çizilecek
---

# <başlık>

## İstek
(Kullanıcının/agentın görev tanımı.)

## Notlar
(Agent'ın çalışma notları — durum güncellemeleri tarihli satırlar halinde eklenir.)
```

Kurallar:
- **App yalnızca `tasks/inbox/`'a yazar**; başka klasöre dokunmaz. Bu, v1.4'te
  de değişmedi: kullanıcı bekleyen bir işi bitirdiğinde app o dosyayı
  taşımaz, **inbox'a bir bildirim görevi** yazar (aşağıya bakın).
- **(v1.7) App, `inbox/`'ta duran ve kendi yazdığı bir kaydı silebilir.**
  Yalnız oradaki: agent kaydı `active/`e almışsa app ona dokunamaz — o iş
  artık ele alınmıştır ve sessizce yok etmek agent'ın çalışmasını çöpe atardı.
  Bu, R-001'in yumuşatılması değil sınırının aynı kalmasıdır: app'in
  dokunduğu tek klasör hâlâ `inbox/`. Gerekçe: kullanıcı yanlışlıkla koyduğu
  bir işareti geri alabilmeli; bunun için agent'a görev açmak, tek dokunuşluk
  bir hatayı iki tarafın işine çevirirdi (K-026).
- Klasörler arası taşımayı yalnızca agent yapar
  (`inbox → active → waiting → active → done`; sıra bunlarla sınırlı değil,
  ama her geçişi agent yapar). **Tek istisna (v1.42):** hub'ın `ORTAM.md`'de
  beyan ettiği görev işleyici, yalnız "Görev işlemleri"nde tanımlı geçişleri
  yapar.
- Taşıma = eski yolu silme + yeni yola yazma (Contents API'de iki çağrı);
  commit mesajı: `task(T-001): active → done`.
- `done/` içindeki dosyalar silinmez; yılda bir `done/arsiv-<yil>/` altına
  toplanabilir.

### Kimlik (v1.15)

Tek kullanıcılı hub'da "kim" sorusunun cevabı belliydi ve şemada yeri yoktu.
Birkaç kişi aynı hub'ı kullandığında bu boşluk karmaşanın asıl kaynağı olur:
`created_by` bir **rol**dur (`user`/`agent`), kimlik değil.

| Alan | Nerede | Anlamı |
|---|---|---|
| `author` | görev, not, oturum | Kaydı oluşturan GitHub hesabı |
| `for` | yalnız `waiting/` | İşin **kimden** beklendiği |
| `assignee` | `active/` | İşi üstlenen kişi |

Kurallar:

- **Üçü de isteğe bağlıdır ve yokluğu hata değildir.** Tek kullanıcılı dönemde
  yazılmış her kayıtta yoklar; geriye dönük doldurulmazlar. Yokluk
  "bilinmiyor" demektir.
- `for` yazılmamış bir `waiting/` görevi **herkesi** bekler. Aksi hâlde eski
  görevler kimsenin görmediği bir kuyruğa düşerdi.
- `assignee`, `inbox/` → `active/` taşımasıyla **aynı anda** yazılır. Taşıma
  zaten atomik olduğu için ayrı bir kilit gerekmez: aynı dosyayı iki kişinin
  taşıması git'te çakışmadır.
- Uygulama `author`ı token'ın sahibinden okur (`/user` → `login`) ve **hangi
  repoya yazıyorsa o bağlantının** kimliğini kullanır. Okunamazsa alan hiç
  yazılmaz — çalışan bir bağlantı kimlik yüzünden reddedilmez.
- Aynı token'ı iki kişi paylaşırsa kimlikler tek kişiye çöker. Bu, herkesin
  kendi token'ını üretmesi için ayrı bir gerekçedir (R-005).

### ID'ler ve eşzamanlılık (v1.15)

Bütün ID'ler (`T-`, `B-`, `L-`, `SK-`, `R-`, `SEC-`, `K-`, `A-`) tekil
sayaçtır. İki agent aynı anda çalışırsa ikisi de aynı numarayı seçer ve
dosyalar farklı olduğu için **git bunu çakışma saymaz**: hiçbir şey hata
vermez, iki kayıt aynı ID'yi taşır.

Sözleşme bu çakışmayı imkânsız kılmaz — ID biçimini değiştirmek (kullanıcı
öneki, rastgele ID) bugüne kadarki yüzlerce atfı ikinci sınıfa düşürürdü.
Bunun yerine **görünür** kılar:

- Agent ID atamadan hemen önce `git pull --rebase` yapar, attıktan hemen sonra
  push eder (`AGENT_PROTOCOL.md`).
- Hub'ı okuyan bir test tekrarlı ID tanımını yakalar; düzeltmesi birini yeniden
  numaralandırmaktır.

### Son tarih (v1.41)

`due`, işin **dışarıdan konmuş** bir son tarihi olduğunda yazılır: vergi
beyanı, sertifika bitişi, mağaza incelemesi, ödeme günü. Düzyazıda kalan bir
tarihi hiçbir araç göremez; alan asistanın (§17) "yaklaşanlar" listesini
besler. Biçim gün düzeyindedir (`YYYY-MM-DD`), çünkü dış takvimler saat değil
gün verir.

- Dilek ya da tahmin tarihi yazılmaz. Her işe tarih konursa alan gürültüye
  döner ve gerçek son tarihi gömer.
- Alan isteğe bağlıdır; yokluğu "son tarih yok" demektir. Eski görevlere
  geriye dönük yazılmaz.
- Son tarih değişirse alan güncellenir, eski tarih `## Notlar`a tarihli bir
  satırla düşülür.

### `waiting/` kullanımı

**Agent, bir görevi ancak kullanıcıdan somut bir şey beklerken `waiting/`e
taşır** ve `## Notlar`a ne beklediğini tek satırda yazar. Beklenen şey
belirsizse görev `active/`te kalır — "belki kullanıcı bir şey yapar" durumu
`waiting/` değildir.

#### Seçenekli bekleme (v1.12)

Bekleyen her iş "yap ve haber ver" değildir; çoğu zaman agent'ın beklediği şey
bir **karar**dır ("hangisini yapalım?"). Sözleşme 1.11'e kadar kullanıcının
tek cevabı "Yaptım" düğmesiydi ve bir soruya verilecek karşılığı yoktu —
kullanıcı ya sohbete dönmek zorunda kalıyordu ya da cevap hiç kaydedilmiyordu.

Agent, `waiting/` görevine iki alan ekleyerek seçenek sunar:

```yaml
options: ["Fine-grained token üreteceğim", "Klasikle devam", "Sonra bakalım"]
multi: false                 # true → birden çok seçenek işaretlenebilir
```

Kurallar:

- `options` **agent tarafından** yazılır; app bu alanı değiştirmez.
- `options` yoksa davranış 1.11'deki gibidir: tek bir "Yaptım" düğmesi.
  Eski görevler olduğu gibi çalışmaya devam eder.
- `options` varsa "Yaptım" **gösterilmez**: agent bir soru sormuştur, cevabı
  "yaptım" değil seçimdir.
- Kullanıcı seçimin yanına **her zaman** isteğe bağlı bir açıklama
  yazabilir ("Hayır, çünkü…"). Seçenek listesi cevabı makinece okunur
  kılar, serbest metin ise listede olmayan durumu söyleyebilmek içindir;
  ikisi birbirinin yerine geçmez.
- Cevap verildiğinde soru **kapanır**: app aynı görev için ikinci bir cevap
  göndermez. Konuşmanın devamı gerekiyorsa agent yeni bir `waiting/` görevi
  açar — bir görev = bir soru.

Kullanıcı işi bitirdiğinde (ya da soruyu cevapladığında) app `tasks/inbox/`'a
şu şemada bir bildirim görevi yazar:

```markdown
---
id: pending
title: "<orijinal başlık> — yapıldı"
created_by: user
category: gorev
tags: [waiting-done]
...
---

## İstek
`tasks/waiting/<dosya>.md` (T-00X) görevinde beklenen iş yapıldı.

- **Repo:** `afgover/<proje>_takip`
```

Seçenekli bir soruya cevap verildiğinde aynı şema, `tags: [waiting-answer]`
ve başlıkta "— cevaplandı" ile gider; gövde seçimi ve varsa açıklamayı taşır:

```markdown
## İstek
`tasks/waiting/<dosya>.md` (T-00X) görevindeki soru cevaplandı.

- **Repo:** `afgover/<proje>_takip`
- **Seçim:** Fine-grained token üreteceğim
- **Açıklama:** Bu hafta içinde üretirim.
```

> **Bildirim hedef hub'ını kendisi söyler (v1.24).** `Repo` satırı bildirimin
> ait olduğu hub'dır. Yol hub-göreli, task ID hub başına — ikisi de hub'ı
> tanımlamaz; yanlış hub'a düşmüş bir bildirim ancak bu satırla teşhis edilir.
> Bu gerçekten yaşandı: uygulamanın kuyruğu üç bildirimi `financer_takip`e
> düşürdü ve ID'ler (`T-008`, `T-009`) oradaki görevlerle çakıştığı için az
> kalsın yanlış görevler kapatılıyordu (goverco L-009).
> **Agent kuralı:** bildirimi kapatmadan önce `Repo` satırının kendi hub'ı
> olduğunu doğrula. Değilse **dokunma** — kullanıcıya söyle. Satır yoksa
> (v1.24 öncesi bildirim) dosya adını kendi `waiting/` klasöründe ara;
> ID'ye güvenme.

Agent bu bildirimi gördüğünde asıl görevi `waiting/` → `done/` taşır (ya da iş
devam ediyorsa `active/`e alır) ve bildirim görevini `done/`a kapatır.
Bildirimin ayrı bir görev olmasının nedeni R-001: app'in yazma alanı tek
klasördür ve bu garanti derleme zamanı sabitidir.

> **Aynı soruya birden çok cevap (v1.41).** Cevap birden çok yoldan
> gelebilir: iki cihazdaki uygulama, thread (§16), asistan (§17). Uygulama
> tekrarı yalnız kendi cihazında engeller. Agent bir cevabı işlerken inbox'ta
> aynı `target`'a ait başka bir cevap ya da "yapıldı" bildirimi görürse:
> seçimler aynıysa biri işlenir, öteki aynı commit'te `done/`a kapanır
> (`result: tekrar`); farklıysa **hiçbiri uygulanmaz** ve kullanıcıya
> hangisinin geçerli olduğu sorulur. Sessizce birini seçmek, kullanıcının
> vazgeçtiği bir kararı uygulamak olabilir.

### Karar kaydı (v1.42)

1.41'e kadar bekleyen kararlar serbest biçimde yazılıyordu: önemi, son
tarihi, neyi durdurduğu ve geri alınıp alınamayacağı kayıtta yoktu. Birden
çok hub'ı okuyan bir okuyucu (asistan §17, Merkez) kararları bu yüzden tek
bir sıraya dizemiyordu. *Ölçülen vaka:* on iki hub'da 117 bekleyen soru,
62'si 30 günden eski (§17). Bu bölüm bir karar biçimi, ondan türeyen öncelik
puanı, ek bilgi isteme ve aynı sorunun yinelenmesi kurallarını getirir.
Hepsi geriye uyumludur: `options` düz liste kalır, yeni alanları bilmeyen
okuyucu onları yok sayar (R-008).

**Karar**, `tasks/waiting/` altında `category: karar` taşıyan görevdir.

| Alan | Zorunlu | Anlamı |
|---|---|---|
| `category: karar` | evet | Dosyayı karar destesine sokar |
| `options` | evet | Seçenek adları, en çok 4 (v1.12) |
| `recommended` | evet | Ajanın önerdiği seçenek, `options`'taki metnin aynısı |
| `importance` | evet | `kritik` \| `yuksek` \| `orta` \| `dusuk` |
| `due` | hayır | Dışarıdan konmuş kesin tarih (v1.41) |
| `blocks` | evet | Karar gelmeden duran işler: görev kimlikleri (`[T-12, B-40]`), `proje` ya da `yok` |
| `reversible` | evet | `evet` \| `zor` \| `hayir` |
| `for` | evet | Kararı verecek kişi (v1.15) |
| `involves` | hayır | Etkilenen ya da görüşü alınacak kişiler ve ajanlar |
| `asked_by` | evet | Soruyu açan: `ajan:<ad>` ya da kişi |
| `effort` | hayır | Cevap için tahmini süre: `30sn` \| `5dk` \| `masa` |
| `supersedes` | hayır | Bu kararın yerine geçtiği eski kararlar: `[T-5]` ya da `[T-3, T-5]` (aşağıda "Seri") |

- Değerler **sabit belirteçtir**, hub diline çevrilmez (`priority` gibi):
  hub'lar arası aynı puan ancak aynı belirteçle hesaplanır.
- `priority` karar kaydında `importance`'tan türetilir ve eski okuyucular
  için yazılmaya devam eder: kritik→`urgent`, yuksek→`high`,
  orta→`normal`, dusuk→`low`.

#### Gövde

```markdown
# <başlık>

## Soru
<tek cümle, soru işaretiyle>

## Bağlam
<ne oldu, neden şimdi soruluyor; en çok beş satır>

## Seçenekler

### <options'taki ad, birebir>
- **Ne olur:** ...
- **Maliyet:** ... (emek, para, süre)
- **Risk:** ...
- **Geri alınır mı:** ...
- **Kimi etkiler:** ...

(her seçenek için bir kart)

## Öneri
<recommended>: <tek paragraf gerekçe>

## Kaynaklar
- <belge, PR, log bağlantıları> (isteğe bağlı)

## Ek bilgi
### <YYYY-MM-DD HH:MM> — <istenen>
<ajanın cevabı> (yalnız ek bilgi istendiğinde eklenir)
```

#### Önem

- **kritik:** güvenlik, para kaybı, canlı sistem ya da yasal süre.
- **yuksek:** bir projenin ana yolu ya da dış taraf (mağaza, müşteri)
  bekliyor.
- **orta:** bir iş duruyor ama proje yürüyor.
- **dusuk:** tercih, iyileştirme; beklese de olur.

#### Biçim denetimi

Zorunlu alanı eksik, `recommended`'ı `options`'ta olmayan, `## Soru`,
`## Bağlam` ya da `## Öneri` bölümü ya da bir seçeneğinin kartı eksik olan
karar **commit'lenmez**. Ajan commit'ten önce
`tool/audit.sh --karar <dosya>` koşar (betik `afgover/takip`
klonundadır; yoksa bu liste elle geçilir ve koşulamadığı kayda yazılır).
Hub denetimi (`tool/audit.sh`) aynı kuralı 1.42'den sonra açılmış her
karara uygular; daha eskiler G-002 kapsamıdır (§13).

#### Ajan kendisi karar verir

`reversible: evet` ve `importance: dusuk` olacak bir konuda ajan soru
açmaz: kendisi karar verir ve kararı `notes/`a `tags: [ajan-karari]` ile
yazar. Brifing bunları "verdiğim kararlar" diye gösterir; kullanıcı itiraz
ederse ajan geri alır.

#### Öncelik puanı ve etkin son tarih

Puan kayda yazılmaz; her okuyucu kayıttan hesaplar.

| Önem | Süre | W |
|---|---|---|
| kritik | 2 gün | 8 |
| yuksek | 7 gün | 4 |
| orta | 14 gün | 2 |
| dusuk | 30 gün | 1 |

```
etkin son tarih = min(due, başlangıç + süre(importance))
P = W × U × B × Y
U = 1 + 3 × clamp(1 − kalan_gün / süre, 0, 1.5)
B = 1 (blocks: yok ya da yazılmamış) | 1.5 (görev kimlikleri) | 2 (proje)
Y = 1 + min(yaş_gün / 60, 0.5)
```

- Günler UTC takvim günüdür. **Başlangıç** kararın `created` günüdür;
  karar bir serinin lideriyse serinin ilk üyesinin `created` günü.
  `yaş_gün` başlangıçtan bugüne, `kalan_gün` bugünden etkin son tarihe.
- `importance` taşımayan (1.42 öncesi) karar `priority`'den sayılır
  (`urgent`→kritik, `high`→yuksek, `normal` ya da yok→orta,
  `low`→dusuk); başlangıcı **2026-11-08**'dir — her hub ve her okuyucu
  için aynı gün, yoksa iki okuyucu aynı karara farklı puan verir.
- **Günlük deste:** puana göre ilk 5 karar; `kritik` olanlar sınırdan
  bağımsız destededir.
- İki okuyucu farklı "ilk 5" gösterirse deste güvenini kaybeder. Ortak
  test vektörleri: `afgover/merkez`
  `src/hubs/__fixtures__/decision-score-vectors.json`.

#### Ek bilgi isteme

Kullanıcı karar vermeden önce bir şey sorabilir. Uygulama, asistan ya da
Merkez inbox'a `tags: [waiting-info]` ile yazar (§4 bildirim şeması,
`target` dolu):

```markdown
## İstek
`tasks/waiting/<dosya>.md` (T-00X) kararı için ek bilgi istendi.

- **Repo:** `afgover/<proje>_takip`
- **İstenen:** <kullanıcının sorusu>
```

Ajan karar dosyasına tarihli bir `## Ek bilgi` girdisi ekler, gerekirse
seçenek kartlarını günceller ve `updated`'ı yazar; karar `waiting/`te
kalır. Bildirim `done/`a kapanır.

#### Seri ve `supersedes`

Cevap gelmeden aynı soru yeniden sorulduğunda (soru değişmiş olsa da) ajan
yeni karara `supersedes:` yazar. Eski kararı kendisi kapatmaz; seri cevapla
kapanır (aşağıda).

Aynı hub'da şu kararlar bir **seri**dir:

- `supersedes` ile bağlananlar;
- `supersedes` olmasa da seçenekli olup başlığının sıra numarası atılmış
  hâli (`Bildirim denemesi 6: …` → `bildirim denemesi: …`; `B-298` gibi
  kimlikler ve yıllar atılmaz), seçenek kümesi ve `## Soru` metni aynı
  olanlar.

Serinin en yenisi (`created`, eşitse görev numarası) **lider**dir: destede
yalnız o durur, "N. kez soruldu" diye anılır, yaşı ve süresi serinin ilk
üyesinden sayılır. Ortak test vektörleri: `afgover/merkez`
`src/hubs/__fixtures__/decision-series-vectors.json`.

#### Kapanış: yinelenen ve geçersiz

- Lider cevaplanınca cevabı yazan araç (uygulama, asistan, Merkez),
  liderden **eski** bekleyen her üye için aynı seçimle ayrı bir
  `waiting-answer` yazar; açıklama satırı: `Yinelenen soru: T-6 ile aynı;
  T-6'ya verilen cevap uygulanır, bu kayıt kapatılabilir.` Ajan bunları
  olağan cevap gibi işler ve eski kaydı `done/`a taşır. Liderden **sonra**
  sorulan üye kapatılmaz: cevaptan sonra yeniden sormak yeni cevap
  istemektir.
- Kullanıcı bir kararı "geçersiz say"arsa seçimsiz bir `waiting-answer`
  gelir: `Geçersiz: bu karar artık gerekmiyor, kapatılabilir.` Ajan kaydı
  `result: gecersiz` ile `done/`a taşır.

#### Bayatlık — yalnız okuyucuda

Okuyucu şu kararı "hâlâ geçerli mi?" diye işaretler; işaret kayda
yazılmaz: yerine yenisi geçmiş (seride lider değil); etkin son tarihi
kendi süresi kadar geçmiş; `blocks` ile beklettiği görevlerin hepsi
`done/`da.

### Yorum ve atama — olay dosyaları (v1.37)

Birden çok kişi aynı hubda çalışırken iki şey gerekiyor: bir görev üzerine
konuşmak ve bir işi birine vermek. App var olan dosyayı değiştiremez (R-001);
ikisi de bekleyen soruya cevapla aynı yoldan, `tasks/inbox/`a yazılan yeni
bir dosyayla — **olay dosyası** — yapılır. Olay bir görev değildir: listede
görünmez, ID almaz, hedefine işlenir.

```markdown
---
id: pending
title: "Yorum: <hedef görevin başlığı>"
created_by: user
author: fatih
tags: [comment]                      # ya da [assign]
target: 2026-10-15-kira-odemesi.md   # hedef görevin dosya adı
assignee: fatih                      # yalnız [assign]: işi kime veriyor
...
---

## Yorum
Ev sahibi IBAN'ı değiştirdi, yenisi notlarda.
```

- **`target` dosya adıdır; yol ya da ID değil.** Görev `inbox/`dan `active/`e
  taşınınca yolu değişir, adı değişmez; app'in açtığı görevin ise henüz ID'si
  yoktur. Alan isteğe bağlı ve yeni (R-008); bekleyen soruya cevaplar da
  bundan sonra `target` taşır.
- **Agent olayı hedefe işler ve arşivler, tek commit'te:**
  - `comment`: hedef görevin sonundaki `## Yorumlar` bölümüne (yoksa açılır)
    `### [YYYY-MM-DD HH:MM] @author` başlığı ve yorum metni eklenir. Saat
    olayın `created` alanından alınır.
  - `assign`: hedefin `assignee` alanı yazılır; hedef `inbox/`daysa
    `active/`e taşınır.
  - Olay dosyası `tasks/events/`e taşınır — `done/`a değil: Tamamlananlar
    görevlerin listesidir, yorumlarla dolmamalı.
  - Hedef bulunamazsa olay yine `tasks/events/`e taşınır, `result` alanına
    nedeni yazılır ve kullanıcıya söylenir.
- **App olayı işlenmesini beklemeden gösterir.** İşlenmemiş olaylar hedef
  görevin üstüne bindirilir: yorum akışta, atama sorumlu olarak "işlenmeyi
  bekliyor" işaretiyle. Ajan hiç çalışmasa da ekipteki herkes görür; ajanın
  işi kaydı kalıcı ve tek yerde toplamak.
- Aynı göreve birden çok atama olayı varsa geçerli olan, `created` tarihi en
  yeni olandır.

### Konu — yönetim başlığı (v1.43)

Merkez kullanan kullanıcının proje panosu her projeyi yönetim başlıklarına
böler ve her başlıkta açık konuları sırayla gösterir; kişilere yetki de
proje × başlık düzeyinde verilir (asistan K-019, K-021). Bunun için açık
kayıt hangi başlığa ait olduğunu taşır. Alan **isteğe bağlıdır**: Merkez
kullanmayan hub yazmak zorunda değildir, bilmeyen okuyucu yok sayar (R-008).

| Değer | Başlık |
|---|---|
| `guvenlik` | Güvenlik |
| `hukuk` | Hukuk ve uyum (KVKK, sözleşmeler, mağaza beyanları) |
| `destek` | Destek/CRM |
| `arge` | Ar-Ge (araştırma, deney, doğrulama) |
| `altyapi` | Altyapı ve yedek |
| `finans` | Finans/muhasebe |
| `reklam` | Pazarlama/reklam |
| `sosyal` | Sosyal medya |
| `urun` | Ürün geliştirme (özellik, hata, sürüm işi) |
| `atanmamis` | Henüz atanmadı |

- **Tek değer.** Kayıt bir ana başlık taşır; ilgili başka başlık metinde
  anılır. Gerekçe yetki: kayıt iki başlıkta olsa, yalnız birine yetkisi olan
  kişinin onu görüp görmeyeceği belirsiz kalırdı.
- **Nerede:** görev frontmatter'ında `topic:` (alan adı kuralı gereği
  İngilizce); `SECURITY.md` kaydında `- **Konu:**` satırı (İngilizce hub'da
  `- **Topic:**`; yoksa `guvenlik` sayılır); `BACKLOG.md` maddesinde satır
  sonunda `[konu: hukuk]` (İngilizce hub'da `[topic: hukuk]`; yoksa
  `atanmamis`).
- **Değerler dilden bağımsızdır:** tablodaki tanıtıcılar her hub'da aynen
  yazılır (Merkez'in `result` sözcükleri gibi); ekranda dile göre ad gösterilir.
- **Kim yazar:** yeni kaydı açan ajan, emin olduğunda. Emin değilse
  `atanmamis` yazar; tahmin etmez. Kullanıcı ya da yetkili kişi başlığı
  Merkez'den değiştirir (`op: topic`, aşağıda).
- **Okuma:** listede olmayan değer `atanmamis` sayılır ve uyum raporunda
  anılır; okuyucu düzeltmez (§17).
- **Yetki:** başlığı atanmamış kayıt yalnız o projede "tüm başlıklar"
  yetkisi olan kişiye görünür. Başlık bu yüzden görünürlüğü belirler;
  atanmamış bırakmak kaydı gizler, yanlış atamak başkasına açar.

### Görev işlemleri — `op` olayları ve görev işleyici (v1.42)

Merkez (çok kullanıcılı arka uç, uygulamanın sunucu karşılığı) uygulamadan
gelen görev düzenleme, kapatma, iptal, yeniden açma ve ertelemeyi hub'a
yazar. 1.37'nin olay yolu yalnız yorum ve atamayı taşıyordu ve klasörler
arası taşımayı yalnız ajan yapıyordu. Bu bölüm işlemleri **olay** olarak
tanımlar ve hub isterse onları ajanın yerine uygulayacak bir **görev
işleyici** beyan etmesine izin verir. Hepsi isteğe bağlıdır: bilmeyen
okuyucu yok sayar, işleyici beyan etmeyen hub'a yalnız yeni bir olay türü
gelir (R-008).

| Alan | Nerede | Anlamı |
|---|---|---|
| `via: merkez` | Merkez'in yazdığı her kayıt | Kaynağı uygulamadan ve asistandan ayırır (§17) |
| `actor` | olay; işlenen görevin notu | İşlemi yapanın tanıtıcısı. `author` GitHub hesabıdır; Merkez üyesinin GitHub hesabı olmayabilir (sahipte ikisi aynı) |
| `request_id` | olay | İstemcinin ürettiği istek kimliği (`[A-Za-z0-9_-]`, 16–64). Aynı kimlikle gelen ikinci istek yeni dosya üretmez, yeniden uygulanmaz |
| `uid` | görev | Kalıcı kimlik (ULID); görevi açan yazar, değişmez. Numara verilmeden önce de görevi tek anlamlı gösterir. `target` yine dosya adıdır (v1.37) |
| `op` | olay, `tags: [op]` ile | `edit` \| `close` \| `cancel` \| `reopen` \| `defer` \| (v1.43) `topic` |
| `base` | olay | İsteğe bağlı: hedefin istemcinin bildiği blob SHA'sı |
| `closed_as` | `done/`daki görev | `done` \| `cancelled`; yokluğu `done` demektir. İptal için klasör açılmaz, "durum = klasör" korunur |
| `defer_until` | görev | `YYYY-MM-DD`. `due`'dan ayrıdır: dış son tarih değil, "o güne kadar bakma". Görev klasör değiştirmez; okuyucular o güne kadar onu gündem listelerinden (Bugün, brifing) düşürür, gün gelince geri döner |

Olay dosyası (`tasks/inbox/`a ya da işleyici varsa doğrudan
`tasks/events/`e yazılır; 1.37 olayları gibi görev değildir, ID almaz):

```markdown
---
id: pending
title: "İşlem (close): 2026-11-01-yedek-bolgesi.md"
created_by: user
created: "2026-11-09T18:40:00Z"
updated: "2026-11-09T18:40:00Z"
tags: [op]
op: close
target: 2026-11-01-yedek-bolgesi.md
request_id: req_0123456789abcdef
actor: "afgover"
via: merkez
result: "uygulandi T-12 active → done"   # işlendikten sonra
---

# İşlem: close

- **Gerekçe:** Avrupa seçildi
```

`edit` gövdesi değişen her alan için bilinen ve istenen değeri taşır
(`- **priority:** "high" → "low"`); `defer` ise
`- **defer_until:** 2026-12-01`. (v1.43) `topic` ise
`- **topic:** "atanmamis" → "hukuk"`; hedef görev değil de güvenlik kaydı ya
da backlog maddesiyse `target` `SECURITY.md#SEC-012` ya da `BACKLOG.md#B-301`
biçimindedir.

**Geçişler** — işleyici de ajan da aynı kuralla uygular:

| İşlem | Ne yapar |
|---|---|
| `edit` | Yalnız `title`, `priority`, `category`, `due`, `defer_until`, `assignee` |
| `close` | → `done/`, `closed_as: done`, gerekçe varsa `result` |
| `cancel` | → `done/`, `closed_as: cancelled`, `result` gerekçe ya da `iptal` |
| `reopen` | `done/` → `active/`, `closed_as` kaldırılır |
| `defer` | `defer_until` yazılır, klasör değişmez |
| `topic` | (v1.43) görevde `topic:`, güvenlik kaydında `- **Konu:**`, backlog maddesinde `[konu: …]` yazılır; karşılaştır-ve-yaz `edit` gibi; klasör değişmez |

- **Karşılaştır-ve-yaz (`edit`):** her alanın güncel değeri olaydaki
  bilinen değerle aynıysa yazılır; zaten istenen değerdeyse dokunulmaz;
  ikisinden de farklıysa **çakışma** — olay uygulanmaz. Çakışmanın ölçüsü
  alan karşılaştırmasıdır, `base` değil: blob SHA dosyanın tamamına
  bağlıdır ve ajanın ilgisiz bir not satırı da onu bozar.
- **Tekrar zararsızdır:** kapalı göreve aynı `close`, açık göreve
  `reopen`, aynı tarihe `defer` hiçbir şey yazmaz. Kapalı bir görevi farklı
  biçimde kapatmak (`done` ↔ `cancelled`) çakışmadır.
- Uygulanan her işlem görevin `updated`'ını yazar ve `## Notlar`a tarihli
  satır ekler: `- [YYYY-MM-DD HH:MM] @<actor>: kapattı — <gerekçe>`.
- Alt görev ve bağımlılık (`parent`, `depends_on`) bu sürümde yoktur.

**Kim uygular:**

- **Beyan yoksa** (varsayılan) `op` olayını ajan işler: hedefe uygular,
  `result` yazar ve olayı `tasks/events/`e taşır — yorum ve atama gibi,
  kullanıcının talimatını beklemeden. Emin olamazsa kullanıcıya sorar.
  Çakışmada olay `result: cakisma` ile `tasks/events/`e alınır ve iki değer
  kullanıcıya söylenir. 1.42'yi bilmeyen bir uygulama inbox'taki olayı
  görev gibi gösterebilir; ajan işleyince kaybolur.
- **Beyan varsa:** hub `ORTAM.md`'de `**Görev işleyici:** merkez` satırını
  taşır (İngilizce hub'da `**Task processor:** merkez`, §16). Beyan işleyicinin o hub'da çalışmasının **hub tarafındaki**
  ön koşuludur; işleyici kendi tarafında da açılmadıkça çalışmaz (Merkez'de
  proje başına, varsayılan kapalı). Beyan her işlemde yeniden okunur;
  satır kaldırılınca işleyici durur. İşleyici:
  - yalnız yukarıdaki geçişleri yapar; yalnız `tasks/` altındaki durum
    klasörlerine ve `tasks/events/`e yazar;
  - görev değişikliğini (gerekiyorsa taşımayı) ve olay kaydını **tek
    commit**'te yazar; olay inbox'tan geçmez, doğrudan `tasks/events/`e
    `result: uygulandi <T-n> <eski> → <yeni>` ile girer;
  - commit'i okuduğu uca bağlar (dal zorla güncellenmez); arada push olduysa
    yeniden okur ve dener;
  - `id: pending` göreve numarayı kendisi verir (hub'daki en büyük `T-` +
    1). Ajanla aynı numarayı seçme yarışı böylece git'te reddedilen bir
    commit olarak görünür, sessiz çakışma olmaz;
  - çakışmada yazmaz; Merkez kullanıcıya iki değeri gösterir;
  - commit mesajı: `task(T-12): active → done (merkez)`; klasör değişmezse
    `task(T-12): düzenlendi (merkez)` ya da `task(T-12): defer (merkez)`
    (§8).

  Ajan `tasks/events/`teki `via: merkez` kayıtlarını işlenmiş sayar ve
  onlara dokunmaz. Beyanlı hub'da inbox'a yine de bir `op` olayı düşerse
  (işleyici o an kapalıydı) ajan onu beyansız hub'daki gibi işler.

R-001 değişmez: uygulama yine yalnız `tasks/inbox/`a (ve `notes/`a) yazar.
İşleyici uygulama değildir; hub'ın kendi beyanıyla yetkilendirdiği ve
yalnız tanımlı geçişlerde ajanın yerine geçen bir yazardır.

### Belgeden seçilerek üretilen kayıtlar (v1.5, K-023)

Kullanıcı uygulamada herhangi bir belgede (oturum, rapor, bilgi tabanı, görev,
yol haritası) bir metin seçip **kayıt oluşturabilir**. Oluşan şey yine normal
bir görevdir — R-001 gereği `tasks/inbox/`'a yazılır — ama üç ek alan taşır:

| Alan | Anlamı |
|---|---|
| `source` | Kaydın bağlı olduğu belgenin hub içindeki yolu |
| `quote` | O belgeden **birebir** alıntı; işaretin yeri bununla bulunur |
| `mark` | `highlight` (sarı), `underline` (kırmızı), `comment` (yeşil) veya `bookmark` (mavi, v1.12) |

`category` kaydın **ne olduğunu** söyler: `gorev` (yapılacak iş), `yorum`,
`duzeltme` (yanlış olduğu düşünülen yer), `tartisma` (açık soru) ya da serbest
bir değer.

**İşaret kayıttan türer, ayrıca saklanmaz.** Uygulama bir belgeyi çizerken o
belgeyi `source` alan kayıtları bulur ve `quote` metnini belgede işaretler.
Böylece işaret ile kayıt hiçbir zaman ayrışamaz: kayıt silinirse işaret de
gider, kayıt başka cihazda görünürse işaret de görünür.

Kurallar:
- `quote` belgede bulunamazsa işaret çizilmez; **kayıt yine geçerlidir** ve
  listelerde görünür. Belge değişmiş olabilir — bu beklenen bir durumdur.
- Aynı belgede birden çok kayıt olabilir; her biri kendi `quote`'unu işaretler.
- Agent bu kayıtları normal görev gibi ele alır: ID atar, `active`'e taşır,
  `result` yazar. `duzeltme` kayıtlarında düzeltme yapıldıysa `source`
  belgesinin kendisi de güncellenir.

**Not, görev değildir (v1.9).** Kullanıcı aynı menüden "Not ekle" derse kayıt
`tasks/` altına **girmez**, `notes/`a yazılır (§11). Ayrım kullanıcının
niyetidir: görev "sen şunu yap", not "ben bunu hatırlayayım". İkisini aynı
klasöre koymak, kullanıcının kendine yazdığı her satırı agent'ın iş kuyruğuna
sokuyordu.

**Yer imi hiçbir koşulda görev değildir (v1.12).** `mark: bookmark` taşıyan
kayıt, not yazılmış olsa bile `notes/`a gider. Diğer işaretlerde ayrımı notun
varlığı yapar (notsuz → `notes/`, notlu → `tasks/inbox/`, bkz. §11 ve B-099);
yer iminde niyet zaten adında: "burayı sonra bulayım". Bir yer imine düşülen
not, agent'a verilmiş bir iş değil, kullanıcının kendine bıraktığı işarettir.

## 5. `knowledge/` — bilgi tabanı

Üç canlı dosya; her kayıt tek tek, ID'li ve tarihli eklenir, silinmez
(geçersizleşen kayıt `~~üstü çizilir~~` ve nedeni yazılır):

- `knowledge/rules.md` — **Kurallar** (`R-001`, `R-002`...): projede uyulacak
  kalıcı kurallar. Örn. "R-001: App yalnızca tasks/inbox/'a yazar."
- `knowledge/skills.md` — **Skiller** (`SK-001`...): agent'ın bu projede edindiği,
  tekrar kullanılabilir yetenekler/prosedürler. Örn. "SK-001: Contents API ile
  SHA kontrollü dosya güncelleme."
- `knowledge/lessons.md` — **Çıkarılan dersler** (`L-001`...): yapılan hatalar ve
  öğrenilenler. Örn. "L-001: Tek büyük JSON dosyası eşzamanlı yazmada çakışır;
  dosya-başına-kayıt kullan."

Kayıt biçimi (üç dosyada da aynı):

```markdown
## R-001 — App'in yazma alanı tek: tasks/inbox/
- **Tarih:** 2026-07-30
- **Kaynak:** S-2026-07-30-altyapi-tasarimi
- **Açıklama:** ...
```

**(v1.33) Yerine geçilen kayıt.** Bir kayıt iki farklı yoldan eskir ve iki
yol farklı işaretlenir:

- **Yanlış çıktı:** başlığı `~~üstü çizilir~~` ve nedeni yazılır (yukarıda).
- **Daha yeni bir kayıtla inceltildi ya da genişletildi:** eski kayıt yanlış
  değildir ama artık tek başına okunmamalıdır. Eski kayda isteğe bağlı bir
  alan eklenir:

  ```markdown
  - **Yerine geçen:** L-058
  ```

Alan **yalnız eski kayıtta** durur: okuyan oraya düştüğü için yönlendirme
orada gerekir. Yeni kayda karşılık gelen bir alan yazılmaz; aynı bilgiyi iki
yerde tutmak ikisinin ayrışmasına davetiyedir. `tool/ara.sh` bu alanı taşıyan
kaydı sonuçlarda geri iter ve `[yerine geçildi → L-058]` diye işaretler. Alan
isteğe bağlıdır; onsuz yazılmış kayıtlar geçerliliğini korur (R-008).

## 6. `BACKLOG.md` — yapılacak işler

- Fazlara bölünmüş, ID'li (`B-001`...) onay kutulu liste.
- **Tamamlanan iş silinmez**: kutusu işaretlenir, tarih ve varsa artifact/commit
  linki eklenir, listede kalır. Yapılacaklar listede devam eder.
- Yeni iş her zaman ilgili faza ID sırasıyla eklenir; faz bittiğinde faz başlığına
  ✅ ve bitiş tarihi yazılır.
- Ayrıntılı biçim `BACKLOG.md`'nin başında tanımlıdır.
- (v1.43) Madde isteğe bağlı olarak satır sonunda `[konu: <değer>]` taşır
  (§4 "Konu"). Panoda backlog maddeleri başlık alır ama ayrı katmandadır:
  başlığın açık konu sayısına ve rengine girmez, listede en altta durur.
  Son tarih konan ya da kullanıcıdan bir şey bekleyen madde göreve
  dönüşür ve üst katmana çıkar.

## 7. `EVOLUTION.md` — projenin evrimi

- Proje **aşamalar** (Aşama 0, 1, 2...) halinde ilerler; her aşama bu dosyada bir
  bölümdür: hedef, verilen kararlar, sonuç, tarih aralığı.
- Aktif aşamanın bölümü **sürekli güncellenir**; aşama kapanınca bölümün başına
  ✅ konur ve bir sonraki aşama açılır.
- Sözleşme (bu dosya) değişiklikleri de burada "karar" olarak kayda geçer.

## 8. Commit mesajı kuralları

Hub'daki her commit, ne olduğunu tek satırda söyler:

```
session(S-...): oturum açıldı / kayıt güncellendi / oturum kapandı
task(T-001): inbox'a eklendi / active → done / not eklendi
artifact(A-...): <başlık> eklendi
backlog: B-014 tamamlandı
evolution: Aşama 1 kapandı
knowledge: L-003 eklendi
note: eklendi / silindi (app)          # (v1.11) notes/ — kullanıcının notu
task(pending): inbox'a eklendi (asistan)   # (v1.41) §17 — kullanıcı adına
note: eklendi (asistan)                     # (v1.41) §17
task(T-012): active → done (merkez)         # (v1.42) §4 görev işleyici
task(T-012): düzenlendi (merkez)            # (v1.42) klasör değişmeyen işlem
security: SEC-005 eklendi / SEC-002 kapatıldı   # (v1.11) SECURITY.md
plan(P-001): plan açıldı / adım tamamlandı / plan kapandı  # (v1.25) PLAN.md
system: sözleşme 1.1'e güncellendi
```

Uygulama, commit geçmişini bu önekler üzerinden **aktivite akışı** olarak gösterir.
Listede olmayan bir önek "kod commit'i" sayılır ve akışta öyle görünür; bu
yüzden yeni bir kayıt türü eklenirken öneki **buraya da** yazılır. `notes/`
(1.9) ve `SECURITY.md` (1.10) eklenirken bu atlanmıştı: kullanıcının kendi
notu akışta "kod" olarak görünüyordu (v1.11 düzeltmesi).

## 9. Kategoriler (uygulama görünümü)

Uygulamanın "göz atma" ekranı şu kategorileri klasörlerden türetir:

| Kategori | Kaynak |
|---|---|
| Bekleyen görevler | `tasks/inbox/` + `tasks/active/` + `tasks/waiting/` |
| Tamamlananlar | `tasks/done/` |
| Oturumlar | `sessions/` |
| Raporlar & Planlar | `artifacts/` (frontmatter `type`'a göre alt filtre) |
| Bilgi tabanı | `knowledge/` |
| Yol haritası | `BACKLOG.md`, `EVOLUTION.md` |

## 10. Sözleşme sürümü ve güncelleme (v1.5, K-024)

Bu dosyanın **ana kopyası** `afgover/takip` reposundaki `hub/SYSTEM.md`'dir.
Diğer projelerin hub'larındaki kopyalar ondan türer ve **geriden gelebilir**.

Geriden gelen bir kopya sessiz bir tuzaktır: agent kendi hub'ındaki sözleşmeyi
okur, orada olmayan bir klasörü (örn. `tasks/waiting/`) bilmez ve sözleşmenin
son hâlinin öngördüğü davranışı hiç göstermez. Bu gerçekten yaşandı —
`financer_takip` 1.3'te kalmışken `waiting/` klasörünü kullanıyordu, yani
kullandığı klasörü kendi sözleşmesi tanımlamıyordu (L-020).

### Dil varyantları (v1.21)

Ana kopya iki dosyada durur ve **her hub kendi diline uyan varyantı** çeker:

| Hub dili | Çekilecek ana kopya |
|---|---|
| `tr` | `hub/SYSTEM.md`, `hub/AGENT_PROTOCOL.md` |
| `en` | `hub/SYSTEM.en.md`, `hub/AGENT_PROTOCOL.en.md` |

Hangi varyantı çekerse çeksin, hub onu **kendi** `hub/SYSTEM.md` ve
`hub/AGENT_PROTOCOL.md` dosyasına yazar. Hub içindeki dosya adı dil eki
taşımaz — varyantlar yalnız ana kopyada yan yana durur. Böylece bu
sözleşmedeki her yol her dilde aynı kalıyor ve dosyayı bulmak için dili
bilmek gerekmiyor (uygulama `hub/SYSTEM.md` okur).

Türkçe dosya **kanoniktir**: iki varyant çelişirse doğru olan Türkçe olandır,
İngilizcede bir çeviri hatası var demektir. Ona göre davranmak yerine bildir ve
ana kopyada düzelt. İki **bağlayıcı** kopya sessizce ayrışır — bu proje tam
olarak onu yaşadı (L-022).

### Kural dizisi

Her agent, **her oturum açılışında** şunu yapar:

1. Kendi hub'ındaki `hub/SYSTEM.md`'nin ilk satırlarındaki **Sözleşme
   sürümü**nü ve `**Hub dili:**` alanını oku.
2. Ana kopyayla karşılaştır. Tek komut, hem sürümü hem içeriği kapsar (v1.17);
   dosyayı hub'ının diline göre seç (v1.21):

   ```bash
   # Hub dili: tr
   curl -fsSL https://raw.githubusercontent.com/afgover/takip/main/hub/SYSTEM.md \
     -o /tmp/SYSTEM.master.md && diff /tmp/SYSTEM.master.md hub/SYSTEM.md

   # Hub dili: en
   curl -fsSL https://raw.githubusercontent.com/afgover/takip/main/hub/SYSTEM.en.md \
     -o /tmp/SYSTEM.master.md && diff /tmp/SYSTEM.master.md hub/SYSTEM.md
   ```

   - `diff` boşsa: kopyan ana kopyayla **birebir aynı**, yapılacak bir şey yok.
   - `diff` doluysa: aşağıdaki 4/5/6 maddelerine göre davran (sürümler farklı
     mı, yoksa sürüm aynı içerik farklı mı — ikincisi ayrışmadır).
   - **`curl` başarısız olursa kontrol KOŞMADI.** Bunu "güncelim" diye yorumlama
     ve kaydına "sözleşme kontrol edildi" yazma. Ana kopya `afgover/takip`
     public olana kadar bu istek 404 döner; ölçüldü (2026-08-06).
     Ağ yoksa ya da adres değiştiyse de aynı. Koşmayan bir kontrol, geçmiş bir
     kontrol değildir (L-035'in aynı kuralı).

   `afgover/takip`'in **kendi** agent'ı bu adımı atlar: o repo ana kopyanın
   kendisidir.
3. **Sürümler aynıysa** bir şey yapma.
4. **Kendi kopyan geridyse:**
   - Ana kopyayı olduğu gibi al, `hub/SYSTEM.md`'nin üzerine yaz.
   - `hub/AGENT_PROTOCOL.md`'yi de aynı şekilde tazele (o da ana kopyadan, aynı
     dil varyantından gelir).
   - Yeni sürümün getirdiği klasörler yoksa oluştur (örn. `tasks/waiting/`).
   - Commit: `system: sözleşme <eski> → <yeni> güncellendi`
   - `EVOLUTION.md`'ye tek satır not düş: hangi sürümden hangisine geçildi.
   - Kullanıcıya **ne değiştiğini** bir cümleyle söyle.
5. **Kendi kopyan ileriyse** (ana kopyadan yeni): üzerine yazma. Bu, ana kopya
   güncellenmeden yapılmış yerel bir değişiklik demektir; kullanıcıya bildir ve
   değişikliğin ana kopyaya taşınmasını öner.
6. **Sürümler eşit ama içerik farklıysa (ayrışma):** en tehlikeli durum budur
   ve yalnız sürüm numarasına bakan bir kontrol onu **göremez**. İki hub aynı
   numarayı farklı değişikliklerle almış demektir. Üzerine yazma; farkı
   kullanıcıya göster, yerel eklemeyi ana kopyaya taşı, ana kopyanın sürümünü
   artır ve sonra güncelle. Gerçekten yaşandı: `financer_takip` 1.4'ü
   "`reconstructed` alanı", ana kopya 1.4'ü "`tasks/waiting/`" için kullanmıştı
   (L-022). **Bu yüzden sürüm karşılaştırması yeterli değil; güncellemeden önce
   içerik de karşılaştırılır.**

Sözleşmeyi **yalnızca ana kopyada** değiştir. Bir projede yeni bir ihtiyaç
çıkarsa önce kullanıcıya öner, onaylanırsa `afgover/takip`'te sürümü artır;
diğer hub'lar bir sonraki oturumlarında kendiliğinden yakalar.

> **`AGENT_PROTOCOL.md` değişikliği de sürüm artırır (v1.14).** Yayılma
> mekanizması yalnız bu dosyanın sürüm numarasına bakıyor (adım 2); protokol
> tek başına değiştirilirse diğer hub'lar onu **hiç** almaz ve bunu fark eden
> bir kontrol yoktur. Bu yüzden protokole yazılan her yeni kural için de sürüm
> artırılır — değişiklik `SYSTEM.md`'de bir satır bile olmasa.

> **Uygulama tarafı:** app her bağlantının sözleşme sürümünü okur ve ana
> kopyadan geride kalanı **Ayarlar → Repolar**'da işaretler. Böylece geriden
> gelen bir hub, agent fark etmese bile kullanıcıya görünür.

## 11. `notes/` — kullanıcının kendi notları (v1.9)

Kullanıcının **kendisi için** aldığı notlar. Görev değildirler: iş kuyruğunda
görünmezler, ID almazlar, `active`/`done` diye bir durumları yoktur.

```
notes/
  <login>/                        # (v1.15) sahibinin GitHub hesabı
    2026-08-03-vulkan-arka-uc.md
  2026-08-03-eski-not.md          # v1.15 öncesi: düz, geçerliliğini korur
```

Dosya adı görevlerle aynı biçimde: `<YYYY-MM-DD>-<slug>.md`.

**Sahiplik klasörden okunur (v1.15).** Notlar birden çok kişide karışmasın
diye her kullanıcının kendi alt klasörü var. Ayrımın alanla değil **klasörle**
yapılması bilinçli: "agent notlara dokunmaz" kuralı böylece yapısal kalıyor —
sahibi anlamak için dosyayı açıp alan okumak gerekmiyor.
`tasks/inbox/` bilerek bölünmedi: o ortak iş kuyruğudur ve bölünmesi işi
gizlerdi.

**Not kişiseldir; paylaşım yolu görevdir (v1.16).** Uygulama bir belgeyi
çizerken **yalnız kendi** notlarını işaretler; başkasının notu ne belgede ne
işaretler listesinde görünür. Paylaşmak isteyen görev açar — `gorev`,
`duzeltme` ya da `tartisma`. Ayrım niyettir ve zaten §4'te tanımlı: not "ben
bunu hatırlayayım", görev "sen şunu yap", tartışma "bunu konuşalım".
Gerekçe 1.9'un (K-029) devamı: herkesin notunu herkesin görmesi, notu
"kendine yazılan şey" olmaktan çıkarır — kullanıcı kendine not alırken
başkalarına bir şey söylemiş olmak istemiyor.

Süzme **iki durumda yapılmaz**, ikisi de bilerek:
- Kimlik bilinmiyorsa: süzmek her şeyi gizlerdi.
- Not düz `notes/` altındaysa (v1.15 öncesi): sahibi bilinmiyor, gizlemek var
  olan notları sessizce yok ederdi.

App tarafında R-001'in garantisi korunuyor: uygulama hâlâ yol vermiyor,
klasörü kapalı bir kümeden seçiyor ve kullanıcı adını bir **ad** olarak
veriyor; ad, yol parçası hâline gelmeden önce yalnız harf/rakam/tireye
indirgeniyor.

```markdown
---
title: Impeller Vulkan arka ucu
created_by: user
created: 2026-08-03T09:10:00Z
updated: 2026-08-03T09:10:00Z
source: hub/sessions/2026-08-03-sifirdan-cozum/session.md
quote: Using the Impeller rendering backend
mark: comment
---

Buna sonra bakayım.
```

`source`/`quote`/`mark` alanları §4'teki seçim kayıtlarıyla aynı anlamdadır ve
aynı işi görür: uygulama belgeyi çizerken notu da bulur ve alıntıyı `mark`'ın
rengiyle işaretler. Yani not da işaretini kendisi taşır, işaret ayrıca
saklanmaz. Belgeden seçilmeden alınan bir notta bu üç alan olmayabilir.

**Yer imleri (v1.12) burada durur.** `mark: bookmark` taşıyan kayıt her zaman
`notes/`a yazılır — notlu da olsa (§4). Uygulama **aktif repodaki** bütün
işaretleri (görev ve not) tek bir listede toplar ve oradan kaydın bağlı olduğu
belgeye gidilir; yer iminin işi tam olarak budur.

> **v1.13 düzeltmesi.** 1.12'de bu liste *bütün* bağlantıları birleştiriyordu.
> Kullanımın ilk saatinde ters teptiği görüldü: işaret bir belgedeki **yeri**
> hatırlatır, belge de bir projeye aittir — hepsi tek listede olunca ekran bir
> bağlam yığınına döner. Liste artık aktif repoya ait ve hangi repo olduğu
> ekranda yazar; başka projeye bakmak için repo değiştirilir.
> `tasks/` listeleri bilinçli olarak istisnadır: orada soru "hangi projede
> olursa olsun **bende** bekleyen ne var" olduğu için birleşik kalır.

**Agent kuralları:**
- Notlar kullanıcınındır. Agent onları **iş saymaz**: ID atamaz, taşımaz,
  `result` yazmaz, "yapıldı" demez.
- Agent notları **okuyabilir** ve bağlam olarak kullanabilir ("kullanıcı burada
  şunu not almış"). Bir notu işe çevirmek gerekiyorsa bunu kullanıcı söyler;
  agent kendiliğinden görev açmaz.
- Agent bir notu silmez ve düzenlemez. Kullanıcı uygulamadan siler.
- Bir not gerçekten iş içeriyorsa agent bunu **sorar** (gerekirse
  `tasks/waiting/`e bir soru açar), kendisi karar vermez.

**App kuralları:** R-001'in yazma alanı v1.9'da ikiye çıktı — `tasks/inbox/`
ve `notes/`. İkisi de yapısal olarak kapalı: app yol değil dosya adı verir,
klasörü seçemez.

## 12. `SECURITY.md` — güvenlik logu (v1.10)

Projenin güvenliğine dair **yapılan ve yapılması gereken her şey** tek bir
canlı dosyada, ID'li kayıtlar hâlinde tutulur. Amaç: "bu konuda ne yapmıştık"
sorusunun cevabı oturum kayıtlarına dağılmasın, tek yerden okunabilsin.

Kayıt biçimi `knowledge/` ile aynı (§5), iki ek alanla:

```markdown
## SEC-001 — Token yalnızca cihazın güvenli deposunda
- **Tarih:** 2026-08-03
- **Tür:** onlem
- **Durum:** kapali
- **Kaynak:** S-2026-08-01-token-kaliciligi
- **Açıklama:** Token `flutter_secure_storage`'da tutulur; dosyaya, commit'e
  ve log'a hiçbir koşulda yazılmaz.
```

| Alan | Değerler | Anlamı |
|---|---|---|
| `Tür` | `tarama` | Yapılan denetim/tarama ve bulguları |
| | `onlem` | Alınan koruma, sertleştirme, kural |
| | `acik` | Bilinen zafiyet ya da riskli davranış |
| | `yapilacak` | Yapılması gereken güvenlik işi |
| | `karar` | (v1.25) Sonuçları kabul edilmiş güvenlik kararı |
| `Durum` | `acik` | Henüz kapanmadı — ekranda öne alınır |
| | `kapali` | Tamamlandı ya da giderildi |
| `Konu` | §4 "Konu" değerleri | (v1.43) isteğe bağlı; yoksa `guvenlik`. Örn. KVKK kaydı `hukuk` |

Türkçe karakter kullanılmaz (dosya adı kuralıyla aynı gerekçe); ekranda
okunabilir karşılıkları gösterilir.

**Agent kuralları:**
- Güvenlikle ilgili **her** iş buraya kayıt düşer: bağımlılık taraması, izin
  değişikliği, token/kimlik dokunuşu, veri saklama kararı, bulunan bir açık.
  Yalnız oturum kaydına yazmak yetmez — güvenlik geçmişi tek yerden okunabilir
  olmalı.
- **(v1.14) `tarama` kayıtlarının tarihi bir tetikleyicidir.** Agent her oturum
  açılışında son `tarama` kaydına bakar; 30 günden eskiyse taramayı yeniler
  (`AGENT_PROTOCOL.md` madde 4). Tarama koştuğu günün danışmanlık veritabanına
  göredir, dolayısıyla tek seferlik bir onay değildir. Tetikleyicinin ayrı bir
  takvimde değil **kaydın kendisinde** olması bilinçli: unutulduğunda da
  görünür kalır, ve hatırlatmayı ayakta tutacak ikinci bir sistem gerekmez.
- Bir `acik` kaydı giderildiğinde **silinmez**: `Durum` `kapali` yapılır ve
  altına nasıl giderildiği yazılır. Geçersizleşen kayıt R-004'teki gibi
  `~~üstü çizilir~~` ve nedeni yazılır.
- `yapilacak` kayıtları aynı zamanda `BACKLOG.md`'ye de girer; burada güvenlik
  bağlamıyla, orada iş sırasıyla durur. İkisi çelişirse doğru kaynak
  `BACKLOG.md`'dir.
- **Sır yazılmaz.** Token, parola, anahtar, özel URL — hiçbiri bu dosyaya
  (ya da başka bir hub dosyasına) yazılmaz. Kayıt "neyin korunduğunu" anlatır,
  korunan şeyin kendisini değil.
- Kullanıcı uygulamada bu logu **Tarayıcı → Security** altında görür.

## 13. Geçici maddeler (v1.22)

Bu bölüm, **belirli bir sürümden önce kurulmuş hub'lar** için geçerli olan ve
işi bitince **kaldırılacak** kuralları taşır. Ayrı bir bölüm olmalarının sebebi
somut: sıfırdan kurulan bir hub'da bu maddeler hiçbir şey yapmaz ve sözleşmenin
gövdesinde dursalardı, yöntemi ilk kez okuyan biri için kalıcı kural gibi
görünürlerdi. Geçici bir kuralı kalıcı kuralların arasına koymak, sözleşmeyi
zamanla anlaşılmaz kılar.

Her madde üç şeyi yazar: **kimi ilgilendirdiği**, **ne zaman kalkacağı** ve
**neden geçici olduğu**. Bunlar yazılmadan bu bölüme madde eklenmez — kalkma
koşulu olmayan geçici bir madde, kalıcı bir maddedir.

### G-001 — Eski `waiting/` sorularına seçenek ekle

- **Kimi ilgilendiriyor:** sözleşme **1.12'den önce** açılmış `waiting/`
  görevleri bulunan hub'lar. Yeni kurulan bir hub'da yapacak bir şey yok.
- **Ne zaman kalkar:** ilgilendiği hub'larda uygulandıktan sonra; ana kopya
  maddeyi sildiğinde herkes için biter.
- **Neden geçici:** 1.12 seçenekli beklemeyi getirdi ama **geriye dönük
  çalışmadı**. O tarihten önce açılmış sorular hâlâ tek bir "Yaptım" düğmesiyle
  duruyor, oysa cevabı "yaptım" değil bir **karar**.

Agent, oturum açılışında `tasks/waiting/` içindeki görevlere bakar ve gövdesinde
beklenen şey bir **karar** olan ama `options` alanı bulunmayan görevlere seçenek
ekler (`options`, gerekiyorsa `multi`). Kullanıcıya ne değiştirdiğini söyler.

Ayrım nettir ve tersi yapılmaz:

| Beklenen şey | Ne yapılır |
|---|---|
| Bir **karar** ("hangisini yapalım?") | `options` eklenir |
| Bir **iş** ("token üret") | dokunulmaz — cevabı gerçekten "yaptım" |

Kural **idempotent**: `options` taşıyan görev atlanır. Bu yüzden "bu hub'da
koştu mu" diye bir kayıt tutulmaz — durumu görevin kendisi taşıyor, ayrıca
tutulan bir bayrak dosyayla ayrışabilirdi.

> **Seçenek eklemek zorunlu değil, iyileştirme.** v1.22'den beri seçeneksiz
> beklemede de kullanıcı **serbest metin** yazabiliyor (T-014), yani cevapsız
> kalma sorunu zaten kapandı. Bu madde cevabı *makinece okunur* kılmak için
> var. Emin olunamayan bir görev olduğu gibi bırakılır: uydurulmuş bir seçenek
> listesi, kullanıcıyı agent'ın hiç düşünmediği bir çerçeveye sıkıştırır ve
> yanlış cevabı doğru görünen bir biçimde kaydeder.

### G-002 — Bekleyen kararları 1.42 karar biçimine geçir

- **Kimi ilgilendiriyor:** sözleşme **1.42'den önce** açılmış karar
  bekleyen `waiting/` görevleri bulunan hub'lar. Yeni kurulan bir hub'da
  yapacak bir şey yok.
- **Ne zaman kalkar:** ilgilendiği hub'larda uygulandıktan sonra; ana kopya
  maddeyi sildiğinde herkes için biter.
- **Neden geçici:** 1.42 karar kaydını (§4) geriye dönük getirmedi. Eski
  kararlar puanda `importance` yerine `priority`'den ve 2026-11-08'den
  başlayarak sayılıyor; aynı soruyu birkaç kez soran kayıtlar destede yer
  kaplıyor.

Proje ajanı sözleşmeyi 1.42'ye yükselttiği ilk oturumda `tasks/waiting/`
içindeki kararları (beklenen şey bir **seçim** olanlar; `options` taşıyıp
taşımadığına bakılmaz) gözden geçirir:

1. **Geçerliliğini yitirenleri kapatır:** iş başka yoldan çözülmüş ya da
   konu kalkmışsa `result: gecersiz` ile `done/`a taşır, nedeni
   `## Notlar`a yazar.
2. **Aynı konuyu soranları birleştirir:** en yenisini bırakır ve ona
   `supersedes:` yazar; eskiler §4'teki kapanış kuralıyla, cevapla kapanır.
3. **Kalanları yeni biçime çevirir:** `category: karar`, zorunlu alanlar
   ve gövde (Soru, Bağlam, seçenek kartları, Öneri).

Kural **idempotent**: `importance` taşıyan karar atlanır. Kayıtlardan
türetilemeyen bir değer uydurulmaz — o karar olduğu gibi bırakılır ve
kullanıcıya listelenir (G-001'deki gerekçe: yanlış alan, doğru görünen
yanlış bir puan üretir). Kapatılan ve birleştirilenler kullanıcıya tek
satırda söylenir. Asistan bu işi başka hub'larda yapmaz (§17).

### G-003 — Açık kayıtlara başlık yaz (v1.43)

- **Kimi ilgilendiriyor:** Merkez proje panosunda görünen ve sözleşme
  **1.43'ten önce** açılmış açık kayıtları bulunan hub'lar (asistan
  kayıt defterindeki projeler). Merkez kullanmayan hub'da yapacak bir şey yok.
- **Ne zaman kalkar:** ilgilendiği hub'larda uygulandıktan sonra; ana kopya
  maddeyi sildiğinde herkes için biter.
- **Neden geçici:** 1.43 `topic` alanını getirdi ama geriye dönük
  çalışmıyor; panodaki başlıklar eski kayıtlar başlık alana kadar eksik kalır.

Proje ajanı sözleşmeyi 1.43'e yükselttiği ilk oturumda önce `BACKLOG.md`'yi
gözden geçirir: işlevini yitirmiş, başka yöne gitmiş, karar alınmış ya da
gereksiz maddeleri §6 kuralıyla kapatır (silmez); emin olmadıklarını tek bir
`waiting/` görevinde kullanıcıya sorar. Sonra açık kayıtlara (`inbox`,
`active`, `waiting` görevleri; durumu `acik` ya da kısmi güvenlik kayıtları;
işaretlenmemiş backlog maddeleri) başlık (`topic`) yazar. Emin olmadığına `atanmamis`
yazar. Asistan bu arada kendi deposunda bir öneri eşlemesi tutabilir (kayıt
→ başlık); hub kaydı başlık taşıdığı anda hub'ınki geçerlidir. Asistan
başka hub'a yazmaz (§17).

Kural **idempotent**: başlık taşıyan kayıt atlanır.

## 14. `PLAN.md` — görev ağacı (v1.25, geriye dönük plan v1.26)

Oturum kaydı **ne konuşulduğunu** tutar, `BACKLOG.md` **ne yapılacağını**,
`tasks/` **kullanıcıya dönük iş durumunu**. Dördüncüsü bunların hiçbirinin
cevaplamadığı bir soruydu: *çok adımlı bir iş şu an hangi adımında?* Cevap
oturum kaydının düzyazısına gömülüydü; okumak için bütün oturumu okumak
gerekiyordu ve yarım kalan bir adım orada göze çarpmıyordu.

`PLAN.md` bu işi yapar: agent'ın önerdiği adımlar, **madde madde ve durumuyla**.

### Kapsam — neyin girdiği, neyin girmediği

Ağaca **üç ya da daha fazla adımdan oluşan her iş** girer; adımları
uygulanmadan önce yazılır — bu mümkün olmadığında bkz. *Geriye dönük plan*.
Girmeyenler:

| Girer | Girmez |
|---|---|
| Çok adımlı bir düzeltme, özellik, göç, analiz | Tek komutluk iş (bir dosya oku, bir satır düzelt) |
| Kullanıcıya sunulan ve onaylanan plan | Sohbetin kendisi — o oturum kaydının işi |
| Agent'ın kendi başına yürüttüğü çok adımlı iş | Yapılacak iş fikri — o `BACKLOG.md`'nin işi |

Sınırın sebebi somut: her mikro adımı yazan bir ağaçta, gerçekten müdahale
edilmesi gereken madde görünmez olur. Ağacın değeri seyrekliğindedir.

**Diğer akışları değiştirmez.** Oturum kaydı eskisi gibi tutulur, backlog
eskisi gibi işaretlenir, görevler eskisi gibi klasör değiştirir. `PLAN.md`
bunların hiçbirinin yerine geçmez; onlara **atıf yapar**. Aynı bilgi iki yerde
tutulmaz: bir adım bir backlog maddesini bitiriyorsa adım satırı o maddeye
bağlantı verir, maddenin metnini kopyalamaz.

### Şema

```markdown
# PLAN.md — Görev Ağacı

## P-002 — <en yeni plan üstte>
...

## P-001 — <plan başlığı>
- **Tarih:** 2026-08-13
- **Kaynak:** S-2026-08-13-durum-ozeti
- **Durum:** acik
- **İlgili:** B-097, SEC-010

- [x] P-001.1 — <adım> · ✅ 2026-08-13
- [ ] P-001.2 — <adım>
  - [x] P-001.2.1 — <alt adım> · ✅ 2026-08-13
  - [ ] P-001.2.2 — <alt adım>
- [ ] ~~P-001.3 — <adım>~~ · ⨯ **İptal (2026-08-13):** <neden>
```

| Alan | Zorunlu | Açıklama |
|---|---|---|
| `Tarih` | evet | Planın açıldığı gün |
| `Kaynak` | evet | Planı doğuran oturum ID'si |
| `Durum` | evet | `acik` · `tamamlandi` · `iptal` |
| `İlgili` | hayır | Planın dokunduğu kayıt ID'leri (`B-`, `SEC-`, `T-`…) |
| `Türetilmiş` | hayır | (v1.26) `true` → plan iş bittikten sonra kayıttan türetildi |

Kurallar:

1. **Numara.** Plan `P-<üç hane>`, adım noktalı uzantı (`P-001.2`), alt adım bir
   nokta daha (`P-001.2.1`). Ağaç yapısı **girintiyle** kurulur (iki boşluk).
   Numaralar yeniden kullanılmaz; iptal edilen bir adımın numarası boşta kalır.
2. **Durum işareti.** `- [ ]` yapılacak, `- [x]` tamamlandı, iptal edilen adım
   `- [ ]` kutusuyla **üstü çizili** yazılır ve **nedeni yazılır**. Neden
   yazılmadan bir adım iptal edilmez: nedensiz iptal, altı ay sonra "bu neden
   yapılmadı" sorusuna cevap vermeyen bir boşluktur.
3. **Anında işaretlenir.** Adım bittiği anda işaretlenir, oturum sonuna
   bırakılmaz (`BACKLOG.md` kuralıyla aynı gerekçe).
4. **Silme yok.** Tamamlanan plan da iptal edilen adım da dosyada kalır (R-004).
   Kapanan plan yerinde durur; **yeni plan en üste** yazılır, böylece düz bir
   markdown okuyucuda canlı olan önce görünür.
5. **Planın durumu adımlardan türetilmez, açıkça yazılır.** Bütün adımlar
   bitince `Durum: tamamlandi` yapılır. İki alanın ayrışabileceği doğrudur ve
   bilinçli kabul edilmiştir: türetilen bir durum, "adımların hepsi bitti ama
   iş aslında bitmedi" durumunu anlatamaz.
6. **Dosya opsiyoneldir.** `PLAN.md` bulunmayan bir hub sözleşmeye aykırı
   değildir; ilk çok adımlı planla birlikte oluşturulur. Bunu okuyan her araç
   dosyanın **yokluğunu** normal bir durum olarak ele alır (R-008: yeni alanlar
   ve dosyalar eski hub'ları bozmaz).
7. **Adım satırı kısadır.** Bir satır *ne yapıldığını* söyler; **neden**
   yapıldığı bağlantı verilen kayda (oturum, backlog, knowledge) gider. Gerekçe
   adım satırına sıkıştırılırsa ağaç telefonda okunmaz bir duvara döner ve
   ağacın tek işi olan "hangi adımdayız" sorusu yine cevapsız kalır.

### Geriye dönük plan (v1.26)

Çok adımlı olduğu **iş bittikten sonra** anlaşılan bir iş de ağaca girer;
planı o zaman yazılır ve `Türetilmiş: true` taşır.

Bu madde ölçülmüş bir boşluğu kapatıyor. 1.25'te kural yalnız "adımlar
uygulanmadan önce yazılır" diyordu ve geç fark eden agent'a iki seçenek
bırakıyordu: **uydurmak** (yasak) ya da **atlamak**. Sonuç ikincisi oldu —
ağaçlar boş kaldı, üstelik sözleşmeyi yazan hub'ın kendisinde de
(S-2026-08-15-gorev-kapsami, sapma kaydı).

Ayrım nettir ve tersi yapılmaz:

| Ne yapıldı | Ağaca girer mi |
|---|---|
| Adımlar bir **kayıttan türetildi** (oturum, commit, backlog) | ✅ `Türetilmiş: true` |
| Adımlar **hatırlanmıyor**, akla yatkın olduğu için yazıldı | ✗ yazılmaz |

Yani serbest olan **türetme**, uydurma değil. `Kaynak:` alanı bu yüzden geriye
dönük planda daha da önemli: adımların nereden çıkarıldığını gösteren tek yer
orası. Türetilemeyen bir adım yazılmaz — eksik bir ağaç, yanlış bir ağaçtan
iyidir.

Aynı ayrım hub'da zaten yaşıyor: oturum kayıtlarında `reconstructed: true`
(v1.6) ve sonradan yazılan özetlerin "bu özet kendi kaydından türetildi"
notu. Yeni bir kavram değil, var olan kalıbın ağaca taşınması.

> **Geriye dönük plan kapalı doğar.** Adımları zaten bitmiş bir işi anlatır,
> yani `Durum: tamamlandi` (ya da `iptal`) ile yazılır. Açık bir plan geriye
> dönük olamaz: yarım kalan işin adımları hâlâ önceden yazılabilir.

**Yerleşim.** "Yeni plan en üste" kuralı (4) *canlı* iş içindir; geriye dönük
plan kapalı doğduğu için üste değil, **kapalı planların arasına tarih sırasıyla**
yazılır. Aksi hâlde altı ay önceki bir iş, bugün yarım kalan işin üstünü örterdi
— kuralın önlemek istediği şeyin ta kendisi. Numara yine sıradan devam eder:
numara ne zaman **yazıldığını** söyler, tarih ne zaman **yapıldığını**.

## 15. Bağlantılar — belgeler arası geçiş (v1.25)

Hub'ın kayıtları birbirine ID'yle atıf yapar: bir oturum `SEC-010`'u anar, bir
backlog maddesi `L-042`'ye dayanır. Bu atıflar bugüne kadar **düz metindi** —
okuyan kişi ilgili dosyayı kendi bulup içinde ID'yi aramak zorundaydı.

Kural: **başka bir kayda yapılan atıf bağlantı olarak yazılır.**

```markdown
[SEC-010](SECURITY.md#SEC-010)
[L-042](knowledge/lessons.md#L-042)
[T-011](tasks/done/2026-08-13-repoyu-public-yap.md)
```

- **Yol** hub köküne göre görelidir (`SECURITY.md`, `knowledge/lessons.md`).
  Alt klasördeki bir dosyadan yazarken normal göreli yol da geçerlidir
  (`../SECURITY.md`).
- **Çapa, kaydın ID'sidir** — başlık metni değil. Sebebi: başlıklar yeniden
  yazılır, ID'ler yazılmaz. Başlık tabanlı bir çapa, başlık her düzeltildiğinde
  sessizce ölür.
- Çapa hedef belgede ID'nin geçtiği **ilk satırı** işaret eder. O satırın bir
  başlık olması gerekmez; `BACKLOG.md`'de kayıtlar liste maddesidir.

> **GitHub'daki sınır — bilerek kabul edildi.** GitHub çapayı başlığın
> **tamamından** üretir (`#sec-010--release-derlemesi-debug-anahtarıyla-…`),
> yani `#SEC-010` GitHub'da bölüme atlamaz: bağlantı doğru dosyayı açar, sayfa
> baştan başlar. Bölüme kaydırma **uygulamaya özgüdür**. Alternatif, her kaydın
> başına `<a id="...">` gömmekti; markdown'ı okunmaz kılan bir kirlilik, iki
> okuyucudan birinde kaydırma kazanmaya değmez.

### Ne zaman bağlantı verilir

Agent'ın bunu **kullanması beklenir**; kural şu: bir kaydın ID'si bir belgede
**ilk kez** geçtiğinde bağlantı olarak yazılır, aynı belgedeki tekrarları düz
metin kalır. Gerekçe iki yönlü — bağlantısız atıf okuyucuyu dosya aramaya
gönderir, her tekrarı bağlantılı bir metin ise mavi bir gürültüye döner.

Özellikle beklendiği yerler:

- `PLAN.md` adımlarından bitirdikleri kayda (`B-126`, `T-011`),
- oturum kaydından o oturumda yazılan kayıtlara,
- `BACKLOG.md` maddesinden onu kapatan göreve ya da güvenlik kaydına,
- bir kaydın "Kaynak" alanından kaynağın kendisine.

Bağlantı **eklemek zorunlu değildir** ve eksik bağlantı sözleşme ihlali
sayılmaz; kayıtların içeriğinden ödün verilerek bağlantı üretilmez.

## 16. Claude Projects ile çalışma (v1.34)

Bir hub'ın işleri iki yoldan yürüyebilir: **klasik oturum** (kullanıcının
elle açtığı tek bir Claude Code oturumu) ya da **Claude Projects** (proje
sohbetine yazılan her iş için ayrı bir thread, her thread kendi Claude
oturumu, aynı anda birden çok thread). Sözleşme 1.33'e kadar yalnız
birincisini modelliyordu. İkincisi üç kuralı yapısal olarak çiğner: aynı
anda tek açık oturum (§2, v1.20), tek kişinin çalışma ağacı varsayımı
(§4 ID'ler) ve her oturumda kullanıcının sohbette bulunması.

Bu bölüm o farkı **yalnız isteyen hub'a** uygular. Kayıt düzeni (oturum,
görev, backlog, güvenlik, knowledge) iki yolda da aynıdır; değişen,
oturumun neye karşılık geldiği ve eşzamanlılık kurallarıdır.

### `ORTAM.md` — hub'ın çalışma ortamı

Projects ile çalışan hub, kökünde kısa bir `ORTAM.md` taşır:

```markdown
# ORTAM.md — Çalışma ortamı

**Çalışma ortamı:** projects
**Proje:** financer
**Kod reposu:** afgover/financer
```

- **Dosya yoksa hub klasiktir** ve bu bölümün hiçbir maddesi uygulanmaz:
  §2'nin tek açık oturum kuralı, açılış ve kapanış aynen geçerlidir.
  Projects kullanmayan her hub için yapılacak bir şey yoktur (R-008).
- Alanın bilinen tek değeri `projects`'tir. Tanınmayan değer klasik sayılır.
- Ortam neden `SYSTEM.md`'de değil: `SYSTEM.md` ana kopyayla **birebir**
  karşılaştırılır (§10); hub'a özgü bir alan oraya yazılırsa her hub
  sürekli "ayrışmış" görünürdü. Hub dili gibi kurulum anında seçilir.
- Projects hub'ında klasik oturum açmak da serbesttir; ikisi aynı hub'da
  birlikte yaşar.
- **(v1.42) `**Görev işleyici:** merkez`** (İngilizce hub'da
  `**Task processor:** merkez`) — isteğe bağlı satır: hub'ın
  görev işlemlerini (§4, "Görev işlemleri") Merkez'in işleyicisine
  bıraktığını beyan eder. Satır yoksa işlemleri ajan uygular. Bu satır
  `projects` dışındaki hub'da da yazılabilir: `**Çalışma ortamı:**`
  yazılmamış bir `ORTAM.md` hub'ı klasik bırakır.

### Oturum = thread

- Projects'te her thread **kendi oturum kaydını** tutar:
  `sessions/<YYYY-MM-DD>-<slug>/session.md`, şema §2'deki gibi, iki ek
  frontmatter alanıyla:

  ```yaml
  surface: projects            # projects | session (klasik)
  thread: cmsg_01Lg...         # thread'in kök mesaj kimliği
  ```

  `surface` yazılmamış kayıt klasik oturumdur. Aynı gün aynı slug
  çıkarsa sona `-2` eklenir.
- Kayıt §2'deki gibi tutulur: thread açılır açılmaz dosya `status: open`
  ile oluşur; kullanıcı mesajları kısaltılmadan, cevaplar karar/bulgu
  odaklı, **cevap verildiği anda** eklenir; 30 dakika ritmi (v1.23)
  geçerlidir. Thread'in kendi yazışması ekranda kalıcı olsa da kayıt
  hub'a girer: thread'i hub dışındaki biri, ya da bir sonraki oturum
  göremez.
- **Birden çok açık thread oturumu meşrudur.** Bir thread başka bir
  thread'in oturumunu kapatmaz. Thread oturumu kendi thread'i tarafından
  kapatılır: iş bittiğinde (kullanıcı son adımı attı, thread çözüldü)
  `## Özet` yazılır ve `status: closed` yapılır.
- **Terk edilmiş thread oturumu.** Kaydına **7 günden uzun** süredir
  dokunulmamış açık bir thread oturumu terk edilmiş sayılır; açılışta
  gören agent onu §2'deki gibi kapatır (özet kendi kaydından türetilir ve
  türetildiği yazılır). Eşik, aktif bir thread'in kaydını başkasının
  kapatmasını önlemek için açık oturum kuralından gevşektir.
- Klasik oturumlar kendi aralarında §2'ye tabidir: aynı anda yalnız bir
  açık klasik oturum.

### Açılışta önce eşitle

(v1.36) Bu kural artık **her hub** için geçerli ve tek yerde yazılı:
`AGENT_PROTOCOL.md`, "Oturum açılışında" bölümünün başı. Projects hub'ında
en sık burada gerekir: iş bu makinedeki thread'lerden, klasik oturumlardan,
başka makinelerden ve buluttan aynı anda yürür.

### Görevler — değişmeden devam eder

`tasks/` akışı (§4) Projects'te **aynen** sürer, çünkü kullanıcı görevleri
uygulamadan, çevrimdışıyken de okur, cevaplar ve ekler; Projects buna bir
karşılık getirmez.

- Thread açılışında `tasks/inbox/` ve `tasks/waiting/` kontrol edilir
  (açılış betiği bunu yapar) ve thread'in ilk cevabında bildirilir.
- Thread kullanıcıdan bir **karar ya da iş** bekliyorsa soruyu thread'de
  sorar **ve** §4'teki gibi `waiting/` görevi açar (karar ise `options`
  ile). Göreve isteğe bağlı `thread:` alanı yazılır. Cevap hangi yoldan
  önce gelirse o geçerlidir: thread'de geldiyse görev `result` ile
  kapatılır; uygulamadan geldiyse (inbox bildirimi) bildirimi işleyen
  agent cevabı göreve yazar ve görevin `thread:`'ine haber verebiliyorsa
  verir.
- Proje sohbetine yazılan yeni bir istek kendi thread'inde ele alınır;
  ayrıca görev dosyası açmak gerekmez (devir yoktur, §4 v1.32).

### Paylaşılan çalışma ağacı

Projects thread'leri aynı makinede aynı klasörde, ayrı kopya olmadan
çalışabilir. Bu, §4'ün "iki agent aynı anda çalışırsa" senaryosunun
uzaktan değil **aynı diskte** yaşanmasıdır; `git pull --rebase` onu
yakalamaz. Kurallar:

1. Hub dosyasını düzenlemeden **hemen önce yeniden oku**; bağlamdaki eski
   kopyaya güvenme.
2. ID verdikten hemen sonra commit'le. Commit'e yalnız kendi dosyalarını
   **yolla** ekle (`git add hub/BACKLOG.md hub/sessions/<kendi>/`);
   `git add -A` ve `git add .` kullanılmaz — başka bir thread'in yarım
   değişikliğini kendi commit'ine süpürür.
3. Push'tan önce `git pull --rebase`. Çakışma olursa yeniden
   numaralandırma kuralı (§4) geçerlidir; denetimin çift ID kontrolü son
   güvencedir.

### Koordinatör (v1.38)

Projects'te proje sohbetini bir **koordinatör** izler: isteği alır,
thread'i başlatır, işi ona brifingle verir. Thread'ler gibi o da bir
Claude oturumudur, ama kaydın sahibi değildir.

- **Koordinatör hub'a yazmaz ve oturum açmaz.** Kayıt, işi yapan
  thread'indir: oturum, backlog, görev, karar. Koordinatör sürekli açık
  ve birden çok işe dokunuyor; tutacağı kayıt hiçbir işe bağlanmaz ve
  paylaşılan dosyalarda (`BACKLOG.md`, sayaçlar) thread'lerle çakışır.
- **Brifing hub protokolünü taşır:** hub'ın yeri, açılış komutu, "bu konu
  için oturum aç (`surface: projects`), sonunda kapat", "kullanıcıdan
  istenen her karar için `waiting/` görevi aç", "`git add <yol>`, `-A`
  değil" ve işin ilgili `B-`/`T-` numaraları.
- **Kuralın yeri proje talimatıdır**, koordinatörün hafızası değil.
  Hafıza thread'lerden görünmez ve yenilenen koordinatörle kaybolabilir;
  talimat her oturumun bağlamına girer. Talimat hub'ı özetler, hub'ın
  yerine geçmez: çeliştiklerinde hub geçerlidir.
- **"Nerede kalmıştık"** sorusunun cevabı son kapalı oturumun özeti ile
  açık thread oturumlarıdır.

Ölçülen vaka (2026-10-17): financer'da kural yalnız koordinatörün
brifinginde yaşıyordu; hiçbir dosyada, talimatta ya da hafızada yazılı
değildi. İkinci proje (vault) onu bulamadı: `ORTAM.md` yoktu, hub klasik
sayılıyordu ve aynı gün açılan bir thread oturum kaydı açmadı
(vault#K-041). Yazılmamış kural yeni proje için yok hükmündedir.

### Paylaşılan kod klasörü (v1.38)

Thread'ler hub'ı olduğu gibi **kod reposunu** da tek klasörde
paylaşabilir. Kodda risk hub'dakinden büyüktür: dal klasörün tamamına
aittir. Bir thread'in `git checkout`'u öbürünün çalışma ağacını
değiştirir; commit'lenmemiş değişiklik başka dala taşınır ya da işlem
çakışmayla durur. Kurallar:

1. Kodu değiştirmeden önce `git branch --show-current` ve `git status`
   bakılır.
2. Başka bir thread'in commit'lenmemiş değişikliği varsa ya da dal başka
   bir thread'inse **dal değiştirilmez**; kullanıcıya ya da koordinatöre
   söylenir.
3. Aynı kod klasöründe aynı anda yalnız bir thread kod yazar. Paralel
   yazma gerekiyorsa thread ayrı çalışma ağacıyla (`git worktree`) ya da
   ayrı klonla başlatılır; bu seçim oturum açılırken yapılır.
4. Commit'e yalnız kendi dosyaların yolla eklenir (hub kuralının aynısı).

Ölçülen vaka (2026-10-17): vault'ta bir thread hub üzerinde çalışırken
kod klasörü başka bir thread'in dalında duruyordu; hub kuralları bunu
hiç ele almıyordu.

### Plan ağacı

Tek thread içinde biten çok adımlı iş için thread'in durum listesi
yeterlidir; oturum kaydı adımlara ve sonuca bağlantı verir. `PLAN.md`
(§14) **birden çok thread'e ya da birden çok güne** yayılan planlar için
zorunludur. Klasik oturumda §14 aynen geçerlidir.

### Proje hafızası

Projects'in paylaşılan hafızası hub'ın **yerine geçmez**: hafıza kısa
işaretçiler taşır (hub'ın yeri, kod reposu, ID ve commit kuralları);
kararlar, dersler ve işler hub'da kalır ve oradan aranır (`tool/ara.sh`).
Aynı bilgiyi iki yerde tutmak ikisinin ayrışmasına davetiyedir.

## 17. Asistan katmanı — birden çok hub'ı okuyan ajan (v1.41)

Birden çok projeyi tek başına yürüten bir kullanıcının her hub'ı kendi
projesini iyi tutar; ama "bugün bütün işte neye bakmalıyım" sorusunun cevabı
hiçbir hub'da yoktur. Uygulama da bekleyenleri yalnız aktif repo için
listeler. **Asistan** bu boşluğu dolduran ajandır: kullanıcının hub'larını
okur, önceliklendirir, özet (brifing) üretir ve kullanıcının cevaplarını
ilgili hub'a taşır. Hiçbir projenin sahibi değildir.

Bu bölüm **yalnız asistan kullanan** kullanıcıyı ilgilendirir. Asistanı
olmayan hub için yapılacak bir şey yoktur. Bölümün getirdiği alanlar
(`via`, `due`) isteğe bağlıdır; onları bilmeyen okuyucu yok sayar (R-008).
Kurulum ve örnek yapı:
https://github.com/afgover/takip/blob/main/hub/artifacts/reference/asistan-katmani.md

*Ölçülen vaka (2026-10-24):* on iki hub'da 117 bekleyen soru vardı; 62'si 30
günden, 47'si 60 günden eskiydi ve yedi hub ana sözleşmenin gerisindeydi.
Bunların hiçbiri tek bir hub'dan görünmüyordu (asistan#A-2026-10-24-002).

### Asistanın kendi hub'ı

- Asistan sıradan bir hub tutar; bu sözleşmenin tamamı ona aynen uygulanır.
  Hub ayrı bir takip reposunda ya da asistanın kendi reposunda durabilir
  (hub kökü notu, v1.41).
- Hangi hub'ların okunacağı asistanın **kendi kayıt defterinde** yazar: hub
  yolu ve proje durumu (aktif · beklemede · arşiv). Defterin biçimi bu
  sözleşmenin konusu değildir; proje hub'larına durum alanı eklenmez.
- Projelerin bekleyen soruları asistanın `waiting/`ine **kopyalanmaz**: aynı
  soru iki yerde durursa iki ayrı cevap alır. Asistan onları özette gösterir,
  cevabı kaynağına taşır.

### Okuma

1. **Önce eşitle** (v1.36), her hub için `git pull --ff-only`. Tazelenemeyen
   hub atlanmaz; eski kopyadan okunur ve özette **bayat** diye işaretlenir.
2. Değer, kaynak hub'ın şemasıyla yorumlanır. Şema dışı bir değer (ör.
   `priority: medium`) `normal` sayılır ve özette sapma olarak anılır;
   **düzeltilmez** — düzeltme o hub'ın ajanının işidir.
3. Başka hub'daki kayıt önekle anılır: `proje#T-012` (protokol v1.30). Önek,
   hub'ın `ORTAM.md`'sindeki `**Proje:**` değeridir; dosya yoksa repo adından
   `_takip` eki atılarak türetilir.

### Yazma — tek kapı

Asistan başka bir hub'da **dosya taşımaz, ID vermez, backlog işaretlemez,
oturum açmaz**: kayıt, işi yapan projenin ajanınındır (§16 koordinatör
kuralının aynısı). Tek istisna kullanıcının **kendi sözünü** taşımaktır ve
bu **uygulamanın kapısından** yapılır (R-001): yalnız `tasks/inbox/` ve
`notes/`, yalnız uygulamanın yazdığı şemayla (§4, §11).

- **Ne:** bekleyen soruya cevap (`waiting-answer`), yapıldı bildirimi
  (`waiting-done`), yorum (`comment`), yeni görev, not.
- **Ne zaman:** kullanıcı o kayıt için açıkça bir şey söylediğinde. Asistan
  cevabı tahmin etmez; önerdiği seçeneği kullanıcı onaylamadan yazmaz.
- **Nasıl:** `created_by: user`, `author: <kullanıcı>`, `via: asistan`;
  `Repo:` satırı (v1.24) ve `target` (v1.37) eksiksiz. Seçenekli soruda
  seçim listedeki metindir; listede olmayanı açıklama taşır.
- **Önce bak:** hedef hâlâ `waiting/`te mi, inbox'ta aynı `target` için
  cevap var mı? Biri tutmazsa yazılmaz, kullanıcıya söylenir.
- **Commit:** `task(pending): inbox'a eklendi (asistan)`; not için
  `note: eklendi (asistan)` (§8).
- **İz:** asistan yazdığı her bildirimi kendi oturum kaydına `proje#T-NNN`
  ve commit kimliğiyle not eder.

Proje ajanı bu bildirimi **uygulamadan gelmiş gibi** işler; `via` yalnız
kaynağını söyler. (v1.42) Merkez de aynı kapıyı aynı kurallarla, `via:
merkez` ile kullanır; görev işlemleri ve işleyici için §4. Kapı bilerek seçildi: uygulamanın yazma alanı zaten dar,
çakışmasız ve her proje ajanının açılışta okuduğu yer. Asistan yeni bir
kanal açmaz, var olanı kullanır. Aynı soruya iki kanaldan iki cevap gelirse
§4'teki tekrar kuralı geçerlidir.

### Zamanlanmış çalıştırma

Asistanın rutinle çalışan, **yalnız okuyup özet üreten** koşuları (sabah
brifingi gibi) oturum değildir: oturum kaydı açılmaz, çıktı artifact olmaz.
Koşu bir kaydı değiştirirse ya da kullanıcı çıktıya cevap verip konuşma
başlarsa o andan itibaren olağan oturum kuralları geçerlidir (Projects'te
§16). Gerekçe ölçüldü: defter tutma zaten commit'lerin yarısını aşıyor
(A-2026-09-12-001); her gün açılan boş bir oturum defteri iş üretmeden
büyütür.

### Gizlilik

Asistanın çıktısı birden çok hub'ın içeriğini bir araya getirir ve içindeki
**en kısıtlı hub kadar gizlidir**: public bir repoya ya da paylaşılan bir
kanala yazılmaz. Asistan reposu public ise özetler commit'lenmez.

### Uyum görünürlüğü

Asistan okuduğu hub'larda sözleşme gecikmesini, 7 günden eski açık oturumu,
işlenmemiş cevabı ve şema sapmasını **raporlar, düzeltmez**. Beklemedeki bir
hub'ın sözleşmenin gerisinde kalması zararsızdır: ilk oturumunda yakalar
(§10).
