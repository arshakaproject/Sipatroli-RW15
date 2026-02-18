# Sipatroli RW15 BSI

Aplikasi Web Absensi Patroli Security untuk Lingkungan RW.15 BSI (4 RT)

## 📋 Fitur

- ✅ Login dengan Kode Security (tanpa password)
- ✅ Scan QR Code menggunakan kamera HP
- ✅ Input manual kode lokasi (backup)
- ✅ Integrasi dengan Google Sheets
- ✅ Riwayat patroli hari ini (local storage)
- ✅ Desain responsive untuk HP
- ✅ Tampilan sederhana dengan warna Biru-Putih

## 👥 Data Security

| Kode | Nama |
|------|------|
| BSI1001 | Taja |
| BSI1002 | Mansur Gacung |
| BSI1003 | Dedi Tengseng |
| BSI1004 | Ari |
| BSI1005 | Annas |

## 📍 Titik Patroli

| Kode | Lokasi |
|------|--------|
| RT01-01 | RT.01 |
| RT02-01 | RT.02 - 1 |
| RT02-02 | RT.02 - 2 |
| RT03-01 | RT.03 |
| RT04-01 | RT.04 - 1 |
| RT04-02 | RT.04 - 2 |

---

## 🚀 Cara Setup Google Sheets Integration

### Langkah 1: Buat Google Spreadsheet

1. Buka [Google Sheets](https://sheets.google.com)
2. Buat spreadsheet baru
3. Beri nama: "Data Patroli RW15 BSI"
4. Pada Sheet1, tambahkan header di baris pertama:

```
| Tanggal | Jam | Kode Security | Nama Security | Kode Lokasi | Nama Lokasi |
```

### Langkah 2: Buat Google Apps Script

1. Di menu Google Sheets, klik **Extensions** → **Apps Script**
2. Hapus semua kode default
3. Paste kode berikut:

```javascript
function doPost(e) {
  // Parse data dari request
  var data = JSON.parse(e.postData.contents);
  
  // Buka spreadsheet
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  
  // Tambahkan baris baru dengan data
  sheet.appendRow([
    data.tanggal,
    data.jam,
    data.kodeSecurity,
    data.namaSecurity,
    data.kodeLokasi,
    data.namaLokasi
  ]);
  
  // Return response sukses
  return ContentService.createTextOutput(JSON.stringify({
    'result': 'success',
    'message': 'Data berhasil disimpan'
  })).setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  return ContentService.createTextOutput(JSON.stringify({
    'result': 'success',
    'message': 'Webhook aktif'
  })).setMimeType(ContentService.MimeType.JSON);
}
```

4. Klik **Save** (disk icon) atau tekan `Ctrl+S`
5. Beri nama project: "SipatroliWebhook"

### Langkah 3: Deploy Web App

1. Klik **Deploy** → **New deployment**
2. Klik ikon gear (⚙️) di "Select type" → pilih **Web app**
3. Isi deskripsi: "Sipatroli RW15 Webhook"
4. **Execute as**: Pilih "Me"
5. **Who has access**: Pilih "Anyone"
6. Klik **Deploy**
7. Klik **Authorize access**
8. Pilih akun Google Anda
9. Klik **Advanced** → **Go to SipatroliWebhook (unsafe)**
10. Klik **Allow**
11. Copy **Web App URL** yang muncul

### Langkah 4: Update Aplikasi

1. Buka file `index.html`
2. Cari baris:
```javascript
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxYOUR_SCRIPT_ID/exec';
```
3. Ganti dengan URL Web App Anda:
```javascript
const GOOGLE_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbxYOUR_ACTUAL_SCRIPT_ID/exec';
```

### Langkah 5: Deploy Aplikasi

Upload file `index.html` ke hosting web (GitHub Pages, Netlify, Vercel, atau hosting lainnya).

---

## 📱 Cara Pakai

### Untuk Security:

1. **Login**
   - Buka aplikasi di browser HP
   - Masukkan kode security (contoh: BSI1001)
   - Klik "Masuk"

2. **Scan QR**
   - Izinkan akses kamera
   - Arahkan kamera ke QR Code di titik patroli
   - Atau masukkan kode lokasi manual

3. **Konfirmasi**
   - Periksa data yang muncul
   - Klik "Kirim Data"

4. **Riwayat**
   - Lihat riwayat patroli hari ini di bawah scanner

---

## 🖨️ Generate QR Code Lokasi

Buka file `qr-generator.html` di browser untuk generate QR Code untuk setiap lokasi patroli.

Atau gunakan website QR Code generator gratis dengan memasukkan teks:
- `RT01-01`
- `RT02-01`
- `RT02-02`
- `RT03-01`
- `RT04-01`
- `RT04-02`

---

## 🔧 Troubleshooting

### Kamera tidak berfungsi:
- Pastikan menggunakan HTTPS (bukan HTTP)
- Izinkan akses kamera di browser
- Coba browser lain (Chrome direkomendasikan)
- Gunakan input manual sebagai alternatif

### Data tidak masuk ke Google Sheets:
- Periksa URL Web App sudah benar
- Pastikan spreadsheet tidak di-private (share dengan email Apps Script)
- Cek console browser untuk error

### QR Code tidak terbaca:
- Pastikan pencahayaan cukup
- Jarak kamera dengan QR Code 10-30 cm
- Pastikan QR Code tidak blur

---

## 📝 Catatan

- Data riwayat disimpan di localStorage browser (7 hari)
- Jika koneksi internet terputus, data tetap tersimpan lokal
- Gunakan browser modern (Chrome, Firefox, Safari, Edge)
- Disarankan menggunakan HP dengan kamera yang baik

---

## 🎨 Kustomisasi Warna

Edit bagian CSS di `index.html` untuk mengubah warna:

```css
/* Warna utama biru */
--primary-color: #2563eb;
--primary-dark: #1e3a8a;
```

---

Dibuat untuk RW.15 BSI - Security Patrol System
