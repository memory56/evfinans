# EvFinans — Geliştirici Notları

Bu dosya, uygulamanın mimarisini, bilinen sınırlarını ve gelecekte yapılabilecek geliştirmeleri özetler.
AI asistanlarla (veya yeni bir geliştiriciyle) çalışırken bağlamı hızlıca aktarmak için kullanılır.

## Mimari

Uygulama tek bir `EvFinans.html` dosyasıdır. iOS'ta "Ana Ekrana Ekle" ile PWA olarak çalışır.

- **Veri deposu:** Tarayıcı `localStorage` (anahtar: `txs` + kategoriler/ayarlar).
- **Kimlik doğrulama:** MSAL.js (`@azure/msal-browser`) — `loginRedirect` + `acquireTokenSilent` / `acquireTokenRedirect` (popup iOS PWA'da çalışmaz).
- **Bulut senkronu:** Microsoft Graph API üzerinden OneDrive'da `EvFinans.xlsx` dosyasına yazma/okuma.
- **XLSX üretim:** SheetJS (`window.XLSX`) CDN'den yükleniyor.
- **Auto-sync:** `odInit` içinde 3 dakikada bir `odSync(true)` tick'i + `visibilitychange` tetikleyici.
- **Concurrency koruması:** Global `odSyncLock` mutex (aynı anda sadece bir sync/pull).
- **Birleştirerek senkron (v2.1+):** `odSync` önce buluttaki dosyayı indirir, `mergeRemote` ile kayıt kayıt birleştirir, sonra eTag (`If-Match`) ile yükler; 412 gelirse bir kez yeniden dener.
  - Her kayıtta `upd` (son değişiklik zamanı) tutulur; `saveData` → `trackChanges` değişen kayıtları damgalar, silinenleri `tomb` (localStorage `evfinans_del`) listesine yazar.
  - Excel: `Islemler` (işlemler), `Silinenler` (silinen ID + zaman), `Ayarlar` (hesap/kategori/bütçe/kur ayarları, JSON parçaları). Bu sayfalar silinmemeli.
  - Eşitlikte bulut kazanır; eski formatlı (Upd sütunu olmayan) dosyada yerel kazanır.
  - ID'ler `newId()` ile zaman damgası tabanlı üretilir (cihazlar arası çakışmaz).
- **Hesap grupları:** `getAccGroup` — önce `custom.accGroups` (odeme/kk/varlik/borc), sonra varsayılan listeler. Ad değiştirme `custom.removedAccs` ile kalıcı.
- **Otomatik ödeme:** `otoOdeme` alanı; `applyAutoPaid` günü gelen kayıtları ödendi yapar (açılışta, 10 dakikada bir, uygulamaya dönünce). Taksitler hep otomatik.
- **Taksit sırası (v2.7):** Açıklamadaki "k/n" son eki `fixTaksitNotes` ile kaydın serideki sırasına göre düzeltilir (açılışta, eklemede, düzenlemede, buluttan alınca). Aynı `anaIslemId` serisi ya da bağsız ama aynı hesap/kategori/açıklamada ardışık aylara düşen kayıtlar seri sayılır. Yalnızca açıklama ve `taksitNo` değişir; bakiye etkilenmez.
- **Kart provizyonu ve taksit tarihleri (v2.6):** Kredi kartıyla tek seferlik harcama planlanmış kaydedilir, `KK_PROVIZYON_GUN` (2) gün sonra `applyAutoPaid` ile ödendi olur (`isKkHarcama`, `kkOdenmeTarihi`). Kart taksitlerinde 1. taksit alışveriş günü, sonrakiler `kkTaksitTarihi` ile ekstre kesim gününün ertesi (kesim günü `custom.kkInfo`: Enpara KK 10, TEB KK 14).
- **Döviz/altın:** işlemde `miktar` alanı; `calcQty` + `custom.kurlar` ile güncel değer (`marketValue`).

## Dikkat Edilecekler

- **Boş veri koruması:** `odSync` `txs.length === 0` ise buluta yazmaz (veri kaybını önler).
- **Silip yeniden kurulum:** `odInit` bağlıyken local boşsa otomatik `odPull(true)` yapar.
- **iOS Safari ITP:** Üçüncü taraf çerezler 7 günde silinebilir → silent token fail → redirect akışı devreye girer.
- **409 / 423 retry:** `createUploadSession` çakışmasında 2 saniye bekle, bir kez tekrar dene.

## Bilinen Sınırlar

- **Excel satır limiti:** 1.048.576 (pratikte asla ulaşılmaz).
- **Performans sınırı:** ~10–20 bin işlemden sonra iPhone'da sync yavaşlar; dosya 5 MB'ı geçince fark edilir.
- **localStorage kotası:** iOS Safari'de ~5–10 MB — 50 binin üstünde işlemde sorun olabilir.
- **Her sync tam dosyayı yeniden yazar** — delta sync yok.

## Planlanmış Geliştirmeler

1. **Arşivleme modu:** 2+ yıl öncesi işlemleri ayrı `EvFinans-Arsiv-YYYY.xlsx` dosyasına taşıma.
2. **Delta / range sync:** Microsoft Graph Excel API ile sadece değişen satırları güncelleme (hücre bazlı).
3. **Sync debounce:** Çok sık işlem girişlerinde auto-sync'i batch'leme (pil/veri tasarrufu).
5. **Yedek / versiyon:** OneDrive'da haftalık snapshot dosyaları (`EvFinans-Backup-YYYY-WW.xlsx`).

## Commit Geçmişi Önemli Noktaları

- `eebf1c0` — OneDrive session (iOS PWA) + boş veri koruması + ilk açılışta otomatik pull
- `02f58a5` — HTTP 409 conflict için sync lock mutex + 409/423 retry
- v2.1 — birleştirerek senkron, dinamik hesap grupları, otomatik ödeme, mükerrer uyarısı, geçmiş/gelecek arama, hata düzeltmeleri
- v2.6 — kart harcaması 2 gün provizyon, taksitler kesim gününün ertesine
- v2.7 — taksit açıklamasındaki k/n sırası her ay doğru (`fixTaksitNotes`)
- v2.2 — bütçe, grafikli raporlar (pasta, trend, alt kategori), borç/alacak, döviz/altın miktarı ve kur, kredi kartı limit/ekstre, hızlı Öde, gecikme uyarıları, fiş bölme, arama filtreleri, kategori adı değiştirme, hesap sıralama/silme, tekrarlı transfer, hesapta yürüyen bakiye

## Deployment

GitHub Pages üzerinden yayında. `main` branch'e her commit otomatik deploy olur.
