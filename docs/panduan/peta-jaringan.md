# Peta Jaringan

Peta Jaringan menggambarkan **topologi fisik** router: tiang, perangkat, dan tarikan kabel sampai ke rumah pelanggan.

Berbeda dari [Peta Pelanggan](/panduan/pppoe/peta) yang hanya menunjukkan sebaran titik pelanggan, peta ini menyimpan hubungan antar objek — kabel mana menyambung ke tiang mana — sehingga bisa dipakai menelusuri jalur saat terjadi gangguan.

---

## Membuka Peta

Buka router → **Manajemen → Peta Jaringan** di sidebar.

---

## Jenis Objek

| Objek | Keterangan |
|---|---|
| **Tiang** | Tiang tempat kabel disangga. Bisa menampung objek lain di dalamnya |
| **OLT** | Perangkat OLT |
| **ODC** | Optical Distribution Cabinet |
| **ODP** | Optical Distribution Point |
| **Router Mikrotik** | Bisa ditautkan ke router yang sudah terdaftar di eznom |
| **Modem / ONT** | Perangkat di sisi pelanggan |
| **Titik Pelanggan** | Dibuat otomatis saat kabel drop ditarik ke seorang pelanggan |

### Objek di dalam objek

OLT, ODC, dan Router Mikrotik bisa dipasang **di dalam** tiang. ODP bisa di dalam tiang atau ODC, dan modem bisa di dalam tiang, ODP, atau di titik pelanggan — persis seperti di lapangan.

Objek yang menempel tidak digambar sebagai pin tersendiri karena posisinya menumpang induknya; keberadaannya ditandai **angka kecil di pojok pin induk**, dan daftarnya muncul di panel detail saat pin itu diklik.

---

## Tiga Mode

Tombol mode ada di kiri atas peta.

### Lihat

Mode baca. Klik objek untuk melihat detail, klik kabel untuk melihat panjang dan jenisnya. Objek **tidak bisa digeser** di mode ini, supaya tarikan tangan saat menggulir peta tidak diam-diam memindahkan tiang.

### Tambah Objek

1. Pilih jenis objek di panel yang muncul.
2. **Klik di peta** untuk menaruh objek baru.
3. **Geser pin** yang sudah ada untuk memindahkannya — posisi tersimpan otomatis.

Form **Tambah Objek** berisi:

| Field | Keterangan |
|---|---|
| **Nama** | Misal `Tiang depan Masjid`, `ODP Blok C` |
| **Kode** | Opsional, misal `T-012` |
| **Status** | Aktif, Rencana, atau Rusak |
| **Menempel pada** | Opsional — objek induk, misal ODP yang dipasang di tiang |
| **Pelanggan PPPoE** | Opsional — untuk modem/ONT di rumah pelanggan |
| **Router terkait** | Untuk objek Router Mikrotik |
| **Kapasitas port** / **Tinggi (m)** / **Pemilik** | Opsional, sesuai jenis objek |
| **Ambil dari stok** | Opsional — barang [Inventaris](/panduan/inventaris) yang dipakai objek ini |
| **Unit yang dipasang** | Nomor seri perangkat yang terpasang, untuk barang ber-nomor seri |
| **Latitude** / **Longitude** | Terisi dari titik yang diklik |
| **Catatan** | Opsional |

Mode ini bertahan setelah satu objek dibuat, jadi memetakan belasan tiang berturut-turut tidak perlu menekan tombol mode berulang kali. Menggulir peta tetap seperti biasa: geser dengan tombol kiri. Leaflet membedakan klik dari geseran, jadi menggulir tidak akan menaruh objek.

::: tip Menaruh objek tanpa berpindah mode
**Klik kanan di peta** langsung menawarkan daftar jenis objek untuk ditaruh di titik itu — tanpa perlu masuk mode Tambah Objek lebih dulu.
:::

### Tarik Kabel

1. Klik objek **awal**.
2. Klik di peta untuk menambah **titik belok** mengikuti jalur kabel sebenarnya.
3. Klik objek **tujuan** untuk mengakhiri.

Setelah objek tujuan diklik, isi form **Tambah Kabel**:

| Field | Keterangan |
|---|---|
| **Jenis kabel** | Fiber Optik atau UTP |
| **Peran kabel** | Opsional, khusus fiber — Feeder atau Dropcore |
| **Jumlah core** | Opsional, misal 12 |
| **Cara pemasangan** | Udara (tiang), Tanam, atau Menempel dinding |
| **Status** | Aktif, Rencana, atau Rusak |
| **Label** | Opsional, misal `Feeder utara` |
| **Ambil dari stok** | Opsional — roll kabel di Inventaris yang dipotong sesuai panjangnya |
| **Catatan** | Opsional |

Salah klik saat menggambar? Klik **Batalkan titik terakhir**.

Panjang kabel dihitung otomatis dari jalur yang digambar dan ditampilkan sambil menggambar. Tekan **Esc** untuk membatalkan.

Ujung kabel boleh berupa titik pelanggan langsung dari layer pelanggan — objek titiknya dibuat otomatis.

---

## Cara Membaca Garis Kabel

Satu garis kabel membawa tiga keterangan sekaligus, tanpa perlu diklik lebih dulu.

| Yang dilihat | Artinya |
|---|---|
| **Warna garis** | Jenis kabel — oranye untuk fiber optik, biru untuk UTP |
| **Pola garis** | Cara pemasangan — utuh berarti **udara**, putus-putus berarti **tanam**, titik-titik rapat berarti **menempel dinding** |
| **Warna outline** | Peran kabel fiber — ungu untuk **feeder**, merah muda untuk **dropcore** |

Outline sengaja dipakai untuk peran kabel supaya warna kabelnya sendiri tidak berubah: fiber tetap oranye entah ia feeder atau dropcore, jadi jenis dan perannya terbaca bersamaan.

Keterangannya juga tersedia di panel **Layer**, di bagian **Cara baca garis**.

::: tip Kabel berstatus Rencana
Kabel yang belum terpasang digambar lebih tipis dan pudar, bukan putus-putus — pola putus-putus sudah menjadi milik kabel tanam. Kalau ingin melihat rencana saja, matikan status **Aktif** di panel Layer.
:::

### Feeder dan dropcore

Isi **Peran kabel** di form kabel — pilihannya muncul hanya untuk fiber, karena UTP tidak mengenal pembagian ini. Boleh dibiarkan **Tidak dirinci**; kabel yang sudah tergambar sebelum ada pilihan ini tetap tampil seperti biasa, tanpa outline.

Peran kabel **tidak berpengaruh ke inventaris**. Yang memotong stok tetap barang yang Anda pilih di **Ambil dari stok** — kalau harga feeder dan dropcore berbeda, catat keduanya sebagai barang terpisah di Inventaris, lalu pilih yang sesuai saat menarik kabelnya.

---

## Menu Klik Kanan

Klik kanan di peta memunculkan menu sendiri, bukan menu bawaan browser. Isinya menyesuaikan apa yang diklik:

| Yang diklik | Isi menu |
|---|---|
| **Objek** | Edit objek, tambah objek di dalamnya, hapus objek |
| **Titik pelanggan** | Lihat detail pelanggan, tambah modem/ONT di titik itu |
| **Peta kosong** | Daftar jenis objek untuk ditaruh tepat di titik itu |

Tiga perintah terakhir selalu ada di bagian bawah, apa pun yang diklik: **tukar peta/satelit**, **muat semua objek**, dan **layar penuh**. Posisinya sengaja tetap supaya bisa dihafal.

Menu tertutup sendiri saat peta digeser, saat Anda klik di tempat lain, atau dengan menekan **Esc**.

---

## Layer

Panel **Layer** di kanan atas menyalakan dan mematikan tampilan per jenis objek, per jenis kabel, dan per status. Angka di sebelah kanan tiap baris menunjukkan jumlah objek atau total panjang kabel.

Pilihan layer tersimpan di browser Anda per router, jadi tidak perlu diatur ulang tiap membuka halaman.

### Peta Dasar: Peta atau Satelit

Bagian **Peta dasar** menukar latar antara peta jalan dan **citra satelit**. Citra sangat membantu
saat menaruh tiang atau menarik kabel: atap rumah, gang, dan barisan pohon terlihat langsung,
sesuatu yang tidak tergambar di peta jalan.

Karena citra satelit tidak memuat nama jalan, ada sakelar **Nama jalan** yang menumpangkan nama
jalan dan tempat di atasnya. Matikan kalau labelnya menutupi objek yang sedang Anda kerjakan.

::: tip Citra terlihat kabur saat zoom paling dalam
Itu memang disengaja. Citra satelit beresolusi asli tersedia sampai tingkat tertentu saja — di
pedesaan lebih dangkal daripada di kota. Dua tingkat zoom terakhir dihasilkan dengan memperbesar
citra yang ada, supaya posisinya tetap presisi. Alternatifnya adalah tile kosong bertuliskan
"Map data not yet available", yang jauh lebih tidak berguna.
:::

### Menu Klik Kanan

Klik kanan di peta memunculkan menu sendiri, bukan menu bawaan browser. Isinya menyesuaikan apa yang diklik:

| Yang diklik | Isi menu |
|---|---|
| **Objek** | Edit objek, tambah objek di dalamnya, hapus objek |
| **Titik pelanggan** | Lihat detail pelanggan, tambah modem/ONT di titik itu |
| **Peta kosong** | Daftar jenis objek untuk ditaruh tepat di titik itu |

Tiga perintah terakhir selalu ada di bagian bawah, apa pun yang diklik: **tukar peta/satelit**, **muat semua objek**, dan **layar penuh**. Posisinya sengaja tetap supaya bisa dihafal.

Menu tertutup sendiri saat peta digeser, saat Anda klik di tempat lain, atau dengan menekan **Esc**.

---

## Layer Pelanggan PPPoE

Titik pelanggan dibaca **langsung dari data PPPoE**, bukan disalin. Artinya:

- Warna titiknya mengikuti status pelanggan saat itu (online, offline, isolir)
- Memperbaiki koordinat pelanggan di halaman Pelanggan otomatis memindahkan titiknya di peta ini
- Bila ONT pelanggan sudah [tersambung ke ACS](/panduan/pppoe/ont), titiknya bisa diwarnai menurut
  **Daya terima** dari panel **Layer**. Klik ODP untuk melihat berapa pelanggannya yang daya terimanya lemah

---

## Status Objek

| Status | Arti |
|---|---|
| **Aktif** | Sudah terpasang dan berfungsi |
| **Rencana** | Belum dipasang — digambar lebih dulu untuk perencanaan |
| **Rusak** | Terpasang tetapi tidak berfungsi |

Status bukan sekadar label: kalau objeknya ditautkan ke barang inventaris, status inilah yang menentukan kapan stok terpotong. Lihat [Inventaris Barang](/panduan/inventaris#potong-stok-otomatis-dari-peta).

---

## Posisi yang Mengikuti Objek Lain

Objek yang ditautkan ke pelanggan PPPoE, atau yang dipasang di dalam objek lain, **tidak menyimpan koordinat sendiri** — posisinya menumpang.

Akibatnya, memperbaiki titik pelanggan di halaman Pelanggan ikut memindahkan modemnya di peta ini. Kalau titik modem memang berbeda dari titik rumah, geser saja pinnya; setelah itu ia punya koordinat sendiri. Tombol **Ikutkan posisi induk** di panel detail mengembalikannya jadi menumpang lagi.

---

## Menghapus Objek

Objek yang **masih tersambung kabel tidak bisa dihapus** — hapus kabelnya lebih dulu. Aturan ini juga berlaku kalau yang tersambung adalah objek di dalamnya, supaya menghapus satu tiang tidak diam-diam menghapus tarikan yang menempel di ODP-nya.

Kalau objeknya memakai barang dari inventaris, saat menghapus akan muncul pilihan **kembali ke gudang** atau **terbuang / rusak**.

---

## Hak Akses

Modul ini memakai izin **Peta Jaringan** pada pengaturan sub-pengguna:

| Izin | Yang bisa dilakukan |
|---|---|
| Baca | Melihat peta dan detail objek |
| Tambah | Menaruh objek baru dan menarik kabel |
| Ubah | Menggeser dan menyunting objek |
| Hapus | Menghapus objek dan kabel |

Preset role **Teknisi** sudah mendapat baca, tambah, dan ubah.
