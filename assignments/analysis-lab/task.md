# 🔬 ResearchLab: Siber Saldırı Analiz Raporu

Bu rapor, ResearchLab bünyesinde gerçekleşen kritik siber güvenlik olaylarının, saldırı vektörlerinin ve teknik etkilerinin dökümünü içermektedir.

---

## 📦 1. Tedarik Zinciri & Altyapı Saldırıları

### 🚨 Vercel Tedarik Zinciri İhlali (2026-04)
* **Etki Skoru:** 98/100 (Kritik)
* **Zafiyet Tanımı:** Üçüncü taraf bir yapay zeka aracı olan `Context.ai` üzerinden sızdırılan OAuth token'ları vasıtasıyla gerçekleşen sofistike bir tedarik zinciri saldırısıdır. CVE kodu bulunmayan saf bir OAuth güven suistimalidir.
* **Saldırı Vektörü:** Üçüncü taraf OAuth token gaspı → Google Çalışma Alanı erişimi → Dahili sistem numaralandırma.
* **Sonuç:** Müşterilerin hassas olmayan ortam değişkenleri (environment variables) açığa çıkmıştır.

### 🚨 React2Shell — Ön Bellek RCE (CVE-2025-55182)
* **Etki Skoru:** 99/100 (Kritik)
* **Zafiyet Tanımı:** React'in Uçuş (Flight) protokolünde bulunan ve CVSS 10.0 değeri alan kritik bir güvensiz nesne serileştirmeden çıkarma (deserialization) kusurudur. React Server Components uygulayan her sunucuyu yetkisiz uzaktan kod yürütmeye (RCE) açık hale getirmiştir.
* **Saldırı Vektörü:** Hazırlanmış HTTP POST isteği → Uçuş Protokolü Deserialization → Kötü Amaçlı Nesne Enjeksiyonu → Tam Sunucu RCE.
* **Sonuç:** Ulus devlet aktörleri tarafından binlerce canlı sistem üzerinde kitlesel sömürü başlatılmıştır.

### 🚨 "GhostContainer" Kubernetes Kaçış (CVE-2025-8831)
* **Etki Skoru:** 97/100 (Kritik)
* **Zafiyet Tanımı:** CRI-O konteyner çalışma zamanı (runtime) bileşeninde, eBPF yük doğrulaması sırasında meydana gelen kritik bir yarış koşulu (Race Condition) zafiyetidir.
* **Saldırı Vektörü:** Kötü amaçlı eBPF yükü → CRI-O doğrulama yarış durumu → Ana makine (Node) kök (root) erişimi.
* **Sonuç:** Saldırganların izole konteyner ortamından kaçarak doğrudan Kubernetes düğümlerinde tam yetki elde etmesi sağlanmıştır.

---

## 🔐 2. Kimlik Doğrulama & API Yetki Sömürüleri

### 🚨 Supabase / PostgREST Rol Kaçakçılığı (CVE-2026-1044)
* **Etki Skoru:** 92/100 (Yüksek)
* **Zafiyet Tanımı:** PostgREST'in belirli JWT (JSON Web Token) iddialarını (claims) hatalı ayrıştırmasından kaynaklanan bir mantık kusurudur.
* **Saldırı Vektörü:** Hazırlanmış JWT iddiası → PostgREST parser mantık kusuru → Rol kaçakçılığı → RLS (Row-Level Security) Bypass.
* **Sonuç:** Saldırganlar standart Supabase dağıtımlarında satır düzeyinde güvenliği atlayarak `postgres` süper kullanıcı rollerini ele geçirmiştir.

### 🚨 Keycloak SAML İmza Baypası (CVE-2025-4421)
* **Etki Skoru:** 94/100 (Yüksek)
* **Zafiyet Tanımı:** Keycloak 26.x sürümlerinde bulunan kritik bir XML imza sarmalama (XSW) güvenlik açığıdır.
* **Saldırı Vektörü:** Manipüle edilmiş SAML iddiası → XML İmza Sarma (XSW) → SSO (Single Sign-On) Bypass.
* **Sonuç:** Saldırganların sahte SAML iddiaları üreterek kurumsal tekli oturum açma mekanizmalarını tamamen atlatması sağlanmıştır.

---

## 🧠 3. Gelişmiş RCE & Çekirdek Bellek Saldırıları

### 🚨 Nginx HTTP/3 QUIC Bellek Taşması (CVE-2026-0211)
* **Etki Skoru:** 98/100 (Kritik)
* **Zafiyet Tanımı:** Nginx'in QUIC uygulamasında, internete açık yük dengeleyicilerinde kimlik doğrulama öncesi uzaktan kod yürütülmesine (Pre-auth RCE) yol açan bir yığın tampon taşması (Stack Buffer Overflow) zafiyetidir.
* **Saldırı Vektörü:** Kötü biçimlendirilmiş (Malformed) QUIC bağlantı kimliği → Nginx yığın tampon taşması → Kimlik doğrulama öncesi RCE.

### 🚨 iOS 19 "Silent Message" iMessage (CVE-2026-1199)
* **Etki Skoru:** 100/100 (Kritik)
* **Zafiyet Tanımı:** Apple ImageIO bileşeninde yüksek derecede sıkıştırılmış HEIC görüntülerini ayrıştırırken meydana gelen bir bellek bozulması (Memory Corruption) güvenlik açığıdır.
* **Saldırı Vektörü:** iMessage aracılığıyla kötü niyetli HEIC görüntü gönderimi → ImageIO bellek bozulması → Sıfır tıklamalı (Zero-Click) istismar zinciri.