# Midtrans Payment Integration Setup

## Konfigurasi

Tambahkan konfigurasi berikut ke file `.env`:

```env
# Midtrans Configuration
MIDTRANS_SERVER_KEY=your_server_key_here
MIDTRANS_CLIENT_KEY=your_client_key_here
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_IS_SANITIZED=true
MIDTRANS_IS_3DS=true
```

## Setup Akun Midtrans Sandbox

1. Daftar akun di [Midtrans Dashboard](https://dashboard.midtrans.com/)
2. Login ke dashboard dan pilih **Sandbox** mode
3. Salin **Server Key** dan **Client Key** dari menu **Settings > Access Keys**
4. Masukkan key-key tersebut ke file `.env`

## Testing Payment

### Test Cards (Sandbox Mode)

Untuk testing di sandbox mode, gunakan kartu kredit test berikut:

-   **Visa**: 4811 1111 1111 1114
-   **Mastercard**: 5211 1111 1111 1117
-   **CVV**: Isi dengan angka apa saja (contoh: 123)
-   **Expiry Date**: Isi dengan tanggal masa depan (contoh: 12/25)

### Test Payment Methods

Di sandbox mode, Anda dapat menggunakan berbagai metode pembayaran:

-   Credit Card
-   Bank Transfer (BCA, Mandiri, BNI, dll)
-   E-Wallet (GoPay, OVO, DANA, LinkAja)
-   Convenience Store (Alfamart, Indomaret)

## Callback URL

Pastikan untuk mengkonfigurasi callback URL di Midtrans Dashboard:

-   **Notification URL**: `https://yourdomain.com/payment/notification`

## Fitur yang Telah Diimplementasikan

1. ✅ Integrasi Midtrans Snap API
2. ✅ Halaman pembayaran dengan Snap popup
3. ✅ Callback handler untuk update status pembayaran
4. ✅ Update status order otomatis setelah pembayaran berhasil
5. ✅ Tampilan status pembayaran di halaman order
6. ✅ Redirect setelah pembayaran (success/error)

## Flow Pembayaran

1. Customer membuat order
2. Customer mengklik tombol "Bayar Sekarang" di halaman detail order
3. Sistem memanggil Midtrans Snap API untuk mendapatkan payment token
4. Popup Midtrans muncul untuk proses pembayaran
5. Setelah pembayaran, Midtrans mengirimkan notification ke callback URL
6. Sistem update status pembayaran dan order secara otomatis
7. Customer di-redirect ke halaman success/error

## Status Pembayaran

-   `pending`: Menunggu pembayaran
-   `paid`: Pembayaran berhasil
-   `failed`: Pembayaran gagal
-   `expired`: Pembayaran kadaluarsa
-   `cancelled`: Pembayaran dibatalkan

## Production Mode

Untuk menggunakan production mode:

1. Ubah `MIDTRANS_IS_PRODUCTION=true` di `.env`
2. Pastikan menggunakan production Server Key dan Client Key
3. Update callback URL di Midtrans Dashboard dengan domain production
