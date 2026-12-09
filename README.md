# bengkelKustomAi

Prototipe antarmuka pencarian suku cadang motor kustom lintas marketplace dengan pratinjau konsep

> [!NOTE]
> Proyek ini masih dalam tahap awal (*Work In Progress*) dan baru berupa prototipe antarmuka (*UI*). Seluruh data suku cadang merupakan contoh ilustratif, sementara tombol tautan akan mengarahkan langsung ke halaman hasil pencarian di marketplace terkait.

## Fitur Prototipe Saat Ini

* **Pemilihan Gaya & Filter:** Mendukung pilihan gaya dasar (*Chopper*, *Bobber*, *Café racer*, *Scrambler*) atau input gaya kustom, pengaturan rentang harga (`Rp`), serta filter wilayah (*Domestik*, *Internasional*, *Keduanya*).
* **Kategori Part & Tautan Marketplace:** Menampilkan daftar kategori komponen yang relevan beserta tombol pencarian langsung menuju marketplace terkait.
* **Pratinjau Konsep Interaktif:** Pengguna dapat mencentang komponen untuk menampilkan ilustrasi sketsa pemasangan part pada motor dasar.

## Arsitektur Rencana (Versi Penuh)

| Komponen | Target Implementasi | Status |
| :--- | :--- | :--- |
| Antarmuka (*Frontend*) | HTML5, CSS3, JavaScript | Selesai (Prototipe) |
| Katalog Global | eBay Browse API & AliExpress Affiliate API | Belum dikerjakan |
| Katalog Domestik | Shopee Affiliate API & pencarian web umum | Belum dikerjakan |
| Visualisasi 3D | Generator *Image-to-3D* (Tripo / Meshy / Rodin) | Belum dikerjakan |

## Tahapan Pengembangan

- [x] Prototipe antarmuka interaktif (seleksi gaya, filter, tautan pencarian langsung, dan pratinjau sketsa konsep)
- [ ] Integrasi API resmi marketplace untuk data produk *real-time*
- [ ] Logika pencarian ulang otomatis (*agentic search loop*) saat hasil kurang relevan
- [ ] Penggantian ilustrasi sketsa dengan render model 3D dari foto produk asli

## Batasan Prototipe

> [!IMPORTANT]
> Tampilan visual pada bagian *Pratinjau konsep* saat ini berupa ilustrasi sketsa statis, bukan render 3D sesungguhnya. Seluruh transaksi pembelian dilakukan langsung di platform marketplace tujuan.

## Lisensi

[MIT License](LICENSE)
