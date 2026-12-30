# task.md — Generator Studio (dev) Görevler

Bu dosya `/opt/generator-studio-dev` içindir. Son güncelleme: 2026-12-30 (md denetimi: konteyner, APP_URL ve git durumu yeniden doğrulandı; dev testleri 2026-12-17'de 244 geçti).

## 🔜 Sıradaki

- [x] **Dev erişimi (2026-11-12)** — nginx basic auth eklendi (yetkisiz 401, doğru parola 200); `APP_DEBUG=false`. Eski `.env` ve nginx yedekleri `*.backup-20261112-*` ile duruyor.
- [x] **NFC kart API ve kart yazma değişiklikleri commit edildi (2026-12-15 KAPANDI)** — `de2931d` (2026-11-12) ile commit, PR #2 2026-12-06'da `feature/integration`'a birleşti (`dea1b49`); `NfcCardListController` ve `NfcCardApiTest` artık git'te izleniyor. Çalışma ağacı temiz.
- [ ] **Canlı ile dev arasındaki fark** — canlıda `bridgeStartButton` yok (dev'de var). Canlıya aktarım yalnız kullanıcı onayıyla yapılır.
- [x] **Dev `.env` `APP_URL` portu (2026-12-17)** — `18086`'dan `18087`'ye düzeltildi (`18086` `/opt/ipad1vnc` projesine ait). `config:clear` yapıldı; dev 200.
- [ ] **Telefon ve PC istemcileri test edilecek** — Android APK (`nfc-yazici-usb-debug.apk`, USB host, ACR122U) ve Windows `NfcYazici.exe`: mod seçimi, token girişi, okuma ve yazma. İstemciler bu repoda değil (`~/nfc-android`, `C:\Users\yeliz\nfc-pc`).
- [ ] **PR #1 (`feature/integration` → `main`)** — GitHub'da açık taslak (2026-12-15 doğrulandı); gerçek Android+NTAG testinden sonra Ready/merge edilecek.
- [x] **`/qr/generate` uzun içerik** — kapasite aşımı artık 422 (`QrGeneratorController`), `QrGeneratorControllerTest` 15/15 geçiyor (2026-11-12). Eski 500 notu kapandı.
- [ ] **`.env` yedeği gitignore'da değil** — `.gitignore` yalnız `.env.backup` içeriyor; `.env.backup*` deseni eklenmeli (onay gerekir). Dosya içeriği okunmadı.
- [ ] **Yedek dosyaları dizinde** — `*.backup-*`, `*.before-*`, `*.bak*` dosyaları ağaçta duruyor; `README.md.yedek-20261111` de git'e girmemiş. Silme veya taşıma kararı kullanıcıda.
- [ ] **Boost talimatı** — `CLAUDE.md` sonundaki `<laravel-boost-guidelines>` bloğu korunuyor; `laravel/boost` `composer.json` `require-dev` içinde. Kurulum/kaldırma kararı kullanıcıda.

- [x] **Canlı 502 kapandı (2026-12-17)** — konteynerler kullanıcı onayıyla `docker compose up -d` ile açıldı; `https://nfc.carimatik.com.tr` 200, dev `18087/up` 200. Durdurma sebebi bilinmiyor (13 Aralık 22:28–22:30 UTC, temiz durdurma).

## 🚧 Devam Eden

- [ ] **NFC kart envanteri ve yazma/doğrulama akışı** — `Business`, `NfcCard`, Filament `Businesses` ve `NfcCards` kaynakları, `POST /nfc/cards/{card}/written|verified` (web ve API). Dev'de testli (244 test geçiyor); canlıya uygulanmış (migration batch 6). PR #2 ile `feature/integration`'a birleşti (2026-12-06).
- [ ] **QR tasarım yönetimi** (Filament `QrDesigns` + `/qr/designs`) — silme ve yeniden adlandırma yok; ayrıntı `backlog.md`.

## ✅ Tamamlanan

- [x] 2026-12-06 — PR #2 (`feature/nfc-card-api`) `feature/integration`'a birleşti (`dea1b49`). 2026-11-12 `de2931d` NFC kart API/PC köprüsü, `f9b39ee` dev erişim kısıtı commit'leri.

- [x] 2026-11-11 — Md dosyaları (`CLAUDE.md`, `README.md`, `architect.md`, `backlog.md`, `session.md`, `task.md`) dev kopyasındaki kodla karşılaştırılarak güncellendi.
- [x] 2026-11-11 — Dev test paketi: 244 test geçiyor (831 doğrulama).
- [x] 2026-11-06 — UTM oluşturucu (`/utm-builder`) ve alan yardımı; WiFi QR (`/wifi-qr`); `NfcCard` mass assignment sertleştirmesi (`status` ve zaman damgaları yalnız kod tarafından yazılır).
- [x] 2026-11-06 — `link_projects.url_hash` ve `(user_id, type, url_hash)` benzersiz indeksi. Eski "tekrar kayıt yarışı" maddesi bu migration ile kapandı (`2026_10_26_152352`).
- [x] 2026-11-06 — Logo yanıtı: `QrLogoController` `setPrivate()` ve `Cache-Control: private, no-store` gönderiyor (önceki `public` sorunu giderildi; kod okunarak doğrulandı, ayrı test yok).
- [x] 2026-10-27 — NFC/entegrasyon değişiklikleri `main`'e commit edildi; CI (`tests.yml`) ve PostgreSQL doğrulaması eklendi.
- [x] 2026-10-26 — Test paketi yazıldı: QR üretimi, tasarım ve logo uçları, Google arama ve Places servisi, `LinkProject` URL doğrulaması, `/nfc-studio`, Sanctum API, Filament sayfaları, herkese açık sayfalar. Mutasyon denemesi: yönlendirme düzeltmesi geri alınınca 6 test kırıldı.
- [x] 2026-10-26 — Port çakışması giderildi: dev web `18086` → `18087`. Canlı `18085` etkilenmedi.
- [x] 2026-10-26 — Oturumsuz `auth` isteğinde 500 giderildi: `bootstrap/app.php` içinde `redirectGuestsTo` ile `/admin/login`'e yönlendirme.
- [x] 2026-10-26 — Google yorum arama ucu `auth` + `throttle:10,1` + `is_admin` ile korunuyor.
- [x] 2026-10-25 — `link_projects` ve `personal_access_tokens` migration'ları, Sanctum ve NFC proje API'si (`GET /api/nfc/projects`).
- [x] 2026-10-22 — `users.is_admin` ve `qr_designs` migration'ları; QR üretici, logo yükleme ve tasarım kaydı rotaları.
