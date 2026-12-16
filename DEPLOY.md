# Cara Deploy Notif Push Auralys (untuk pemula)

Project Firebase: `auralys-31778`

## 0. Yang dibutuhkan
- Komputer dengan **Node.js 20** (nodejs.org, pilih LTS).
- Akun Google pemilik project Firebase.
- Paket **Blaze** (bayar sesuai pemakaian). Cloud Functions wajib Blaze. Untuk skala kecil biasanya tetap gratis / sangat murah.

## 1. Aktifkan layanan di Firebase Console
1. Buka console.firebase.google.com, pilih project **auralys-31778**.
2. **Authentication > Sign-in method**: aktifkan **Anonymous** dan **Email/Password**.
3. **Authentication > Users > Add user**: buat akun Owner (email dan password bebas, minimal 6 karakter). Salin **User UID** akun itu.
4. **Project settings > Cloud Messaging > Web Push certificates > Generate key pair**. Salin key-nya (ini VAPID key).
5. **Upgrade** project ke paket Blaze (menu Usage and billing).

## 2. Isi data Owner di index.html
Di bagian atas blok V3 (cari `var CFG=`), isi:
```
ownerUid:'CbNadFQ5EIVviMem67QlVCTCj8l1' (sudah terisi), vapid:'VAPID_KEY_DARI_LANGKAH_1.4'
```
`database.rules.json` sudah memakai UID Owner yang sama.

## 3. Install Firebase CLI & login
```
npm install -g firebase-tools
firebase login
```

## 4. Siapkan folder proyek
Satu folder berisi:
```
firebase.json
database.rules.json
functions/index.js
functions/package.json
public/index.html
public/manifest.json
public/service-worker.js
public/firebase-messaging-sw.js
public/icon-192.png
public/icon-512.png
public/icon-maskable-512.png
```
(Semua file di `public/` harus berada di folder yang sama dengan `index.html`.)

Lalu di folder itu:
```
firebase use auralys-31778
cd functions && npm install && cd ..
```

## 5. Deploy
```
firebase deploy --only database,functions,hosting
```
Selesai deploy, app bisa dibuka di `https://auralys-31778.web.app`.

## 6. Tes
1. Buka `https://auralys-31778.web.app` di Chrome HP, isi nama, **izinkan notifikasi** saat diminta (muncul setelah ketukan pertama).
2. Cek Firebase Console > Realtime Database > `users/<nama>/fcmToken` sudah terisi.
3. Ketuk logo AURALYS 5x, login dengan Email + Password Owner, isi Judul + Isi, tekan **Kirim Notif**.
4. Tutup app total. Notif harus muncul di HP.
Kalau tidak muncul: `firebase functions:log` untuk melihat log Cloud Function.

## Catatan penting
- **Push hanya jalan di web/PWA (Chrome) lewat HTTPS.** Kalau APK-mu dibuat dari WebView biasa (WebIntoApp, dll.), service worker & web push **tidak jalan di dalam APK**. Pilihannya: (a) APK dibuat dengan Capacitor / Android native + plugin Push Notifications FCM, atau (b) user memasang lewat Chrome ("Tambahkan ke layar utama"). Function-nya sama untuk keduanya; yang beda hanya cara app mengambil token.
- Satu nama = satu perangkat. Kalau user uninstall dan pakai nama yang sama, akunnya dianggap orang lain. Hapus data `users/<nama>` dari console jika perlu.
- Token FCM tersimpan di `/users` yang bisa dibaca semua user login (sesuai struktur yang kamu minta). Token saja tidak cukup untuk mengirim notif tanpa kredensial server, jadi risikonya kecil.

## Update aturan database (analitik gabungan)
Setelah memperbarui `database.rules.json`, deploy ulang aturannya: `firebase deploy --only database`. Tanpa ini analitik user tidak akan terkirim ke Firebase.

## Jadi APK (PWA -> APK)
1. Deploy hosting (`firebase deploy --only hosting`) sampai `https://auralys-31778.web.app` bisa dibuka dan lolos HTTPS.
2. Buka **pwabuilder.com**, tempel URL di atas, tekan Start. Pastikan Manifest dan Service Worker bertanda centang.
3. Pilih **Package for stores > Android**, ikuti wizard, lalu unduh paket. Di dalamnya ada file `.apk` untuk dipasang langsung dan `.aab` untuk Play Store.
4. Simpan file **signing key** dari paket itu baik-baik. Tanpa itu kamu tidak bisa merilis update.
5. Agar bilah alamat Chrome hilang di dalam APK, ikuti petunjuk Digital Asset Links dari PWABuilder (file `assetlinks.json` di `public/.well-known/`).

Catatan: APK jenis ini (TWA) memakai Chrome, jadi notifikasi push web (FCM) bisa jalan di dalamnya, berbeda dengan WebView biasa.
