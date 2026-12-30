<div align="center">

# PT Nuvio Türkçe

**Nuvio ve CloudStream için Türkçe içerik sağlayıcıları, katalog eklentileri ve koleksiyonlar.**  
**Turkish content providers, catalog addons and collections for Nuvio and CloudStream.**

<img src="https://img.shields.io/github/stars/ptmy53/nuvio-ptmy53?style=flat&label=stars&labelColor=555555&color=dfb317&logo=github&logoColor=white" alt="stars">
<img src="https://img.shields.io/github/downloads/ptmy53/nuvio-ptmy53/total?style=flat&label=downloads&labelColor=555555&color=4c1" alt="downloads">
<img src="https://img.shields.io/github/v/release/ptmy53/nuvio-ptmy53?style=flat&label=latest&labelColor=555555&color=007ec6" alt="latest release">
<img src="https://img.shields.io/github/forks/ptmy53/nuvio-ptmy53?style=flat&label=forks&labelColor=555555&color=007ec6&logo=github&logoColor=white" alt="forks">
<img src="https://img.shields.io/badge/licence-MIT-007ec6?style=flat&labelColor=555555" alt="licence MIT">
<img src="https://img.shields.io/badge/platform-Nuvio%20%C2%B7%20Nuvio%20TV%20%C2%B7%20CloudStream-2eb851?style=flat&labelColor=555555" alt="platform Nuvio · Nuvio TV · CloudStream">

<img src="https://img.shields.io/badge/made%20by-ptmy53-ff69b4?style=flat&labelColor=555555" alt="made by ptmy53">
<a href="https://github.com/ptmy53"><img src="https://img.shields.io/github/followers/ptmy53?label=Follow%20@ptmy53&style=social" alt="Follow @ptmy53 on GitHub"></a>

</div>

---

## 🇹🇷 Türkçe

### PT Nuvio Türkçe nedir?

PT Nuvio Türkçe, Nuvio ve CloudStream için hazırlanmış **yerel JavaScript sağlayıcı deposu** ve **birleştirilmiş CloudStream eklenti dizinidir**. Sağlayıcı kodu cihazda Nuvio'nun kendi JavaScript motorunda çalışır; harici sunucu veya hesap gerekmez. Depo, Türkçe film, dizi, anime ve canlı TV kaynaklarını tek manifest altında toplar; upstream düzeltmeleri yeniden derleme gerektirmeden kullanıcıya ulaşır.

Bu depo ayrıca katalog eklentilerini, koleksiyonları ve CloudStream `.cs3` uzantılarının birleştirilmiş dizinini içerir. İçerik barındırmaz; yalnızca üçüncü taraf sağlayıcılara bağlantı verir.

### Adresler (kopyala-yapıştır)

**Nuvio (Mobil + TV + Android, JS manifest — 305 sağlayıcı):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/manifest.json
```

**Katalog / eklenti listesi (7 katalog eklentisi):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/addons.json
```

**Koleksiyonlar (1 koleksiyon):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/collections.json
```

**CloudStream / Nuvio TV CS3 deposu (342 `.cs3` uzantısı):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/plugins.json
```

**CloudStream repo manifest (önerilen):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/repo.json
```

**Kısa kod:** `ptnuvio` ([SHORTCODE.md](SHORTCODE.md) — cutt.ly etkinleştirmesi bekliyor; bugün çalışan kısa adres: `https://is.gd/fr3o91`)

> Sayılar upstream depolarına göre haftalık güncellenir. Güncel sağlayıcı listesi için [PROVIDERS.md](PROVIDERS.md) dosyasına bakın.

### Nuvio Mobile (Android / iPhone, tam sürüm)

1. **Ayarlar → İçerik ve Keşif → Eklentiler** bölümünü açın.
2. **Depo ekle / Plugin manifest URL** alanına `manifest.json` adresini yapıştırın.
3. **Kur** deyin, ardından **sağlayıcıları** tek tek etkinleştirin.
4. **"Eklenti sağlayıcılarını genel olarak etkinleştir"** anahtarının açık olduğundan emin olun.
5. Katalog eklentilerini ([ADDONS.md](ADDONS.md) listesi) ayrı manifest URL'leri olarak ekleyin.

### Nuvio TV / Android TV (tam sürüm)

1. **Ayarlar → İçerik ve Keşif → Eklentiler → Depo ekle** bölümünü açın.
2. `manifest.json` adresini yapıştırın (kumandayla yazmak için `ptmy53/nuvio-ptmy53` yeterlidir).
3. Depo yüklendikten sonra sağlayıcıları açın ve **Test** ile doğrulayın.
4. CS3 destekli tam sürümde CloudStream deposu olarak `repo.json` adresini ekleyin; katalog eklentilerini de ayrıca ekleyin.

> Mağaza (Play Store / App Store) sürümlerinde eklentiler kapalıdır. GitHub Releases üzerinden kurulan **tam/sideload** sürüm gerekir.

### CloudStream

**Eklentiler → Depo ekle** yoluna `repo.json` adresini yapıştırın:

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/repo.json
```

CloudStream `repo.json` manifestini okur ve `pluginLists` üzerinden `plugins.json` listesini çeker. `plugins.json` adresini doğrudan yapıştırmak "Depo bulunamadı" hatasına yol açar.

### Kapsam

| | |
|---|---|
| Nuvio JS sağlayıcısı | **305** (film, dizi, anime, canlı TV/M3U dahil) |
| Katalog eklentisi | **7** |
| Koleksiyon | **1** |
| CloudStream `.cs3` uzantısı | **342** benzersiz kayıt |
| Platform | Nuvio Mobile, Nuvio TV, Android TV (tam sürüm), CloudStream |
| Dil | Türkçe ağırlıklı |
| Format | HLS / M3U8 / MP4 / MKV |
| Güncelleme | Haftalık otomatik (GitHub Actions) |

Sağlayıcıların tam listesi: **[PROVIDERS.md](PROVIDERS.md)**  
Katalog eklentileri: **[ADDONS.md](ADDONS.md)** / **[addons.json](addons.json)** / **[collections.json](collections.json)**  
Kısa kod ayrıntıları: **[SHORTCODE.md](SHORTCODE.md)**

### Neden iki farklı sağlayıcı sayısı var?

- `manifest.json` içindeki **305** kayıt Nuvio'nun cihazda çalıştırdığı yerel JavaScript sağlayıcılarıdır; Nuvio Mobile, Nuvio TV ve Android TV tam sürümünde çalışır.
- `plugins.json` içindeki **342** kayıt CloudStream için derlenmiş `.cs3` uzantılarıdır; yalnızca CloudStream'de ve CS3 yükleyicisi olan Nuvio TV Android tam sürümünde kullanılabilir. Nuvio Mobile `.cs3` çalıştıramaz.

Bu depo sağlayıcı kodlarını kopyalamaz; `manifest.json` her sağlayıcıyı kendi kaynak deposundaki güncel dosyaya mutlak URL ile bağlar. Kaynaklardaki filtreler kaldırılmıştır; canlı TV kataloğu ve M3U listeleri de manifest içindedir. Canlı kataloglar aramada gecikme yaratabilir; ilgili sağlayıcıları Nuvio arayüzünden kapatabilirsiniz.

### Yeniden üretme

```bash
npm run build              # plugins.json + manifest.json + PROVIDERS.md
npm run build:nuvio        # yalnızca Nuvio manifesti
npm run build:cloudstream  # yalnızca CloudStream dizini
npm run build:offline      # CloudStream dizinini son önbellekten üret
npm run validate           # yapı + tüm sağlayıcı URL'lerini doğrula
npm run test               # yeni sağlayıcıları gerçek getStreams ile test et
```

`.github/workflows/rebuild.yml` her hafta kaynakları yeniler ve değişiklikleri otomatik commit eder.

### Sürüm notları

Sürüm değişiklikleri **[Releases](https://github.com/ptmy53/nuvio-ptmy53/releases)** sayfasında yayınlanır.

### Lisans

MIT — ayrıntılar için [LICENSE](./LICENSE) dosyasına bakın. Sağlayıcı kodları ilgili yazarlara aittir ve kendi lisanslarına tabidir.

### Yasal not

Bu depo hiçbir video içeriği barındırmaz ve hiçbir kaynağa erişim sağlamaz. Sağlayıcı kodları ilgili yazarlara aittir. Kaynak sitelerin kullanım koşullarına ve bulunduğunuz ülkenin telif mevzuatına uymak kullanıcının sorumluluğundadır.

---

## 🇬🇧 English

### What is PT Nuvio Türkçe?

PT Nuvio Türkçe is a **local JavaScript provider repository** for Nuvio and a **merged CloudStream extension index**. Provider code runs on the device inside Nuvio's own JavaScript engine; no external server or account is required. The repository collects Turkish movie, series, anime and live TV sources under a single manifest so upstream fixes reach users without rebuilding.

The repository also includes catalog addons, collections and a merged index of CloudStream `.cs3` extensions. It hosts no content; it only links to third-party providers.

### URLs (copy & paste)

**Nuvio (Mobile + TV + Android, JS manifest — 305 providers):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/manifest.json
```

**Catalog / addon list (7 catalog addons):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/addons.json
```

**Collections (1 collection):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/collections.json
```

**CloudStream / Nuvio TV CS3 repository (342 `.cs3` extensions):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/plugins.json
```

**CloudStream repo manifest (recommended):**

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/repo.json
```

**Short code:** `ptnuvio` ([SHORTCODE.md](SHORTCODE.md) — waiting for cutt.ly activation; working short URL today: `https://is.gd/fr3o91`)

> Counts are refreshed weekly from upstream repositories. See [PROVIDERS.md](PROVIDERS.md) for the live provider list.

### Nuvio Mobile (Android / iPhone, full version)

1. Open **Settings → Content & Discovery → Addons**.
2. Paste the `manifest.json` URL into **Add repository / Plugin manifest URL**.
3. Tap **Install**, then enable the **providers** one by one.
4. Make sure **"Enable plugin providers globally"** is switched on.
5. Add the catalog addons (see [ADDONS.md](ADDONS.md)) as separate manifest URLs.

### Nuvio TV / Android TV (full version)

1. Open **Settings → Content & Discovery → Addons → Add repository**.
2. Paste the `manifest.json` URL (typing with the remote: `ptmy53/nuvio-ptmy53` is enough).
3. After the repository loads, enable providers and verify with **Test**.
4. On the CS3-enabled full version, add `repo.json` as a CloudStream repository and add catalog addons separately.

> Addons are disabled in store (Play Store / App Store) builds. The **full/sideload** build installed from GitHub Releases is required.

### CloudStream

Add the `repo.json` URL in **Addons → Add repository**:

```text
https://raw.githubusercontent.com/ptmy53/nuvio-ptmy53/main/repo.json
```

CloudStream reads the `repo.json` manifest and fetches the `plugins.json` list through its `pluginLists`. Pasting `plugins.json` directly results in a "Repository not found" error.

### Scope

| | |
|---|---|
| Nuvio JS providers | **305** (movies, series, anime, live TV/M3U included) |
| Catalog addons | **7** |
| Collections | **1** |
| CloudStream `.cs3` extensions | **342** unique entries |
| Platform | Nuvio Mobile, Nuvio TV, Android TV (full version), CloudStream |
| Language | Mostly Turkish |
| Formats | HLS / M3U8 / MP4 / MKV |
| Updates | Weekly automatic (GitHub Actions) |

Full provider list: **[PROVIDERS.md](PROVIDERS.md)**  
Catalog addons: **[ADDONS.md](ADDONS.md)** / **[addons.json](addons.json)** / **[collections.json](collections.json)**  
Short code details: **[SHORTCODE.md](SHORTCODE.md)**

### Why are there two different provider counts?

- The **305** entries in `manifest.json` are local JavaScript providers Nuvio runs on the device; they work on Nuvio Mobile, Nuvio TV and the Android TV full build.
- The **342** entries in `plugins.json` are compiled `.cs3` extensions for CloudStream; they only work in CloudStream and the CS3-enabled Nuvio TV Android full build. Nuvio Mobile cannot run `.cs3` files.

This repository does not copy provider code; `manifest.json` links every provider to the current file in its own upstream repository by absolute URL. Filters from the upstream lists are removed; the live TV catalog and M3U lists are included in the manifest. Live catalogs may slow down search; you can disable the relevant providers in the Nuvio interface.

### Rebuilding

```bash
npm run build              # plugins.json + manifest.json + PROVIDERS.md
npm run build:nuvio        # Nuvio manifest only
npm run build:cloudstream  # CloudStream index only
npm run build:offline      # build the CloudStream index from the last cache
npm run validate           # validate structure + all provider URLs
npm run test               # test new providers with real getStreams calls
```

`.github/workflows/rebuild.yml` refreshes sources every week and commits the changes automatically.

### Release notes

Version changes are published on the **[Releases](https://github.com/ptmy53/nuvio-ptmy53/releases)** page.

### License

MIT — see [LICENSE](./LICENSE) for details. Provider code belongs to its respective authors and is subject to their own licenses.

### Legal notice

This repository hosts no video content and provides no access to any source. Provider code belongs to its respective authors. Complying with the terms of use of source sites and the copyright laws of your country is the user's responsibility.
