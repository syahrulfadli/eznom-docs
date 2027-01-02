# Daftar Perangkat yang Didukung

Daftar ONT yang bisa dipantau dan diatur dari menu **ACS → ONT**, serta [OLT](#olt) yang bisa dipantau dari menu
**ACS → OLT**. Cara menyambungkannya ada di [panduan ONT (ACS)](/panduan/pppoe/ont) dan
[panduan OLT](/panduan/acs/olt).

Diperiksa terakhir: **2 Januari 2027**.

---

## ONT

| Merek | Model | Pantau | Restart | WiFi | PPPoE |
|---|---|:---:|:---:|:---:|:---:|
| **Huawei** | EG8145V5 | ✅ | ✅ | ✅ | ✅ |
| **Huawei** | HG8245 | ✅ | ✅ | ✅ | ✅ |
| **Huawei** | HG8245H | ✅ | ✅ | ✅ | ✅ |
| **Huawei** | HG8245H5 | ✅ | ✅ | ✅ | ✅ |
| **Huawei** | HG8346R | ✅ | ✅ | ✅ | ✅ |
| **ZTE** | F452 | ✅ | ✅ | ✅ | ✅ |
| **ZTE** | F460 (V6.0) | ✅ | ✅ | ✅ | ✅ |
| **ZTE** | F460 (V9.0) | ✅ | ✅ | — | — |
| **ZTE** | F477 | ✅ | ✅ | — | — |
| **ZTE** | F477V2 EPON | ✅ | ✅ | — | — |
| **ZTE** | F663NV3a | ✅ | ✅ | — | — |
| **ZICG** | F670L XPON | ✅ | ✅ | ✅ | ✅ |
| **ZICG** | SIGMA ZX-F609V9 | ✅ | ✅ | ✅ | ✅ |
| **ZICG** | ZX-F663NV3a XPON | ✅ | ✅ | ✅ | ✅ |
| **ZICG** | SIGMA ZX-F663NV9 | ✅ | ✅ | ✅ | ✅ |
| **ZICG** | SIGMA ZX-F663NV3a | ✅ | ✅ | ✅ | — |
| **ZICG** | GM220-S | ✅ | ✅ | ✅ | — |
| **ZICG** | F650 | ✅ | ✅ | — | — |
| **ZICG** | F663NV3A | ✅ | ✅ | — | — |
| **ZICG** | SIGMA GM220-S XPON | ✅ | ✅ | — | — |
| **ZICG** | SIGMA Z99LX XPON | ✅ | ✅ | — | — |
| **ZTEG** | F670L | ✅ | ✅ | ✅ | ✅ |
| **ZTEG** | F663NV3a | ✅ | ✅ | — | — |
| **ZTEG** | CL601 | ✅ | ✅ | — | — |
| **CIOT** | GM220-S | ✅ | ✅ | ✅ | — |
| **RTEG** | NN-F663NV3a | ✅ | ✅ | ✅ | — |
| **HWTC** | AZV-63V6 | ✅ | ✅ | ✅ | — |
| **YEKF** | F677 | ✅ | ✅ | — | — |

| Kolom | Artinya |
|---|---|
| **Pantau** | Status online, RX Power, dan keadaan ONT terbaca di eznom |
| **Restart** | ONT bisa direstart dari eznom |
| **WiFi** | Ganti nama dan password WiFi, serta menyalakan atau mematikan WiFi |
| **PPPoE** | [Pasang internet dan ganti login PPPoE](/panduan/pppoe/ont#koneksi-wan) di ONT |

Model yang hanya bisa dipantau dan direstart diberi label **Read-only** di halaman **ACS → ONT**.

Tanda ✅ berarti modelnya mendukung. Sebagian tombol punya syarat tambahan, misalnya mode keamanan WiFi atau
susunan WAN di ONT, jadi bisa saja tidak tampil di ONT tertentu.

::: tip Merek ZICG dan ZTEG
Merek di daftar ini mengikuti nama yang dilaporkan ONT, dan bisa berbeda dari logo di casing-nya. Sebagian ONT
ZTE melapor sebagai **ZICG** atau **ZTEG**. Nama yang dipakai eznom tampil di kolom **ONT** pada halaman
**ACS → ONT**.
:::

::: info Berstatus Alpha
Fitur ACS masih baru, dan belum semua perintah dicoba di setiap model. Coba dulu di satu ONT yang mudah
didatangi sebelum memakainya ke banyak pelanggan.
:::

---

## Versi dan Firmware

Model yang sama bisa punya versi perangkat dan firmware berbeda. Ini versi yang sudah dikenali:

| Merek | Model | Versi perangkat | Firmware |
|---|---|---|---|
| **Huawei** | EG8145V5 | 26AD.A | V5R020C10S195, V5R022C10S218 |
| **Huawei** | HG8245 | 130A4522, 130C4500 | V1R003C01S108, V1R006C00S220 |
| **Huawei** | HG8245H | 494.B, 494.E, BE9.A | V3R016C00S035, V3R016C10S138, V3R016C10S150, V3R017C10S105 |
| **Huawei** | HG8245H5 | 150D.B | V5R019C00S105 |
| **Huawei** | HG8346R | 333.E | V3R016C10S130 |
| **ZTE** | F452 | V1.0 | V1.0.0P2T9 |
| **ZTE** | F460 | V6.0 | V6.0.3P1T1 |
| **ZTE** | F460 | V9.0 | V9.0.0P2T9 |
| **ZTE** | F477 | V8.0 | V8.0.0P2T9 |
| **ZTE** | F477V2 EPON | V2.0 | V2.0.0P2T9 |
| **ZTE** | F663NV3a | V3.1 | V1.0.0P1T6 |
| **ZICG** | F670L XPON | V1.1.01 | V1.1.20P1T4 |
| **ZICG** | SIGMA ZX-F609V9 | V9.0 | V9.0.10P1T1 |
| **ZICG** | ZX-F663NV3a XPON | V2.0 (GM219) | TM-V2.2.0 |
| **ZICG** | ZX-F663NV3a XPON | V9.0 | V9.0.10P1T1 |
| **ZICG** | SIGMA ZX-F663NV9 | V9.0 | V9.0.10P1T1 |
| **ZICG** | SIGMA ZX-F663NV3a | V9.0 | V9.0.10P1T1 |
| **ZICG** | GM220-S | V9.0 | V9.0.10P1T1 |
| **ZICG** | F650 | V3.1 | V3.0.0P1T12 |
| **ZICG** | F663NV3A | V3.0 | V3.0.10P1T1 |
| **ZICG** | SIGMA GM220-S XPON | V9.0 | V9.0 |
| **ZICG** | SIGMA Z99LX XPON | V9.0 | V9.0.0P1T6 |
| **ZTEG** | F670L | V1.1.01 | V1.1.20P1T4 |
| **ZTEG** | F663NV3a | V3.1 | V1.0.0P1T6 |
| **ZTEG** | CL601 | V9.0 | V9.0.0P1T6 |
| **CIOT** | GM220-S | V9.0 | V9.0.10P1T1 |
| **RTEG** | NN-F663NV3a | V9.0 | V9.0.10P1T1 |
| **HWTC** | AZV-63V6 | V1.1.01 | V1.1.20P1T4 |
| **YEKF** | F677 | V9.0 | V9.0.0P10T12 |

Dengan firmware lain, ONT dari model di atas biasanya tetap bisa dipantau, tetapi tombol untuk mengaturnya bisa
tidak tampil.

---

## Model di Luar Daftar

ONT lain yang mendukung **TR-069** tetap bisa disambungkan. Eznom menampilkan apakah ONT itu online, tetapi
RX Power-nya belum tentu terbaca, dan ONT-nya belum bisa diatur. Di halaman **ACS → ONT**, ONT seperti itu diberi
label **Unsupported** atau **Read-only**. Lihat [Arti label](/panduan/pppoe/ont#arti-label).

Ingin modelnya didukung? Sambungkan dulu satu ONT ke ACS, lalu hubungi kami lewat **Bantuan** di eznom dan
sebutkan merek, model, dan firmware-nya. Label di daftar ONT hilang sendiri setelah modelnya didukung.

---

## OLT

OLT yang bisa dipantau dari menu **ACS → OLT**. Cara menambahkannya ada di [panduan OLT](/panduan/acs/olt).

| Merek | Model | Dibaca lewat |
|---|---|---|
| **HSAirpo** | HS-EPT1004 | Web dan Telnet |
| **Tenda** | TES7002 | Web |
| **HSGQ** | EPON | SNMP |
| **HSGQ** | GPON | SNMP |
| **V-SOL** | EPON, termasuk **Jo-Link** | SNMP |

Semuanya hanya dipantau; pengaturan OLT belum bisa diubah dari eznom. OLT yang dibaca lewat SNMP masih baru,
jadi kabari kami bila angkanya tidak cocok dengan halaman web OLT.

OLT Anda tidak ada di daftar? Hubungi kami lewat **Bantuan** dan sebutkan merek, model, serta firmware-nya.
