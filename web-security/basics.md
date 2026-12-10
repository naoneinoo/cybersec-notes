# Web Security Basics

## Konsep dasar
- **CIA Triad** — Confidentiality, Integrity, Availability (dasar keamanan).
- **Input validation** — jangan percaya input user.
- **Authentication** — memastikan identitas user.
- **Authorization** — memastikan hak akses user.
- **Least privilege** — beri akses seperlunya saja.
- **Session & cookie** — mekanisme menjaga status login user di web.
- **HTTPS/TLS** — mengenkripsi trafik antara client dan server.
- **Same-Origin Policy (SOP)** — batasan browser agar script tidak bebas akses origin lain.
- **Security misconfiguration** — konfigurasi salah/default yang membuka celah.

## Kerentanan umum (pengenalan)
- **XSS** — input berbahaya dieksekusi di browser korban.
- **SQL Injection** — input mengubah query database.
- **CSRF** — request palsu memanfaatkan sesi login korban.
- **IDOR** — akses data objek milik user lain karena kontrol akses lemah.
- **Broken Authentication** — mekanisme login/session yang lemah.

## Catatan
- Fokus dulu pada konsep dan cara pencegahannya.
- Uji hanya pada sistem/lab yang memang punya izin.
