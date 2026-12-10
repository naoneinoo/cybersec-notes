# httpx

## Tujuan
Cek dan probing HTTP/HTTPS service dengan cepat (mis. status code, title, tech).

## Contoh perintah
- `httpx -u https://example.com` — cek satu URL
- `httpx -l urls.txt` — cek banyak URL dari file
- `httpx -status-code -title -u https://example.com` — tampilkan status & title

## Catatan
- Cocok untuk validasi host yang aktif setelah recon.
- Gunakan hanya pada target yang punya izin.
