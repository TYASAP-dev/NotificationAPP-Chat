# NotificationAPP-Chat

Aplikasi mobile mata kuliah **Aplikasi Mobile (KB1185)** yang menggabungkan
login dan register Firebase, push notification Firebase Cloud Messaging (FCM),
kotak masuk notifikasi dari backend, profil mahasiswa, serta fitur chat
seperti WhatsApp lengkap dengan status online, tanda terkirim, dan tanda
sudah dibaca.

Aplikasi ini dibangun bertahap mengikuti materi perkuliahan:

| Materi | Topik | Implementasi di repository ini |
| --- | --- | --- |
| P8 | Firebase | Login dan register dengan Firebase Authentication |
| P9 | Firebase Cloud Messaging | Push notification ke HP dan pendaftaran token FCM |
| P10 | Dasar API dan REST API | Backend Python Flask + MySQL di `notification_api/` |
| P11 | Flutter memakai REST API | Aplikasi Flutter terhubung ke backend lewat HTTP |
| P12 | Fitur chat | Chat 1 lawan 1 seperti WhatsApp, status online, dan tanda baca |

## Video Penjelasan

Penjelasan repository dan demonstrasi aplikasi ini dapat ditonton di YouTube:

▶️ **[Tonton Video Penjelasan NotificationAPP-Chat](https://www.youtube.com/watch?v=GANTI_DENGAN_ID_VIDEO)**

<!-- Setelah video diunggah, ganti GANTI_DENGAN_ID_VIDEO pada tautan di atas
     dengan ID video YouTube yang sebenarnya. -->

## Fungsi Aplikasi

NotificationAPP-Chat dibuat sebagai media praktik membangun aplikasi mobile
yang terhubung ke layanan cloud dan backend sendiri. Fungsinya antara lain:

- **Autentikasi pengguna** — mahasiswa dapat membuat akun dan masuk dengan
  email serta kata sandi melalui Firebase Authentication.
- **Profil mahasiswa** — nama, NIM, program studi, angkatan, dan nomor HP
  tersimpan di database backend dan dapat diubah dari aplikasi.
- **Penyampaian informasi kampus** — admin dapat mengirim notifikasi dari
  web admin, lalu notifikasi tampil sebagai push notification di HP dan
  tersimpan di kotak masuk aplikasi.
- **Komunikasi antar-pengguna** — pengguna dapat memilih kontak, memulai
  percakapan 1 lawan 1, mengirim dan menerima pesan, melihat status online
  atau terakhir dilihat, serta mengetahui pesan sudah terkirim dan dibaca.
- **Pembelajaran arsitektur client–server** — aplikasi Flutter berperan
  sebagai client, Flask menyediakan REST API, MySQL menyimpan data, dan
  Firebase menangani autentikasi serta pengiriman push notification.

## Fitur Utama

- Login dan register akun dengan Firebase Authentication
- Profil mahasiswa: nama, NIM, program studi, angkatan, dan nomor HP
- Push notification dengan Firebase Cloud Messaging (FCM)
- Notifikasi tampil saat aplikasi di foreground, background, dan tertutup
- Kotak masuk notifikasi dari web admin backend
- Dashboard aktivitas berisi chat dan notifikasi terbaru
- Daftar chat, daftar kontak, dan ruang chat 1 lawan 1
- Status online dan terakhir dilihat (*last seen*)
- Tanda pesan terkirim dan sudah dibaca
- Tombol telepon dari halaman profil lawan chat
- Web admin untuk mengelola user, device, dan mengirim notifikasi

## Teknologi yang Digunakan

| Bagian | Teknologi |
| --- | --- |
| Aplikasi mobile | Flutter dan Dart |
| Autentikasi | Firebase Authentication |
| Push notification | Firebase Cloud Messaging (FCM) |
| Notifikasi lokal | `flutter_local_notifications` |
| Komunikasi API | HTTP dengan package `http` |
| Backend | Python dan Flask |
| Database | MySQL |
| Akses HP fisik ke backend lokal | ngrok |

Package utama aplikasi Flutter:

```yaml
firebase_core: ^5.3.0
firebase_auth: ^7.2.0
firebase_messaging: ^17.2.0
flutter_local_notifications: ^23.2.0
http: ^1.7.0
url_launcher: ^6.3.3
```

Package utama backend:

```text
flask>=3.0
pymysql>=1.1
python-dotenv>=1.0
google-auth>=2.20
requests>=2.31
```

## Arsitektur Sistem

```mermaid
flowchart LR
    A[Aplikasi Flutter<br/>login_firebase] -->|Login dan register| B[Firebase<br/>Authentication]
    A -->|REST API + Firebase ID token| C[Backend Flask<br/>notification_api]
    C -->|Query data| D[(MySQL<br/>kampus_notif)]
    C -->|Kirim push notification| E[Firebase Cloud<br/>Messaging]
    E -->|Notifikasi dan pesan chat| A
    F[Web Admin] -->|Kelola user dan kirim notifikasi| C
```

Alur kerjanya:

1. Pengguna login atau register melalui Firebase Authentication.
2. Aplikasi menerima Firebase ID token, lalu mengirimkannya ke backend
   sebagai header `Authorization: Bearer <Firebase ID token>`.
3. Backend memverifikasi token, menyinkronkan profil pengguna ke MySQL,
   dan mendaftarkan token FCM perangkat.
4. Data profil, notifikasi, kontak, dan chat diambil dari REST API Flask.
5. Saat admin mengirim notifikasi atau pengguna mengirim pesan chat,
   backend meneruskannya ke HP tujuan melalui FCM.
6. Ketika notifikasi chat ditekan, aplikasi membuka ruang chat yang sesuai.

## Struktur Folder

```text
.
├── docs/
│   └── screenshots/     # Bukti screenshot pengujian fitur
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
```

## Prasyarat

Sebelum menginstal, siapkan:

- Git
- Flutter SDK dan Dart SDK
- Android Studio atau perangkat Android fisik
- Python 3
- MySQL, misalnya dari Laragon
- Project Firebase dengan **Authentication** dan **Cloud Messaging** aktif
- File `service-account.json` dari Firebase Console
- ngrok, apabila aplikasi dijalankan di HP fisik dan backend masih lokal

Aplikasi memakai package `com.example.login_firebase`, minimum Android 11
(API 30), dan APK dibangun khusus ABI `arm64-v8a` agar ukurannya lebih kecil.

## Cara Menginstal dan Setup

### 1. Clone repository

```powershell
git clone https://github.com/TYASAP-dev/NotificationAPP-Chat.git
cd NotificationAPP-Chat
```

### 2. Setup Firebase

1. Buka [Firebase Console](https://firebase.google.com/).
2. Buat atau pilih project Firebase.
3. Aktifkan **Authentication → Sign-in method → Email/Password**.
4. Daftarkan aplikasi Android dengan package name:

   ```text
   com.example.login_firebase
   ```

5. Unduh `google-services.json`, lalu letakkan di:

   ```text
   login_firebase/android/app/google-services.json
   ```

6. Pastikan konfigurasi Firebase pada
   `login_firebase/lib/firebase_options.dart` sesuai dengan project Firebase
   yang digunakan.
7. Pada **Project settings → Service accounts**, buat private key dan unduh
   file JSON-nya.
8. Salin file tersebut ke folder backend dengan nama:

   ```text
   notification_api/service-account.json
   ```

File `service-account.json` berisi kredensial rahasia, sehingga tidak ikut
ke repository dan tidak boleh dibagikan.

### 3. Setup database

Nyalakan MySQL dari Laragon, kemudian jalankan file SQL secara berurutan
melalui HeidiSQL atau terminal MySQL:

```powershell
mysql -u root < notification_api/schema.sql
mysql -u root < notification_api/schema_chat.sql
```

Urutan tersebut membuat database `kampus_notif` beserta tabel pengguna,
perangkat, notifikasi, penerima notifikasi, percakapan, anggota percakapan,
dan pesan chat.

File `notification_api/seed.sql` hanya berisi data contoh dan boleh
dilewati:

```powershell
mysql -u root < notification_api/seed.sql
```

`schema_chat.sql` bersifat aditif dan aman dijalankan berulang. File itu
menambah tabel chat dan kolom `users.last_seen_at` tanpa menghapus data lama.

### 4. Setup backend

Buat file `notification_api/.env`, lalu sesuaikan isinya dengan database dan
kunci admin sendiri:

```dotenv
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=kampus_notif
ADMIN_API_KEY=ganti-dengan-kunci-admin-sendiri
SERVICE_ACCOUNT_FILE=
HOST=0.0.0.0
PORT=5000
```

Instal dependency Python dan jalankan backend:

```powershell
cd notification_api
python -m pip install -r requirements.txt
python app.py
```

Backend berjalan di `http://localhost:5000`. Periksa kesehatan API melalui:

```text
http://localhost:5000/api/health
```

Apabila endpoint tersebut memberikan respons berhasil, backend dan koneksi
database sudah berjalan.

### 5. Membuka backend untuk HP fisik

Apabila aplikasi dijalankan di HP fisik, buka backend lokal dengan ngrok di
terminal terpisah:

```powershell
ngrok http 5000
```

Salin alamat HTTPS dari bagian **Forwarding**, misalnya:

```text
https://domain-ngrok-kamu.ngrok-free.app
```

Alamat API yang dipakai aplikasi adalah alamat tersebut ditambah `/api`:

```text
https://domain-ngrok-kamu.ngrok-free.app/api
```

### 6. Setup dan menjalankan aplikasi Flutter

Pasang dependency Flutter:

```powershell
cd login_firebase
flutter pub get
```

Jalankan aplikasi di HP fisik dengan alamat ngrok:

```powershell
flutter run --debug --dart-define=API_BASE_URL=https://domain-ngrok-kamu.ngrok-free.app/api
```

Untuk emulator Android, alamat backend bawaan aplikasi adalah
`http://10.0.2.2:5000/api`, sehingga aplikasi dapat dijalankan dengan:

```powershell
flutter run --debug
```

### 7. Build APK

Build APK debug khusus `arm64-v8a`:

```powershell
flutter build apk --debug --target-platform android-arm64 --dart-define=API_BASE_URL=https://domain-ngrok-kamu.ngrok-free.app/api
```

Build APK release khusus `arm64-v8a`:

```powershell
flutter build apk --release --target-platform android-arm64 --dart-define=API_BASE_URL=https://domain-ngrok-kamu.ngrok-free.app/api
```

Hasil build berada di:

```text
login_firebase/build/app/outputs/flutter-apk/app-release.apk
```

## Implementasi

### Aplikasi Flutter

Implementasi sisi aplikasi berada di folder `login_firebase/`:

- `lib/main.dart` menjadi titik masuk aplikasi dan menginisialisasi Firebase.
- `lib/notification_service.dart` mengatur izin notifikasi, token FCM,
  notifikasi foreground, dan membuka halaman tujuan saat notifikasi ditekan.
- `lib/api/api_config.dart` menyimpan alamat dasar API yang dapat diganti
  melalui `--dart-define=API_BASE_URL`.
- `lib/api/api_service.dart` menangani pemanggilan REST API ke backend.
- `lib/models/` berisi model profil pengguna, notifikasi, chat, dan
  aktivitas dashboard.
- `lib/screens/` berisi halaman dashboard, profil, kotak masuk, daftar
  chat, kontak, ruang chat, dan register.
- `lib/widgets/` berisi komponen tampilan chat dan dashboard yang dipakai
  berulang.
- `lib/utils/chat_format.dart` mengatur format waktu pada fitur chat.

### Backend Flask

Implementasi sisi server berada di folder `notification_api/`:

- `app.py` menjalankan aplikasi Flask dan mendaftarkan seluruh blueprint.
- `auth.py` memverifikasi Firebase ID token dari aplikasi.
- `db.py` mengatur koneksi ke database MySQL.
- `fcm.py` dan `push.py` mengirim push notification melalui FCM.
- `routes/mobile_api.py` menyediakan endpoint profil, device, dan notifikasi.
- `routes/chat_api.py` menyediakan endpoint kontak, percakapan, pesan,
  status online, dan tanda baca.
- `routes/admin_api.py` menyediakan endpoint pengelolaan data untuk admin.
- `routes/web.py`, `templates/`, dan `static/` membentuk web admin.

### Database

Database `kampus_notif` menyimpan data yang tidak dikelola Firebase:

| Tabel | Fungsi |
| --- | --- |
| `users` | Profil mahasiswa dan penghubung ke akun Firebase |
| `devices` | Token FCM setiap perangkat pengguna |
| `notifications` | Notifikasi yang dikirim admin |
| `notification_recipients` | Penerima notifikasi dan status sudah dibaca |
| `conversations` | Ruang percakapan antar-pengguna |
| `conversation_members` | Anggota percakapan, status terkirim, dan status dibaca |
| `messages` | Isi dan waktu pesan chat |

## Endpoint Utama

Semua endpoint mobile memakai header:

```http
Authorization: Bearer <Firebase ID token>
```

| Method | Endpoint | Fungsi |
| --- | --- | --- |
| `POST` | `/api/me/login` | Sinkronisasi user setelah login Firebase |
| `GET` | `/api/me` | Melihat profil sendiri |
| `PUT` | `/api/me` | Mengubah profil sendiri |
| `POST` | `/api/me/devices` | Mendaftarkan token FCM |
| `DELETE` | `/api/me/devices/<fcm_token>` | Menghapus token FCM |
| `GET` | `/api/me/notifications` | Kotak masuk notifikasi |
| `PATCH` | `/api/me/notifications/<id>/read` | Menandai notifikasi dibaca |
| `PATCH` | `/api/me/notifications/read-all` | Menandai semua notifikasi dibaca |
| `GET` | `/api/me/contacts` | Daftar kontak chat |
| `GET` | `/api/me/chats` | Daftar percakapan |
| `POST` | `/api/me/chats` | Membuat atau membuka percakapan |
| `GET` | `/api/me/chats/<chat_id>/messages` | Riwayat pesan |
| `POST` | `/api/me/chats/<chat_id>/messages` | Mengirim pesan |
| `PATCH` | `/api/me/chats/<chat_id>/read` | Menandai chat dibaca |

Endpoint admin tersedia di `/api/users`, `/api/devices`,
`/api/notifications`, `/api/prodi`, dan `/api/stats`, serta dilindungi
`ADMIN_API_KEY`.

## Hasil Pengujian Fitur

Pengujian dilakukan dengan menjalankan backend Flask, database MySQL, dan
aplikasi Flutter pada perangkat Android. Screenshot berikut menunjukkan
fitur utama aplikasi berjalan dengan baik.

| No | Fitur yang Diuji | Screenshot Pengujian | Hasil |
| ---: | --- | --- | --- |
| 1 | Register akun Firebase | ![Register akun](docs/screenshots/01-register.png) | ✅ Berhasil, akun baru terdaftar |
| 2 | Login akun Firebase | ![Login akun](docs/screenshots/02-login.png) | ✅ Berhasil, pengguna masuk ke dashboard |
| 3 | Dashboard aktivitas | ![Dashboard](docs/screenshots/03-dashboard.png) | ✅ Berhasil, chat dan notifikasi terbaru tampil |
| 4 | Profil mahasiswa | ![Profil mahasiswa](docs/screenshots/04-profil.png) | ✅ Berhasil, profil tampil dan dapat diubah |
| 5 | Push notification FCM | ![Push notification](docs/screenshots/05-push-notification.png) | ✅ Berhasil, notifikasi masuk ke HP |
| 6 | Kotak masuk notifikasi | ![Kotak masuk](docs/screenshots/06-inbox.png) | ✅ Berhasil, notifikasi tersimpan dan dapat ditandai dibaca |
| 7 | Daftar chat | ![Daftar chat](docs/screenshots/07-daftar-chat.png) | ✅ Berhasil, percakapan dan pesan terakhir tampil |
| 8 | Daftar kontak | ![Daftar kontak](docs/screenshots/08-kontak.png) | ✅ Berhasil, kontak dapat dipilih untuk memulai chat |
| 9 | Ruang chat | ![Ruang chat](docs/screenshots/09-ruang-chat.png) | ✅ Berhasil, pesan terkirim dan diterima |
| 10 | Status online dan tanda baca | ![Status online dan tanda baca](docs/screenshots/10-status-online-tanda-baca.png) | ✅ Berhasil, status online, terakhir dilihat, dan tanda baca tampil |
| 11 | Web admin backend | ![Web admin](docs/screenshots/11-web-admin.png) | ✅ Berhasil, admin dapat mengelola data dan mengirim notifikasi |

Berdasarkan hasil pengujian tersebut, fitur autentikasi, profil, push
notification, kotak masuk, dashboard, dan chat berjalan sempurna serta
saling terhubung antara aplikasi Flutter, Firebase, backend Flask, dan
database MySQL.

## Catatan Keamanan

Jangan commit file berikut:

```text
notification_api/.env
notification_api/service-account.json
Auto-Setup.ps1
Auto-Setup.txt
```

File-file tersebut sudah dimasukkan ke `.gitignore`. Kunci API Firebase pada
aplikasi klien tetap perlu dibatasi penggunaannya melalui Google Cloud
Console agar hanya dapat dipakai oleh aplikasi dan domain yang semestinya.

## Pembuat

**Muhammad Aditya Saputra**  
NIM 1124160009  
Mata Kuliah Aplikasi Mobile
