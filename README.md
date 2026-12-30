# headcheck

> Status: 🚧 Work in Progress

CLI tool ringan buat ngecek keamanan dasar website langsung dari terminal—mulai dari HTTP security headers, redirect HTTPS, sampai sisa umur sertifikat SSL/TLS.

## Kenapa Bikin Ini?

Ngecek keamanan dasar sebelum atau habis _deploy_ itu sering banget kelewat kalau harus buka DevTools atau bolak-balik situs pengecekan satu per satu. `headcheck` dibuat biar kerjaan itu kelar cepat dari terminal, ringan, dan nantinya bisa langsung diselipin ke _pipeline_ CI/CD.

## Rencana Fitur (MVP)

- **Single & Bulk Scan** — Scan satu URL aja, atau sikat banyak URL sekaligus dari file `.txt` secara paralel.
- **HTTP Security Header Audit** — Cek apakah header penting seperti `HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, dan `Permissions-Policy` sudah terpasang dengan benar.
- **SSL/TLS Certificate Check** — Cek validitas sertifikat, versi TLS, dan sisa hari sebelum _expired_.
- **HTTP-to-HTTPS Redirect** — Pastikan akses HTTP otomatis diarahkan ke HTTPS (`301`/`308`).
- **Scoring & Multi-Format Output** — Kasih skor akhir (0–100 / Grade A–F) dalam bentuk tabel di terminal, atau _export_ ke JSON dan CSV.
- **CI/CD Ready** — Pasang batas skor minimal pakai `--min-score` dengan _exit code_ yang tegas (`0` lolos, `1` gagal).

## Contoh Pemakaian (Planned)

```bash
# Cek satu URL
headcheck scan [https://example.com](https://example.com)

# Cek banyak URL dari file, lalu simpan hasilnya ke JSON
headcheck scan --file urls.txt --format json --output report.json

# Mode CI/CD (otomatis gagal kalau skor di bawah 80)
headcheck scan [https://example.com](https://example.com) --min-score 80
```
