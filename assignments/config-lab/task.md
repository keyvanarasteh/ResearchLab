```markdown
### 3. Katı Oturum Yönetimi & Cookie Hardening (Modül 05 - 06)

- **Gerekçe:** Oturum çerezlerinin JavaScript (XSS) ile çalınmasını engeller ve
  siteler arası istek sahteciliği (CSRF) riskini sıfıra indirir.

```ini
session.cookie_httponly = 1
session.cookie_secure = 1
session.cookie_samesite = "Strict"
session.use_strict_mode = 1
```

### 4. Dosya Sistemi Sandboxing & Güvenli Mod (Modül 07 - 11)

- **Gerekçe:** PHP'nin sadece web dizinine erişmesini zorunlu kılar (Path Traversal
  önleme), sistem komutlarının çalıştırılmasını (RCE) yasaklar ve sürüm bilgisinin
  dışarı sızmasını engeller.

```ini
open_basedir = "/var/www/html/:/tmp/"
disable_functions = exec,passthru,shell_exec,system,proc_open,popen,curl_exec,curl_multi_exec,parse_ini_file,show_source
allow_url_fopen = Off
allow_url_include = Off
expose_php = Off
```

---

## 🌐 Nginx Web Sunucusu ve HTTP Güvenlik Başlıkları

### 1. Bilgi Sızıntısı ve Buffer Taşması Koruması (Modül 13 - 15)

- **Dosya:** `/etc/nginx/nginx.conf`

```nginx
server_tokens off; # Nginx versiyonunu gizler

# Buffer Overflow Koruması
client_body_buffer_size 10k;
client_header_buffer_size 1k;
client_max_body_size 8m;
large_client_header_buffers 2 1k;

# Güvenlik Header'ları (Clickjacking & XSS Önleme)
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Content-Security-Policy "default-src 'self';" always;
```

---

## 🐳 Docker Konteyner Sandbox İzolasyonu (Modül 18)

- **Gerekçe:** Uygulamanın root yetkileriyle çalıştırılması engellenerek, olası bir
  sömürü anında saldırganın ana makine işletim sistemine sızması (Container Breakout)
  engellenmiştir.
- **Dosya:** `Dockerfile`

```dockerfile
FROM php:8.4-fpm-alpine
RUN addgroup -S securitygroup && adduser -S securityuser -G securitygroup
USER securityuser
EXPOSE 80
```
