# NotificationAPP-GPS

Aplikasi mobile mata kuliah **Aplikasi Mobile (KB1185)** yang menggabungkan
login dan register Firebase, push notification Firebase Cloud Messaging (FCM),
kotak masuk notifikasi dari backend, profil mahasiswa, fitur chat seperti
WhatsApp, serta **pelacak lari berbasis GPS** lengkap dengan peta rute,
statistik jarak, waktu, dan pace, ringkasan hasil, dan riwayat lari per
pengguna yang tersimpan di server.

Aplikasi ini dibangun bertahap mengikuti materi perkuliahan:

| Materi | Topik | Implementasi di repository ini |
| --- | --- | --- |
| P8 | Firebase | Login dan register dengan Firebase Authentication |
| P9 | Firebase Cloud Messaging | Push notification ke HP dan pendaftaran token FCM |
| P10 | Dasar API dan REST API | Backend Python Flask + MySQL di `notification_api/` |
| P11 | Flutter memakai REST API | Aplikasi Flutter terhubung ke backend lewat HTTP |
| P12 | Fitur chat | Chat 1 lawan 1 seperti WhatsApp, status online, dan tanda baca |
| P13 | Pelacak lari GPS | Pelacak lari, peta rute, ringkasan hasil, dan riwayat lari per pengguna |

## Fungsi Aplikasi

NotificationAPP-GPS dibuat sebagai media praktik membangun aplikasi mobile
yang terhubung ke layanan cloud, backend sendiri, dan sensor GPS perangkat.
Fungsinya antara lain:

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
- **Pencatatan aktivitas lari** — pengguna dapat memulai sesi lari, melihat
  rute secara langsung di peta, memantau jarak, durasi, dan pace, menjeda
  dan melanjutkan sesi, lalu menyimpan hasilnya ke riwayat di server.
- **Pembelajaran arsitektur client–server** — aplikasi Flutter berperan
  sebagai client, Flask menyediakan REST API, MySQL menyimpan data, Firebase
  menangani autentikasi dan push notification, dan GPS perangkat menyediakan
  titik lokasi selama sesi lari.

## Fitur Utama

- Login dan register akun dengan Firebase Authentication
- Profil mahasiswa: nama, NIM, program studi, angkatan, dan nomor HP
- Push notification dengan Firebase Cloud Messaging (FCM)
- Kotak masuk notifikasi dari web admin backend
- Dashboard aktivitas berisi chat, notifikasi terbaru, dan kartu Lari
- Daftar chat, daftar kontak, dan ruang chat 1 lawan 1
- Status online, terakhir dilihat, tanda terkirim, dan tanda sudah dibaca
- **Pelacak lari GPS** — Start, Jeda, Lanjut, dan Finish dengan rute yang
  digambar langsung di peta OpenStreetMap (tanpa API key)
- **Statistik real-time** — jarak, durasi, pace saat ini, dan pace rata-rata
- **Nama jalan** — lokasi awal lari terdeteksi otomatis dari koordinat GPS
- **Ringkasan hasil** — total jarak, durasi, pace rata-rata, dan pace per
  kilometer (split) setelah Finish
- **Riwayat lari per pengguna** — hasil lari tersimpan di server dan hanya
  dapat diakses oleh pemilik akun, mendukung muat bertahap dan hapus riwayat
- **Detail rute** — peta rute lengkap beserta split per kilometer
- **Kartu Lari di Dashboard** — total jarak dan ringkasan lari terakhir
- **Tetap berjalan di latar belakang** — foreground service menjaga GPS
  tetap merekam saat layar mati, dengan notifikasi "Sedang lari"
- Web admin untuk mengelola user, device, mengirim notifikasi, dan melihat
  riwayat lari semua pengguna beserta gambar rutenya

## Teknologi yang Digunakan

| Bagian | Teknologi |
| --- | --- |
| Aplikasi mobile | Flutter dan Dart |
| Autentikasi | Firebase Authentication |
| Push notification | Firebase Cloud Messaging (FCM) |
| Notifikasi lokal | `flutter_local_notifications` |
| Komunikasi API | HTTP dengan package `http` |
| GPS | `geolocator` dan `geocoding` |
| Peta | `flutter_map` + OpenStreetMap dan `latlong2` |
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
geolocator: ^14.0.1
flutter_map: ^8.4.0
latlong2: ^0.10.1
geocoding: ^5.1.0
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
    F[Web Admin] -->|Kelola user, notifikasi, dan riwayat lari| C
    G[GPS Perangkat] -->|Titik lokasi selama lari| A
    A -->|Simpan hasil dan titik rute| C
```

Alur kerjanya:

1. Pengguna login atau register melalui Firebase Authentication.
2. Aplikasi menerima Firebase ID token, lalu mengirimkannya ke backend
   sebagai header `Authorization: Bearer <Firebase ID token>`.
3. Backend memverifikasi token, menyinkronkan profil pengguna ke MySQL,
   dan mendaftarkan token FCM perangkat.
4. Data profil, notifikasi, kontak, chat, dan riwayat lari diambil dari
   REST API Flask.
5. Saat sesi lari dimulai, aplikasi merekam titik GPS, menggambar rute di
   peta, dan menghitung jarak, durasi, serta pace secara langsung.
6. Setelah Finish, hasil lari beserta titik rutenya dikirim ke backend dan
   tersimpan sebagai riwayat milik pengguna tersebut.
7. Saat admin mengirim notifikasi atau pengguna mengirim pesan chat,
   backend meneruskannya ke HP tujuan melalui FCM.

## Struktur Folder

```text
.
├── docs/
│   ├── screenshots/     # Bukti screenshot pengujian fitur
│   └── videos/          # Bukti video hasil pengujian GPS
├── login_firebase/      # Aplikasi Flutter
│   ├── android/         # Konfigurasi Android dan izin lokasi
│   ├── lib/
│   │   ├── api/         # Konfigurasi dan pemanggilan REST API
│   │   ├── models/      # Model profil, notifikasi, chat, aktivitas, lari
│   │   ├── screens/     # Dashboard, profil, inbox, chat, pelacak lari
│   │   ├── services/    # RunTracker dan layanan GPS
│   │   ├── utils/       # Format waktu chat
│   │   └── widgets/     # Widget chat, dashboard, peta, dan statistik lari
│   └── test/            # Unit test chat dan RunTracker
└── notification_api/    # Backend Flask
    ├── routes/          # Endpoint mobile, chat, lari, dan admin
    ├── static/          # CSS dan JavaScript web admin
    ├── templates/       # Halaman web admin, termasuk halaman Lari
    ├── schema.sql       # Schema database utama
    ├── schema_chat.sql  # Schema tambahan fitur chat
    ├── schema_lari.sql  # Schema tambahan pelacak lari
    └── seed.sql         # Data contoh opsional
```

## Prasyarat

Sebelum menginstal, siapkan:

- Git
- Flutter SDK dan Dart SDK
- Android Studio atau perangkat Android fisik dengan GPS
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
git clone https://github.com/TYASAP-dev/NotificationAPP-GPS.git
cd NotificationAPP-GPS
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
mysql -u root < notification_api/schema_lari.sql
```

Urutan tersebut membuat database `kampus_notif` beserta tabel pengguna,
perangkat, notifikasi, penerima notifikasi, percakapan, anggota percakapan,
pesan chat, sesi lari, dan titik rute lari.

File `notification_api/seed.sql` hanya berisi data contoh dan boleh
dilewati:

```powershell
mysql -u root < notification_api/seed.sql
```

`schema_chat.sql` dan `schema_lari.sql` bersifat aditif dan aman dijalankan
berulang. Keduanya hanya menambah tabel dan kolom baru tanpa menghapus data
lama.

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

Pengujian pelacak lari sebaiknya dilakukan di HP fisik di luar ruangan agar
titik GPS yang terekam adalah lokasi sebenarnya. Saat pertama kali membuka
menu Lari, izinkan akses lokasi yang diminta aplikasi.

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
- `lib/api/api_service.dart` menangani pemanggilan REST API ke backend,
  termasuk simpan dan ambil riwayat lari.
- `lib/models/` berisi model profil pengguna, notifikasi, chat, aktivitas
  dashboard, dan data lari.
- `lib/screens/` berisi halaman dashboard, profil, kotak masuk, daftar
  chat, kontak, ruang chat, register, pelacak lari, riwayat lari, dan
  detail rute.
- `lib/services/run_tracker.dart` menghitung jarak, durasi, pace, dan split
  per kilometer dari titik GPS yang terekam.
- `lib/services/location_service.dart` mengatur izin lokasi, aliran titik
  GPS, dan nama jalan dari koordinat.
- `lib/widgets/` berisi komponen tampilan chat, dashboard, peta rute, dan
  statistik lari yang dipakai berulang.
- `test/run_test.dart` berisi unit test perhitungan RunTracker.

### Backend Flask

Implementasi sisi server berada di folder `notification_api/`:

- `app.py` menjalankan aplikasi Flask dan mendaftarkan seluruh blueprint.
- `auth.py` memverifikasi Firebase ID token dari aplikasi.
- `db.py` mengatur koneksi ke database MySQL, termasuk penyimpanan banyak
  titik rute sekaligus.
- `fcm.py` dan `push.py` mengirim push notification melalui FCM.
- `routes/mobile_api.py` menyediakan endpoint profil, device, dan notifikasi.
- `routes/chat_api.py` menyediakan endpoint kontak, percakapan, pesan,
  status online, dan tanda baca.
- `routes/run_api.py` menyediakan endpoint simpan hasil lari, riwayat lari
  per pengguna, detail rute, hapus riwayat, dan data lari untuk admin.
- `routes/admin_api.py` menyediakan endpoint pengelolaan data untuk admin.
- `routes/web.py`, `templates/`, dan `static/` membentuk web admin,
  termasuk halaman Lari.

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
| `runs` | Sesi lari: waktu, jarak, durasi, pace, dan pemiliknya |
| `run_points` | Titik koordinat rute dari setiap sesi lari |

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
| `GET` | `/api/me/notifications` | Kotak masuk notifikasi |
| `GET` | `/api/me/contacts` | Daftar kontak chat |
| `GET` | `/api/me/chats` | Daftar percakapan |
| `POST` | `/api/me/chats/<chat_id>/messages` | Mengirim pesan |
| `POST` | `/api/me/runs` | Menyimpan hasil lari beserta titik rutenya |
| `GET` | `/api/me/runs` | Daftar riwayat lari pengguna |
| `GET` | `/api/me/runs/<id>` | Detail satu sesi lari |
| `DELETE` | `/api/me/runs/<id>` | Menghapus satu sesi lari |

Endpoint admin tersedia di `/api/users`, `/api/devices`,
`/api/notifications`, `/api/prodi`, `/api/stats`, `/api/runs`, dan
`/api/runs/<id>`, serta dilindungi `ADMIN_API_KEY`.

## Hasil Pengujian Fitur

Pengujian dilakukan dengan menjalankan backend Flask, database MySQL, dan
aplikasi Flutter pada perangkat Android fisik dengan GPS asli di luar
ruangan. Screenshot berikut menunjukkan fitur utama aplikasi berjalan dengan
baik.

| No | Fitur yang Diuji | Screenshot Pengujian | Hasil |
| ---: | --- | --- | --- |
| 1 | Login akun Firebase | ![Login akun](docs/screenshots/01-login.png) | ✅ Berhasil, pengguna masuk ke dashboard |
| 2 | Dashboard dan kartu Lari | ![Dashboard dan kartu Lari](docs/screenshots/02-dashboard-kartu-lari.png) | ✅ Berhasil, total jarak dan lari terakhir tampil |
| 3 | Izin lokasi | ![Izin lokasi](docs/screenshots/03-izin-lokasi.png) | ✅ Berhasil, aplikasi meminta dan menerima izin GPS |
| 4 | Pelacak lari dan peta rute | ![Pelacak lari](docs/screenshots/04-pelacak-lari.png) | ✅ Berhasil, rute tergambar dan statistik berjalan |
| 5 | Jeda dan lanjut sesi | ![Jeda dan lanjut](docs/screenshots/05-jeda-lanjut.png) | ✅ Berhasil, sesi berhenti sementara lalu dilanjutkan |
| 6 | Ringkasan hasil lari | ![Ringkasan hasil](docs/screenshots/06-ringkasan-hasil.png) | ✅ Berhasil, jarak, durasi, pace, dan split tampil |
| 7 | Riwayat lari per pengguna | ![Riwayat lari](docs/screenshots/07-riwayat-lari.png) | ✅ Berhasil, hasil lari tersimpan dan tampil di riwayat |
| 8 | Detail rute lari | ![Detail rute](docs/screenshots/08-detail-rute.png) | ✅ Berhasil, peta rute dan split per kilometer tampil |
| 9 | Fitur chat | ![Fitur chat](docs/screenshots/09-chat.png) | ✅ Berhasil, pesan terkirim dan diterima |
| 10 | Web admin riwayat lari | ![Web admin lari](docs/screenshots/10-web-admin-lari.png) | ✅ Berhasil, riwayat lari semua pengguna dan gambar rute tampil |

### Video Hasil Pengujian

Selain screenshot di atas, pengujian pelacak lari juga didokumentasikan
dalam dua video berikut:

| No | Video Pengujian | Keterangan |
| ---: | --- | --- |
| 1 | [Video hasil pengujian GPS 1](docs/videos/uji-coba-gps-1.mp4) | Sesi pelacak lari dengan GPS perangkat |
| 2 | [Video hasil pengujian GPS 2](docs/videos/uji-coba-gps-2.mp4) | Sesi pelacak lari dan penyimpanan hasil ke riwayat |

Berdasarkan hasil pengujian tersebut, fitur autentikasi, profil, push
notification, kotak masuk, dashboard, chat, dan pelacak lari berjalan
sempurna serta saling terhubung antara aplikasi Flutter, GPS perangkat,
Firebase, backend Flask, dan database MySQL.

## Catatan Teknis

- Titik GPS dengan akurasi di atas 25 meter dan kecepatan di atas 12 m/s
  diabaikan agar jarak tidak melompat.
- Jarak selama jeda tidak dihitung.
- Waktu disimpan dalam UTC dan ditampilkan dalam zona waktu perangkat.
- Penyimpanan hasil lari bersifat idempotent melalui `client_id`:
  pengiriman ulang akibat sinyal putus tidak membuat data ganda.
- Peta memakai OpenStreetMap melalui `flutter_map`, sehingga tidak
  membutuhkan API key peta.

## Catatan Keamanan

Jangan commit file berikut:

```text
notification_api/.env
notification_api/service-account.json
```

File-file tersebut sudah dimasukkan ke `.gitignore`. Kunci API Firebase pada
aplikasi klien tetap perlu dibatasi penggunaannya melalui Google Cloud
Console agar hanya dapat dipakai oleh aplikasi dan domain yang semestinya.

## Pembuat

**Muhammad Aditya Saputra**
NIM 1124160009
Mata Kuliah Aplikasi Mobile
