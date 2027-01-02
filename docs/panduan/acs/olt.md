# OLT

Menu **ACS → OLT** menampilkan isi OLT Anda langsung dari eznom: ONT di tiap port PON, mana yang offline dan
sebabnya, serta RX Power yang lemah. Anda tidak perlu membuka halaman web OLT satu per satu.

Eznom **hanya membaca** data OLT. Pengaturan di OLT tidak diubah, dan internet pelanggan tidak terpengaruh.

::: info Berstatus Alpha
Fitur ini masih baru. Cara kerjanya bisa berubah, dan sesekali bisa tidak tersedia. Internet
pelanggan tidak terpengaruh.
:::

**Yang dibutuhkan:**

- Paket langganan yang memuat **Remote ONT (ACS)**. Cek di **Pengaturan → Langganan**.
- ACS yang sudah aktif. Lihat [Mengaktifkan ACS](/panduan/pppoe/ont#mengaktifkan-acs).
- Router tempat OLT tersambung memakai **VPN eznom** dan sedang terhubung. Router yang didaftarkan lewat IP
  publik atau VPN lain belum bisa dipakai.
- OLT yang IP-nya bisa dibuka dari router itu, dan jenisnya ada di
  [daftar OLT yang didukung](/panduan/acs/perangkat-didukung#olt).

---

## Menambah OLT

1. Buka router tempat OLT tersambung → **ACS → OLT**.
2. Klik **Tambah OLT**, lalu pilih **Jenis OLT**.
3. Isi **Nama OLT** dan **Alamat IP OLT**, yaitu IP lokal OLT, misalnya 192.168.1.100.
4. Isi login yang diminta. Isiannya mengikuti jenis OLT:

   | Jenis OLT | Yang diisi |
   |---|---|
   | HSAirpo HS-EPT1004 | Username dan password web. Telnet di OLT harus aktif |
   | Tenda TES7002 | Username dan password web |
   | HSGQ dan V-SOL / Jo-Link | SNMP community |

5. Klik **Tes Koneksi**. Eznom menyiapkan jalur ke OLT lewat VPN router, lalu mencoba login.
6. Setelah muncul **OLT terhubung**, klik **Simpan**.

Data pertama muncul beberapa menit setelah disimpan. Setelah itu OLT dibaca setiap 5 menit. Jedanya bisa
diganti di **Pengaturan lanjutan**, bersama port web, port Telnet, dan jumlah port PON.

::: tip OLT yang memakai SNMP
Aktifkan **SNMP v2c** di OLT, lalu pakai community yang hanya bisa membaca (**read-only**). Jangan memakai
community bawaan seperti `public`.
:::

Satu akun bisa menambahkan sampai **16 OLT**. Password OLT disimpan terenkripsi dan tidak ditampilkan lagi.

### Yang dipasang di MikroTik

Eznom menambahkan beberapa aturan firewall dan NAT di router, khusus untuk IP OLT itu. Komentarnya memuat
**jalur OLT by eznom**. Jangan dihapus atau diubah, karena OLT tidak bisa dibaca tanpa aturan itu. Aturannya
ikut terhapus saat OLT dihapus dari eznom.

---

## Membaca Halaman OLT

Baris angka di atas merangkum **ONT online**, **Offline**, **RX Power lemah** (di bawah -25 dBm), **Trafik
uplink**, dan lama **OLT menyala**.

Kartu **Port PON** menampilkan satu kotak untuk setiap ONT. Klik salah satu port untuk menyaring tabel di
bawahnya.

| Status | Arti |
|---|---|
| **Online** | ONT tersambung ke OLT |
| **LOS** | ONT kehilangan cahaya, biasanya kabel putus atau konektor lepas |
| **Dying gasp** | ONT kehilangan listrik, biasanya dimatikan atau listrik padam |
| **Offline** | ONT terputus, tetapi OLT tidak melaporkan sebabnya |

Bila tiga ONT atau lebih di satu port putus hampir bersamaan, peringatan muncul di atas halaman. Biasanya itu
tanda kabel utama atau ODP-nya yang bermasalah, bukan ONT satu per satu.

Tidak semua OLT melaporkan hal yang sama. Jarak, trafik uplink, atau sebab putus tidak tampil bila OLT-nya
tidak melaporkan.

### Nama pelanggan di tabel

Nama pelanggan muncul untuk ONT yang juga sudah melapor ke ACS. Yang lain tertulis **Belum dikenali**, tetapi
status dan RX Power-nya tetap tampil. Cara menyambungkan ONT ada di
[panduan ONT](/panduan/pppoe/ont#menyambungkan-ont).

---

## Mengubah dan Menghapus OLT

Klik **Atur**, lalu pilih **Edit OLT** atau **Hapus OLT**. Keduanya hanya bisa dilakukan dari router tempat OLT
itu ditambahkan.

- Kosongkan password bila tidak diubah.
- Untuk berhenti sementara, matikan **Baca OLT ini berkala** di **Edit OLT**.
- OLT yang diganti merek lain harus ditambahkan sebagai OLT baru.

---

## Izin Sub-Pengguna

Diatur lewat modul **ACS — ONT & OLT** di [Sub-Pengguna](/panduan/pengaturan#sub-pengguna). Izin **Lihat** untuk
membuka halaman OLT, izin **Edit** untuk menambah, mengubah, dan menghapus OLT.

---

## Bila Tes Koneksi Gagal

| Pesan | Yang perlu diperiksa |
|---|---|
| **VPN router ini sedang terputus** | Sambungkan lagi VPN router, lalu ulangi |
| **Router ini tidak tersambung lewat VPN eznom** | Pindahkan router ke VPN eznom di halaman **Info VPN** |
| **VPN router ini tidak terenkripsi** | Aktifkan IPsec (L2TP) atau cipher (OpenVPN) di router |
| **OLT juga tidak menjawab ping dari router** | IP OLT keliru, kabel lepas, atau OLT mati |
| **Web: Timeout** | Port web OLT berbeda. Periksa di **Pengaturan lanjutan** |
| **SNMP: Timeout** | SNMP belum aktif di OLT, atau community keliru |

Kalau tetap gagal, hubungi kami lewat **Bantuan**. Sebutkan merek, model, dan firmware OLT beserta pesan yang
muncul. Jangan kirim password OLT.
