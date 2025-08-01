# Laravel PWA

Progressive Web App (PWA) untuk Laravel menggunakan package [ladumor/laravel-pwa](https://github.com/Ladumor/laravel-pwa). Package ini memungkinkan aplikasi Laravel Anda memiliki fitur PWA seperti offline access, shortcut di home screen, dan push notification (jika diimplementasikan lebih lanjut).

---

## 🔧 Instalasi

Jalankan perintah berikut untuk menambahkan package:

```bash
composer require --dev ladumor/laravel-pwa
```

---

## 📦 Konfigurasi

### 1. Tambahkan Service Provider

Untuk Laravel versi lama (di bawah Laravel 5.5), tambahkan provider secara manual di file `config/app.php` pada bagian `providers`:

```php
Ladumor\LaravelPwa\PWAServiceProvider::class,
```

### 2. Tambahkan Alias (Facade)

Tambahkan juga aliasnya di file `config/app.php` pada bagian `aliases`:

```php
'LaravelPwa' => \Ladumor\LaravelPwa\LaravelPwa::class,
```

### 3. Publikasi File Konfigurasi dan Aset

Untuk mem-publish file konfigurasi dan aset PWA ke dalam project Anda, jalankan perintah:

```bash
php artisan laravel-pwa:publish
```

---

## ⚙️ Tambahkan di Blade Template

### Header

Tambahkan kode berikut ke dalam file layout utama (misalnya `resources/views/layouts/app.blade.php`) tepat di dalam `<head>`:

```html
<!-- PWA -->
<meta name="theme-color" content="#6777ef"/>
<link rel="apple-touch-icon" href="{{ asset('logo.png') }}">
<link rel="manifest" href="{{ asset('/manifest.json') }}">
```

### Sebelum Penutup `</body>`

Tambahkan script berikut sebelum tag `</body>`:

```html
<script src="{{ asset('/sw.js') }}"></script>
<script>
   if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("/sw.js").then(
         (registration) => {
            console.log("Service worker registration succeeded:", registration);
         },
         (error) => {
            console.error(`Service worker registration failed: ${error}`);
         }
      );
   } else {
      console.error("Service workers are not supported.");
   }
</script>
```

---

## 📌 Catatan Tambahan

* Pastikan file `logo.png`, `manifest.json`, dan `sw.js` tersedia di root direktori `public/`.
* Gunakan HTTPS untuk mendukung fitur lengkap PWA seperti service worker dan cache.
* Shortcut Android akan muncul saat user memilih "Tambahkan ke layar utama" dari browser.

---

## 📚 Referensi

* [Laravel PWA by Ladumor - GitHub](https://github.com/Ladumor/laravel-pwa)
