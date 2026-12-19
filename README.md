# Route-Saver

Aplikasi penentuan rute pengiriman dengan algoritma Clarke-Wright Savings, lengkap dengan visualisasi rute.


## Anggota Tim

| Nama | NIM |
| --- | --- |
| Annisa Azzahra M. | 2610312114 |
| Annisa Diniatul A. | 2610312113 |
| Rasyad Kurniawan S. | 2610312132 |

## Tentang Aplikasi

RouteSaver membantu menentukan rute kendaraan dari satu depot ke banyak pelanggan, dengan kapasitas kendaraan yang terbatas (Capacitated Vehicle Routing Problem). Kita isi data depot, kapasitas kendaraan, dan daftar pelanggan (koordinat dan jumlah permintaan). Aplikasi menghitung rutenya, menampilkannya di peta, lalu membandingkan total jaraknya dengan kalau tiap pelanggan dikirim satu per satu.

Fitur utama:
- CRUD rencana pengiriman dan data pelanggan
- Optimasi rute dengan Clarke-Wright Savings
- Peta rute berwarna (SVG), perbandingan jarak, dan tabel 10 savings terbesar
- Ekspor hasil ke CSV

Teknologi: Node.js, Express, EJS, Sequelize (SQLite).

## Pemenuhan Ketentuan Tugas

| Ketentuan | Lokasi |
| --- | --- |
| OOP, minimal 2 class | `src/classes/` (`Location`, `Depot`, `Customer`, `Route`, `ClarkeWrightSolver`) |
| Inheritance / polymorphism | `Depot` dan `Customer` mewarisi `Location`, method `describe()` di-override |
| Algoritma matematis (CPMK-1) | `src/classes/ClarkeWrightSolver.js` |
| Promise / async-await (min. 2) | `src/services/planService.js`: query database + transaksi, dan tulis file CSV pakai `fs.promises` |
| EJS, min. 3 halaman, layout | `views/` (beranda, form input, hasil) dengan `layout.ejs` |
| Sequelize, 2 tabel relasi | `src/database.js`: `Plan` 1..n `CustomerModel`, `Plan` 1..n `RouteResult` |
| CRUD lengkap | Model `Plan` (buat, lihat, ubah, hapus) |

## Cara Menjalankan

Butuh Node.js versi 18 atau lebih baru.

```bash
git clone https://github.com/USERNAME/Route-Saver.git
cd Route-Saver
npm install
node seed.js    # opsional, isi data contoh
npm start
```

Lalu buka http://localhost:3000. Database SQLite dibuat otomatis di folder `data/`.

Untuk tes algoritma: `npm test`

## Struktur Folder

```
Route-Saver/
├── app.js                 # server Express + routing
├── seed.js                # data contoh
├── src/
│   ├── database.js        # koneksi dan model Sequelize
│   ├── classes/           # class OOP dan solver
│   └── services/          # logika async (database dan file)
├── views/                 # template EJS (layout.ejs + halaman)
├── public/style.css
└── test/solver.test.js
```

## Algoritma Clarke-Wright Savings (CPMK-1)

1. Mulai dengan satu rute per pelanggan (depot, pelanggan i, balik ke depot).
2. Hitung penghematan tiap pasangan pelanggan: `s(i,j) = d(0,i) + d(0,j) - d(i,j)`, dengan `0` adalah depot.
3. Urutkan dari penghematan terbesar ke terkecil.
4. Gabungkan rute i dan j kalau keduanya ada di rute berbeda, sama-sama berada di ujung rute, dan total muatan tidak melebihi kapasitas.

Jarak dihitung dengan rumus Euclidean. Kompleksitas penyusunan savings O(n² log n).

## Diagram Class

```mermaid
classDiagram
  class Location {
    +id
    +name
    +x
    +y
    +distanceTo(other)
    +describe()
  }
  class Depot {
    +describe()
  }
  class Customer {
    +demand
    +describe()
  }
  class Route {
    +depot
    +customers
    +load
    +distance
    +path
  }
  class ClarkeWrightSolver {
    +depot
    +customers
    +capacity
    +validate()
    +computeSavings()
    +solve()
  }
  Location <|-- Depot
  Location <|-- Customer
  ClarkeWrightSolver --> Route : menghasilkan
  Route o-- Customer
```

## ERD Database

```mermaid
erDiagram
  Plan ||--o{ CustomerModel : memiliki
  Plan ||--o{ RouteResult : menghasilkan
  Plan {
    int id
    string name
    string depotName
    float depotX
    float depotY
    float capacity
  }
  CustomerModel {
    int id
    int planId
    string name
    float x
    float y
    float demand
  }
  RouteResult {
    int id
    int planId
    int routeNumber
    text sequence
    float load
    float distance
  }
```

Kalau satu `Plan` dihapus, pelanggan dan hasil rute miliknya ikut terhapus (`ON DELETE CASCADE`).

## Tampilan Aplikasi

(Tempel screenshot di sini setelah diupload ke folder `screenshots/`)

![Beranda](screenshots/beranda.png)
![Hasil Rute](screenshots/hasil.png)

## Penggunaan AI (CPMK-2)

Proyek ini dikerjakan dengan bantuan AI (Claude) untuk merancang struktur program, menulis kode, dan membuat pengujian.
