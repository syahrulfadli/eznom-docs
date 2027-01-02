# ONT (ACS)

Menu **ACS → ONT** di bawah **Remote Perangkat** menampilkan ONT langsung dari eznom: apakah ONT online, berapa RX
Power-nya, dan firmware apa yang dipakai. Untuk model yang didukung, Anda juga bisa merestart ONT, mengubah
WiFi-nya, dan memasang internet PPPoE tanpa datang ke lokasi.

ONT **tidak harus milik pelanggan PPPoE**. ONT di kantor atau untuk hotspot bisa dipantau dan diatur dengan
cara yang sama. Untuk memantau OLT, lihat [panduan OLT](/panduan/acs/olt).

ONT terhubung lewat **ACS**, server yang menerima laporan ONT dengan protokol **TR-069**. Anda cukup
mengisi alamat ACS di ONT satu kali. Setelah itu ONT melapor sendiri secara berkala.

::: info Berstatus Alpha
Fitur ini masih baru. Cara kerjanya bisa berubah, dan sesekali bisa tidak tersedia. Internet
pelanggan tidak terpengaruh.
:::

**Yang dibutuhkan:**

- Paket langganan yang memuat **Remote ONT (ACS)**. Cek di **Pengaturan → Langganan**.
- ONT yang mendukung TR-069. Lihat [Daftar Perangkat yang Didukung](/panduan/acs/perangkat-didukung).
- Supaya pelanggannya dikenali otomatis, ONT memakai mode **router** (PPPoE di ONT). ONT lain tampil sebagai
  [tanpa pelanggan](#ont-tanpa-pelanggan) dan bisa dihubungkan manual.

---

## Mengaktifkan ACS

Cukup sekali untuk seluruh akun, dan berlaku untuk semua router Anda. Hanya **pemilik akun** yang bisa
mengaktifkannya.

1. Buka router → **ACS → ONT**.
2. Klik **Aktifkan ACS**.
3. Tunggu sampai selesai. Halaman boleh ditutup; Anda menerima email begitu ACS siap.

| Tampilan | Arti |
|---|---|
| **ACS sedang disiapkan** | Server ACS akun Anda sedang dibuat, biasanya beberapa menit |
| **Server ACS sedang penuh** | Permintaan sudah tercatat dan dicoba lagi otomatis. Tidak perlu diulang |
| **ACS sedang diperiksa tim kami** | Penyiapan terhenti dan sedang kami tangani. Tidak perlu diulang |
| **ACS gagal disiapkan** | Klik **Coba lagi**. Kalau tetap gagal, klik **Hubungi kami** |

---

## Menyambungkan ONT

Setelah ACS aktif, klik **Sambungkan ONT** di halaman ONT. Dialognya menampilkan **ACS URL**,
**Username**, dan **Password**. Ketiganya sama untuk semua ONT di semua router Anda.

Password disembunyikan. Klik **Tampilkan**, lalu konfirmasi dengan password akun eznom atau akun Google
yang tertaut. Hanya pemilik akun yang bisa menampilkannya. Setiap kali password ditampilkan, kejadiannya
tercatat di [Log Audit](/panduan/pengaturan#log-audit) dan pemilik menerima email.

### ZTE F670L

1. Buka halaman ONT, lalu masuk ke **Network → Remote Management → ITMS**.
2. Isi **ACS URL**, **Username**, dan **Password** dari dialog.
3. Centang **Enable Periodic Inform**, lalu isi **Inform Period** sesuai angka di dialog.
4. Biarkan **Access Username** dan **Access Password** apa adanya, lalu tekan **Submit**.

### Merek lain

1. Buka halaman ONT, lalu cari menu **TR-069**, **CWMP**, atau **ACS**.
2. Isi alamat, username, dan password ACS dari dialog.
3. Nyalakan laporan berkala (**Periodic Inform**) dengan jarak sesuai angka di dialog.
4. Biarkan bagian **Connection Request** apa adanya, lalu simpan.

ONT muncul di halaman ONT dalam sekitar **20 menit**. Supaya ONT pelanggan langsung terhubung ke
datanya, username PPPoE di ONT harus sama dengan username di data pelanggan eznom.

::: tip Coba satu ONT dulu
Sambungkan satu ONT sampai muncul di daftar, baru lanjut ke ONT lain. Kalau ada isian yang keliru,
Anda hanya perlu memperbaikinya di satu tempat.
:::

::: warning Jaga password ACS
Jangan berikan password ini ke pelanggan. Ganti juga password admin bawaan ONT, supaya pelanggan tidak
bisa membuka halaman TR-069.
:::

---

## Jalur ACS Terpisah

Opsional. ONT yang internetnya lewat PPPoE sudah bisa melapor tanpa jalur ini, termasuk saat pelanggannya
diisolir. Pasang jalur terpisah bila ONT harus tetap terpantau saat **PPPoE belum dibuat atau mati**.

| | Internet pelanggan (PPPoE) | Jalur terpisah |
|---|---|---|
| Pengaturan MikroTik | Tidak ada | Dipasang eznom |
| Pengaturan OLT | Tidak ada | Teruskan satu VLAN sampai ke ONT |
| Pengaturan ONT | Isi data ACS | Tambah WAN TR069, lalu isi data ACS |
| PPPoE mati atau belum dibuat | ONT tidak melapor | ONT tetap melapor |

### Memasang di MikroTik

1. Di halaman ONT, pilih **Jalur terpisah**, atau klik **Jalur ACS** bila sudah ada ONT.
2. Pilih **Interface ke OLT**. Eznom mengisinya dari interface PPPoE server; ganti bila OLT ada di
   interface lain.
3. Isi **Nomor VLAN** yang belum dipakai, misalnya 200. Jangan pakai VLAN internet pelanggan.
4. Klik **Periksa router**. Eznom mengecek bentrok dan memilih alokasi IP yang masih kosong di router itu.
5. Tinjau yang akan ditambahkan, lalu klik **Pasang di router**.

Yang dipasang: VLAN, DHCP server, NAT, dan firewall. ONT di jalur ini hanya bisa mencapai server ACS, DNS,
dan jam (NTP), jadi tidak bisa dipakai untuk internetan gratis. Aturan yang sudah ada di MikroTik tidak
diubah.

### Melanjutkan di OLT dan ONT

1. Di **OLT**, teruskan VLAN yang sama dari port ke MikroTik sampai ke ONT. VLAN internet jangan diubah.
2. Di **ONT**, tambah WAN baru: layanan **TR069**, tipe **DHCP**, dengan VLAN itu. WAN internet jangan
   dihapus.
3. Isi data ACS seperti di [Menyambungkan ONT](#menyambungkan-ont).

Coba satu ONT dulu sampai muncul di daftar.

### Menghapus jalur

Klik **Jalur ACS → Hapus jalur**. Hanya yang dipasang eznom yang dihapus. ONT yang memakai jalur itu
berhenti melapor sampai diarahkan ke PPPoE; internet pelanggan tidak terpengaruh.

::: info Kalau router terputus di tengah pemasangan
Jalur yang belum selesai tidak berpengaruh ke jaringan. Sisanya dihapus otomatis begitu router tersambung
lagi, lalu Anda bisa mengulang dari awal.
:::

---

## ONT yang Didukung

Model dari **Huawei**, **ZTE**, **ZICG**, **ZTEG**, **CIOT**, **RTEG**, **HWTC**, dan **YEKF** sudah didukung.
Yang bisa diatur berbeda tiap model: ada yang lengkap sampai WiFi dan PPPoE, ada yang WiFi saja, dan ada yang baru
bisa dipantau dan direstart.
Tombol yang belum didukung tidak ditampilkan.

Model, firmware, dan kemampuannya ada di
[Daftar Perangkat yang Didukung](/panduan/acs/perangkat-didukung).

---

## Membaca Daftar ONT

Filter **Semua** berisi ONT pelanggan router ini dan ONT tanpa pelanggan. ONT milik pelanggan router lain tampil di
router-nya masing-masing. Untuk menyaringnya, pilih filter:

| Filter | Isinya |
|---|---|
| **Ada pelanggan** | ONT yang terhubung ke pelanggan PPPoE router ini |
| **Tanpa pelanggan** | ONT yang [tidak terhubung ke pelanggan](#ont-tanpa-pelanggan) |
| **RX Power lemah** | ONT dengan RX Power di bawah −25 dBm dalam 24 jam terakhir, diurutkan dari yang terlemah |

Tombol **Filter** menyaring lebih lanjut menurut **Status ACS** (Online atau Offline) dan **Merek ONT**, dan bisa
digabung dengan filter di atas. Untuk cara cepat, klik kotak **Online** atau **Offline** di atas daftar.

| Kolom | Keterangan |
|---|---|
| **Pelanggan** | Pelanggan PPPoE yang memakai ONT itu, atau **Tanpa pelanggan** |
| **Status ACS** | **Online** bila laporan terakhir ONT ke ACS dalam 15 menit. **Offline** bila lebih lama: ONT mati, internetnya putus, atau alamat ACS-nya berubah |
| **RX Power** | Daya optik yang diterima ONT (RX), dalam dBm. Makin negatif, makin lemah. Sering disebut redaman, padahal redaman adalah rugi daya di jalurnya |
| **IP PPPoE** dan **Firmware** | Sesuai laporan ONT |

Warna angka RX Power:

| Warna | Nilai |
|---|---|
| Biasa | −25 dBm atau lebih kuat |
| 🟡 Kuning | Di bawah −25 dBm |
| 🔴 Merah | Di bawah −27 dBm |

Data diperbarui sekitar setiap **15 menit**. Tidak semua ONT melaporkan RX Power; yang tidak melaporkan
tampil sebagai "—".

Jumlah ONT dengan RX Power lemah juga muncul di kartu **Perlu Tindakan** di dashboard router. Klik barisnya untuk
membuka daftarnya.

RX Power juga bisa dilihat di [Peta Pelanggan](/panduan/pppoe/peta#warna-marker) dan
[Peta Jaringan](/panduan/peta-jaringan#layer), untuk mencari area yang sinyalnya lemah.

### Arti label

| Label | Arti |
|---|---|
| **Read-only** | Datanya terbaca, tetapi WiFi dan PPPoE-nya belum bisa diatur dari eznom. Sebagian model masih bisa direstart; arahkan ke ikon **i** di sebelah label untuk melihatnya |
| **Unsupported** | Model atau firmware-nya belum didukung. Status online tetap terpantau, tetapi RX Power tidak terbaca dan ONT belum bisa diatur |

Labelnya hilang sendiri setelah modelnya didukung.

### Pencocokan dengan pelanggan

ONT dihubungkan ke pelanggan secara otomatis lewat **username PPPoE** di ONT. Sebagian ONT, terutama Huawei, tidak
melaporkan username-nya. Untuk ONT seperti itu eznom memakai **IP PPPoE**: bila IP-nya pasti milik satu
pelanggan yang sedang online, ONT langsung terhubung dan diberi keterangan **Dicocokkan lewat IP**.

Kalau pelanggannya keliru, buka menu **⋯** di baris ONT → **Ganti pelanggan**.

---

## ONT Tanpa Pelanggan

ONT yang tidak terhubung ke pelanggan PPPoE tetap dipantau dan bisa diatur seperti ONT lain. Karena
router-nya tidak diketahui, ONT ini tampil di **semua router** Anda.

### Memberi nama

Supaya mudah dikenali, beri ONT itu nama sendiri, misalnya "Kantor" atau "Masjid RT 02": menu **⋯** di baris
ONT → **Beri nama**. Nama ini hanya tampil di eznom dan bisa dicari di daftar ONT. Kalau ONT dihubungkan ke
pelanggan, yang tampil nama pelanggannya.

### Menghubungkan ke pelanggan

Kalau ONT itu sebenarnya milik pelanggan, biasanya ONT-nya mode bridge atau username PPPoE-nya berbeda dari
data pelanggan. Alasannya tertulis di ikon **ⓘ** di sebelah **Tanpa pelanggan**. Untuk menghubungkannya:

1. Buka menu **⋯** di baris ONT → **Hubungkan ke pelanggan**.
2. Cocokkan nomor seri di dialog dengan **stiker di ONT** pelanggan.
3. Pilih pelanggannya, lalu klik **Hubungkan**.

::: warning Pastikan nomor serinya benar
Restart dan perubahan WiFi dari detail pelanggan dikirim ke ONT yang dihubungkan. Salah memilih berarti mengubah ONT milik
pelanggan lain. Untuk membatalkannya, buka menu **⋯** di baris ONT → **Lepas dari pelanggan**.
:::

---

## Mengatur ONT

Klik nama ONT di daftar. Untuk ONT pelanggan, isi yang sama ada di detail pelanggan → tab **ONT**.

### Kesehatan ONT

Baris angka di bagian atas menampilkan keadaan ONT saat terakhir dibaca:

| Angka | Keterangan |
|---|---|
| **RX Power** | Daya optik yang diterima ONT, beserta TX Power-nya |
| **Status PON** | Sambungan ONT ke OLT: **Terhubung** atau **Terputus** |
| **Menyala** | Sudah berapa lama ONT menyala sejak restart terakhir |
| **Suhu** | Suhu modul optik. Kuning di atas 65 °C, merah di atas 80 °C |
| **CPU** dan **RAM** | Hanya ada di ONT Huawei |

Angka yang tidak dilaporkan ONT tidak ditampilkan. Kalau ONT sedang offline, angkanya dipudarkan karena berasal
dari pembacaan terakhir.

### Restart dan WiFi

| Perintah | Dampak |
|---|---|
| **Restart ONT** | Internet dan WiFi putus sekitar 1–2 menit |
| **Ganti nama** WiFi | Perangkat terputus dan harus menyambung ke nama baru |
| **Ganti password** WiFi | Semua perangkat harus menyambung ulang dengan password baru |
| **Matikan** / **Nyalakan** WiFi | WiFi mati sampai dinyalakan lagi. Internet lewat kabel LAN tetap jalan |

Ubah WiFi hanya atas permintaan pelanggan atau pemakainya.

::: info Password WiFi tidak disimpan
eznom tidak menyimpan dan tidak bisa menampilkan password WiFi pelanggan, baik yang lama maupun yang baru.
Catat atau sampaikan password baru sebelum menutup dialog.
:::

### Koneksi WAN

Kartu **Koneksi WAN** menampilkan koneksi yang terpasang di ONT: status, VLAN, IP, serta port LAN dan WiFi yang
memakainya. Sebagian ONT ZTE tidak melaporkan VLAN dan port.

**Pasang internet** membuat koneksi PPPoE di ONT yang belum punya internet:

1. Klik **Pasang internet**.
2. Kalau ONT belum terhubung ke pelanggan, pilih pelanggannya. Cocokkan nomor seri di dialog dengan stiker di
   ONT.
3. Isi **VLAN internet**, yaitu VLAN layanan PPPoE di OLT dan MikroTik, bukan VLAN jalur ACS.
4. Biarkan port LAN dan WiFi **Tidak diikat**, kecuali internet hanya untuk port atau WiFi tertentu.
5. Klik **Pasang**. Koneksi lain di ONT tidak diubah. Kalau internet gagal tersambung, koneksi baru itu dihapus
   lagi otomatis.

**Ganti login** mengganti username dan password PPPoE di ONT, misalnya saat ONT pindah ke pelanggan lain. Login
baru dipakai saat ONT menyambung ulang, jadi **restart ONT** sesudahnya untuk memastikan MikroTik menerimanya.

Keduanya memakai username dan password pelanggan yang tersimpan di eznom, jadi tidak perlu diketik ulang.

::: warning Pastikan data pelanggannya benar
Kalau MikroTik menolak login baru, internet pelanggan putus, dan password lama tidak bisa dikembalikan dari
eznom. Periksa username dan password di data pelanggan sebelum mengklik **Ganti login**.
:::

Tombolnya hanya tampil bila modelnya mendukung dan koneksi ACS di ONT terpisah dari internet. Lihat
[Jalur ACS Terpisah](#jalur-acs-terpisah).

### Halaman web ONT

Saat pelanggan online, klik **Remote Modem** untuk membuka halaman web ONT dari jarak jauh. Cara pakainya ada di
[Remote Perangkat](/panduan/remote-perangkat#remote-modem-pelanggan-pppoe).

Sebagian ONT Huawei menutup halaman web-nya dari sisi WAN. Aksesnya dibuka otomatis setelah ONT tersambung ke
ACS, dan statusnya tampil di baris **Akses web dari WAN**: **Terbuka** atau **Tertutup**. Kalau browser
menampilkan `ERR_CONNECTION_REFUSED`, buka Remote Modem dengan `https`.

### Hasil perintah

**Berapa lama sampai berhasil?** Biasanya beberapa menit. Kalau ONT tidak bisa dihubungi langsung,
perintah menunggu laporan ONT berikutnya, sekitar 10–15 menit. ONT ZTE lebih lambat. Tombol perintah
dikunci sampai perintah sebelumnya selesai.

| Hasil | Arti |
|---|---|
| **Berhasil** | Perubahan sudah dipastikan di ONT |
| **Terkirim** | Password sudah dikirim, tetapi tidak bisa dibaca kembali dari ONT. Untuk WiFi, minta pelanggan mencoba menyambung. Untuk login PPPoE, restart ONT lalu cek pelanggannya online lagi |
| **Perlu dicek** | Perintah mungkin sudah sampai, tetapi hasilnya belum terbaca. Cek ke pelanggan sebelum mengulang |
| **Ditolak** | Tidak ada yang berubah di ONT. Alasannya tertulis di layar |
| **Gagal** | ONT tidak menerima perubahan. Cek keadaan ONT sebelum mengulang |

Perintah 30 hari terakhir beserta pengirimnya ada di **Riwayat perintah ONT**.

### Riwayat RX Power

Kartu **Riwayat RX Power** menampilkan nilai terburuk tiap hari selama 30 hari terakhir. Label
**Memburuk** muncul bila RX Power melemah **3 dB atau lebih**, artinya daya yang diterima ONT tinggal
setengah atau kurang. Periksa konektor, tekukan kabel, dan sambungan ke pelanggan itu.

---

## Batas ONT per Paket

Jumlah ONT yang bisa diatur mengikuti paket dan dihitung dari semua router Anda. Pemakaiannya tampil di
kotak **Batas ONT paket**, dan batas tiap paket tertulis di **Pengaturan → Langganan**.

- ONT di atas batas **tetap terpantau**, tetapi tidak bisa diatur dari eznom. Yang terkunci
  adalah ONT terbaru.
- ONT yang offline lebih dari **30 hari** tidak dihitung, jadi ONT yang sudah diganti membebaskan
  jatahnya sendiri.
- Naik paket langsung membuka kuncinya.

---

## Izin Sub-Pengguna

Diatur lewat modul **ACS — ONT & OLT** di [Sub-Pengguna](/panduan/pengaturan#sub-pengguna):

| Izin | Yang bisa dilakukan |
|---|---|
| **Lihat** | Melihat daftar ONT, RX Power, dan riwayat perintah |
| **Edit** | Restart ONT, mengubah WiFi, memasang internet, mengganti login PPPoE, menghubungkan ONT ke pelanggan, dan memasang atau menghapus Jalur ACS |

Role **Teknisi** mendapat keduanya. Mengaktifkan ACS dan menampilkan password ACS tetap khusus pemilik
akun.

---

## Pertanyaan Umum

**ONT sudah diisi alamat ACS, tapi tidak muncul.**
Tunggu 20 menit, lalu periksa: ONT sudah tersambung internet, ACS URL disalin utuh termasuk `https://`,
username dan password tepat, dan Periodic Inform menyala. Cek juga filter **Tanpa pelanggan**, karena ONT bisa
saja sudah melapor tetapi belum dikenali pelanggannya.

**Apakah internet pelanggan terganggu saat ONT disambungkan?**
Tidak. Mengisi alamat ACS tidak mengubah PPPoE maupun WiFi. Kalau server ACS sedang tidak tersedia,
internet pelanggan tetap jalan.

**Apakah ONT pelanggan yang diisolir masih terpantau?**
Ya. ONT tetap bisa melapor ke ACS selama diisolir, sedangkan internet pelanggan tetap tertutup seperti
biasa.

**Jalur ACS ditolak karena VLAN filtering.**
Bridge yang memakai VLAN filtering belum bisa dipasangi otomatis, karena VLAN-nya harus didaftarkan di
tabel VLAN bridge. Hubungi kami lewat Bantuan, atau pakai jalur PPPoE.

**ONT pelanggan diganti. Apa yang harus dilakukan?**
Isi alamat ACS yang sama di ONT baru dan pakai username PPPoE pelanggan itu. Kalau ONT lama dulu
dihubungkan manual, hubungkan ONT baru dari filter **Tanpa pelanggan**. Riwayat RX Power mulai dari awal karena
mengikuti ONT, bukan pelanggan.

**Tombol Restart, Pasang internet, atau Ganti login tidak ada.**
Cek kemampuan modelnya di [Daftar Perangkat yang Didukung](/panduan/acs/perangkat-didukung). Kalau modelnya
mendukung, periksa apakah ONT di atas [batas paket](#batas-ont-per-paket) dan apakah Anda punya izin **Edit**.
**Pasang internet** tidak tampil bila ONT sudah punya koneksi internet, dan **Ganti login** tidak tampil bila
internet dan ACS memakai koneksi yang sama.

**Tombol ganti password WiFi tidak ada.**
Model ONT atau mode keamanan WiFi itu belum didukung. Gunakan
[Remote Modem](/panduan/remote-perangkat#remote-modem-pelanggan-pppoe) untuk mengubahnya langsung di
halaman ONT.
