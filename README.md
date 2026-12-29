NotificationAPP-Chat
Aplikasi mobile untuk mata kuliah Aplikasi Mobile. Aplikasi ini menggabungkan
login dan register Firebase, notifikasi push Firebase Cloud Messaging (FCM),
kotak masuk notifikasi dari backend, profil mahasiswa, serta fitur chat
seperti WhatsApp lengkap dengan status online, tanda terkirim, dan tanda
sudah dibaca.
Fitur
Login dan register akun dengan Firebase Authentication
Profil mahasiswa: nama, NIM, program studi, angkatan, dan nomor HP
Push notification dengan Firebase Cloud Messaging
Kotak masuk notifikasi dari web admin backend
Dashboard aktivitas berisi chat dan notifikasi terbaru
Daftar chat, kontak, dan ruang chat 1 lawan 1
Status online dan terakhir dilihat
Tanda pesan terkirim dan sudah dibaca
Tombol telepon dari halaman profil lawan chat
Web admin untuk mengelola user, device, dan mengirim notifikasi
Teknologi
Flutter dan Dart untuk aplikasi mobile
Firebase Authentication dan Firebase Cloud Messaging
Python dan Flask untuk backend REST API
MySQL untuk database
ngrok untuk membuka backend lokal ke HP fisik
Struktur Folder
.
├── login_firebase/      # Aplikasi Flutter
│   ├── android/
│   ├── lib/
│   │   ├── api/         # Konfigurasi dan pemanggilan REST API
│   │   ├── models/      # Model profil, notifikasi, chat, dan aktivitas
│   │   ├── screens/     # Dashboard, profil, inbox, chat, register
│   │   ├── utils/       # Format waktu chat
│   │   └── widgets/     # Widget chat dan dashboard
│   └── test/
└── notification_api/    # Backend Flask
    ├── routes/          # Endpoint mobile, chat, dan admin
    ├── static/          # CSS dan JavaScript web admin
    ├── templates/       # Halaman web admin
    ├── schema.sql       # Schema database utama
    ├── schema_chat.sql  # Schema tambahan fitur chat
    └── seed.sql         # Data contoh opsional
Persiapan
Yang perlu disiapkan:
Flutter SDK
Python 3
MySQL, misalnya dari Laragon
Project Firebase dengan Authentication dan Cloud Messaging aktif
File service-account.json dari Firebase Console
File service-account.json dan .env tidak ikut ke repository karena
berisi data rahasia. Salin service-account.json secara manual ke folder
notification_api/.
Database
Buat database dari HeidiSQL atau terminal MySQL. Urutannya:
Jalankan notification_api/schema.sql
Jalankan notification_api/schema_chat.sql
notification_api/seed.sql hanya data contoh dan boleh dilewati
schema_chat.sql bersifat aditif dan aman dijalankan berulang. File itu
menambah tabel chat dan kolom users.last_seen_at tanpa menghapus data lama.
Backend
Buat file notification_api/.env berdasarkan contoh berikut, lalu sesuaikan
dengan database dan kunci admin sendiri:
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=kampus_notif
ADMIN_API_KEY=ganti-dengan-kunci-admin-sendiri
SERVICE_ACCOUNT_FILE=
HOST=0.0.0.0
PORT=5000
Jalankan backend:
cd notification_api
python -m pip install -r requirements.txt
python app.py
Backend berjalan di http://localhost:5000. Cek kesehatan API melalui
http://localhost:5000/api/health.
Untuk HP fisik, buka backend lokal dengan ngrok di terminal terpisah:
ngrok http 5000
Salin alamat HTTPS dari bagian Forwarding, lalu tambahkan /api di
belakangnya untuk dipakai aplikasi Flutter.
Aplikasi Flutter
Pasang dependency:
cd login_firebase
flutter pub get
Jalankan mode debug di HP dengan alamat ngrok:
flutter run --debug --dart-define=API_BASE_URL=https://domain-ngrok-kamu/api
Build APK debug khusus arm64-v8a:
flutter build apk --debug --target-platform android-arm64 --dart-define=API_BASE_URL=https://domain-ngrok-kamu/api
Build APK release khusus arm64-v8a:
flutter build apk --release --target-platform android-arm64 --dart-define=API_BASE_URL=https://domain-ngrok-kamu/api
Aplikasi memakai package com.example.login_firebase, minimum Android 11
(API 30), dan APK hanya berisi ABI arm64-v8a agar ukuran file lebih kecil.
Endpoint Utama
Semua endpoint mobile memakai header:
Authorization: Bearer <Firebase ID token>
Method
Endpoint
Fungsi
POST
/api/me/login
Sinkronisasi user setelah login Firebase
GET
/api/me
Melihat profil sendiri
PUT
/api/me
Mengubah profil sendiri
POST
/api/me/devices
Mendaftarkan token FCM
DELETE
/api/me/devices/<fcm_token>
Menghapus token FCM
GET
/api/me/notifications
Kotak masuk notifikasi
PATCH
/api/me/notifications/<id>/read
Menandai notifikasi dibaca
PATCH
/api/me/notifications/read-all
Menandai semua notifikasi dibaca
GET
/api/me/contacts
Daftar kontak chat
GET
/api/me/chats
Daftar percakapan
POST
/api/me/chats
Membuat atau membuka percakapan
GET
/api/me/chats/<chat_id>/messages
Riwayat pesan
POST
/api/me/chats/<chat_id>/messages
Mengirim pesan
PATCH
/api/me/chats/<chat_id>/read
Menandai chat dibaca
Endpoint admin tersedia di /api/users, /api/devices,
/api/notifications, /api/prodi, dan /api/stats, serta dilindungi
ADMIN_API_KEY.
Catatan Keamanan
Jangan commit file berikut:
notification_api/.env
notification_api/service-account.json
Auto-Setup.ps1
Auto-Setup.txt
File-file tersebut sudah dimasukkan ke .gitignore.
Pembuat
Muhammad Aditya Saputra
NIM 1124160009
