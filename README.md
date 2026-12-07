# Genshin Daily Check-in & Auto-Redeem

Automasi harian Genshin Impact menggunakan GitHub Actions dengan rotasi User-Agent, proteksi anti-rate limit (jeda dinamis & auto-retry HTTP 429), pemantauan kode promo otomatis, serta notifikasi laporan ke Telegram.

---

## Fitur Utama

1. **Daily Check-in** (`scripts/daily-checkin.js`)
   - Berjalan otomatis setiap hari pukul **00:00 WIB** (`17:00 UTC`).
   - Eksekusi sekuensial dengan jeda acak **3–5 detik** antar-akun dan **auto-retry exponential backoff** jika terkena HTTP 429 (*Too Many Requests*).
   - Deteksi otomatis akun bermasalah/token expired dengan ringkasan peringatan di laporan Telegram.

2. **Monitor Kode Promo & Auto-Redeem** (`scripts/promo-codes.js`)
   - Memantau kode promo baru setiap **5 jam** (`0 */5 * * *`) dari **Game8** (Primary, dengan fallback Jina AI Reader & Fandom Wiki).
   - **Auto-Purge Expired:** Kode yang sudah kedaluwarsa otomatis dihapus dari `promo-codes.json` setiap kali sinkronisasi berjalan.
   - Setiap ada kode baru, langsung melakukan auto-redeem ke semua akun terdaftar secara sekuensial (jeda **5.5 detik** antar-kode + **3–5 detik** antar-akun + auto-retry HTTP 429 & cooldown `-2016`).

3. **Manual Redeem Codes** (`scripts/redeem-codes.js`)
   - Jalankan klaim kode redeem tertentu atau semua kode aktif kapan saja lewat menu **Actions** (`workflow_dispatch`).
   - Dilengkapi perlindungan anti-rate limit yang sama (sekuensial, jeda dinamis, dan auto-retry).

---

## Konfigurasi GitHub Secrets

Buka repositori di GitHub: **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret**.

Seluruh workflow membaca secret secara dinamis melalui `ALL_SECRETS_JSON: ${{ toJSON(secrets) }}`, sehingga kamu **tidak perlu mengedit file `.yml`** saat menambah jumlah akun.

| Secret Name | Wajib | Keterangan |
| :--- | :---: | :--- |
| `BOT_TOKEN` | Ya | Token bot dari [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Ya | ID chat/grup tujuan notifikasi |
| `GENSHIN_ACCOUNT_1`, `2`, ..., `N` | Opsional* | Format 1 akun (atau array) per secret, tanpa batas angka (`51+` otomatis terbaca) |
| `GENSHIN_ACCOUNTS` | Opsional* | Format array JSON berisi banyak akun sekaligus |
| `GENSHIN_ACCOUNTS_1`, `2`, ..., `N` | Opsional* | Format multi-batch array JSON (disarankan jika memiliki puluhan/ratusan akun) |

*\*Wajib mengisi minimal salah satu antara `GENSHIN_ACCOUNT_1`, `GENSHIN_ACCOUNTS`, atau `GENSHIN_ACCOUNTS_1`.*

> **Catatan Batas Secret GitHub:** GitHub membatasi maksimal **100 repository secrets** per repo. Jika memiliki banyak akun (50+), disarankan mengelompokkannya dalam format array pada `GENSHIN_ACCOUNTS`, `GENSHIN_ACCOUNTS_1`, `GENSHIN_ACCOUNTS_2`, dst.

### Format Data Akun

**Opsi 1: 1 Secret per Akun**
Nama secret: `GENSHIN_ACCOUNT_1`, `GENSHIN_ACCOUNT_2`, ..., `GENSHIN_ACCOUNT_51`, dst.
```json
{
  "name": "Akun Utama",
  "ltuid": "123456789",
  "ltoken": "v2_xxxxxxxxx"
}
```

**Opsi 2: Array Akun dalam 1 atau Beberapa Secret (Hemat Slot Secret)**
Nama secret: `GENSHIN_ACCOUNTS`, `GENSHIN_ACCOUNTS_1`, `GENSHIN_ACCOUNTS_2`, dst.
```json
[
  {
    "name": "Akun Utama",
    "ltuid": "123456789",
    "ltoken": "v2_xxxxxxxxx"
  },
  {
    "name": "Akun 2",
    "ltuid": "98765432",
    "ltoken": "v2_xxxxxxxxx"
  }
]
```

### Override LToken Cepat
Jika `ltoken` kedaluwarsa dan ingin menggantinya tanpa mengedit JSON utama:
- Untuk `GENSHIN_ACCOUNT_3` (objek tunggal): buat secret `GENSHIN_ACCOUNT_3_LTOKEN` = `v2_token_baru`
- Untuk elemen ke-2 di `GENSHIN_ACCOUNTS`: buat secret `GENSHIN_ACCOUNTS_2_LTOKEN` = `v2_token_baru`
- Untuk elemen ke-2 di array `GENSHIN_ACCOUNTS_1`: buat secret `GENSHIN_ACCOUNTS_1_2_LTOKEN` = `v2_token_baru`

---

## Pengujian Lokal

```bash
# Install dependencies
npm ci

# Jalankan Check-in
npm run daily-checkin

# Pantau Kode Promo & Auto-Redeem
npm run promo-codes

# Jalankan Redeem Kode Tertentu Secara Manual
node scripts/redeem-codes.js GENSHIN2026 PRIMODONNA
```

---

## Log & Output

- `log.txt`: Menyimpan riwayat hasil daily check-in terakhir.
- `promo-codes.json`: Menyimpan daftar kode promo Genshin yang masih aktif (kode expired otomatis dihapus saat sinkronisasi).
- Kedua file diperbarui dan di-commit otomatis oleh GitHub Actions.
