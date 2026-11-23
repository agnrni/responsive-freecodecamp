# Working with Links

## 1. Target Attribute

Atribut `target` digunakan untuk menentukan di mana sebuah link akan dibuka.

**Contoh:**

```html
<a href="https://freecodecamp.org" target="_blank">
  Visit freeCodeCamp
</a>
```

Ada 4 jenis target yang penting:

| Target | Fungsi |
|---|---|
| `_self` | Membuka link di tab yang sama (default). |
| `_blank` | Membuka link di tab atau jendela baru. |
| `_parent` | Membuka link di halaman induk. |
| `_top` | Membuka link di konteks paling atas atau browser utama. |

Ada juga `_unfencedTop`, tetapi digunakan untuk fitur eksperimental FencedFrame API.

**Ingat:** `_self` = tab sekarang, `_blank` = tab baru.

---

## 2. Absolute dan Relative Paths

**Path** adalah alamat atau lokasi suatu file atau folder.

### A. Absolute Path

Absolute path adalah alamat file yang lengkap, dimulai dari lokasi paling awal (root) hingga nama file.

**Contoh:**

```text
/Users/user/Desktop/fCC/pages/about.html
```

### B. Relative Path

Relative path adalah alamat file berdasarkan lokasi file yang sedang digunakan.

**Contoh:**

```html
<a href="about.html">About Page</a>
```

Jika `about.html` berada dalam folder yang sama dengan file saat ini, cukup tulis nama filenya.

### C. Absolute URL

Absolute URL adalah alamat lengkap untuk mengakses suatu sumber, biasanya di internet.

**Contoh:**

```html
<a href="https://freecodecamp.org">
  Visit freeCodeCamp
</a>
```

Absolute URL biasanya terdiri dari:

- **Protocol:** `https://`
- **Domain:** `freecodecamp.org`
- **Path:** Lokasi sumber yang dituju.

| Jenis | Penggunaan |
|---|---|
| Absolute Path | Menunjukkan lokasi file secara lengkap. |
| Absolute URL | Mengakses sumber dari alamat website lengkap. |
| Relative Path | Menghubungkan file berdasarkan lokasi file saat ini. |

**Ingat:** Absolute = alamat lengkap, Relative = alamat berdasarkan posisi sekarang.

---

## 3. Slash, Single Dot, dan Double Dot

Ketiganya digunakan untuk menunjukkan lokasi file atau folder.

| Simbol | Arti |
|---|---|
| `/` | Pemisah antara nama folder atau file. |
| `./` | Menunjukkan folder saat ini. |
| `../` | Naik satu tingkat ke folder induk. |

**Contoh struktur folder:**

```text
my-app/
├── public/
│   ├── favicon.ico
│   └── index.html
└── src/
    ├── index.css
    └── index.js
```

Jika `index.html` ingin mengambil:

- `favicon.ico` → gunakan `./favicon.ico`
- `index.css` → gunakan `../src/index.css`

**Ingat:**

- `./` = folder sekarang.
- `../` = naik satu folder.
- `/` = pemisah folder.

---

## 4. Link States

Link memiliki 5 kondisi (state) yang bisa diberikan tampilan berbeda menggunakan CSS.

| State | Fungsi |
|---|---|
| `:link` | Link yang belum dikunjungi. |
| `:visited` | Link yang sudah pernah dikunjungi. |
| `:hover` | Saat kursor diarahkan ke link. |
| `:focus` | Saat link mendapat fokus, misalnya menggunakan tombol Tab. |
| `:active` | Saat link sedang diklik atau diaktifkan. |

**Contoh penggunaan CSS:**

```css
a:link {
  color: blue;
}

a:visited {
  color: purple;
}

a:hover {
  color: red;
}

a:focus {
  color: green;
}

a:active {
  color: black;
}
```

**Urutan penulisan CSS yang benar:**

`link` → `visited` → `hover` → `focus` → `active`

---

## 5. Kumpulan Jawaban Kuis

Berikut kumpulan jawaban dari materi yang sudah dipelajari.

| Materi | Nomor 1 | Nomor 2 | Nomor 3 |
|---|---|---|---|
| Target Attribute | B | A | C |
| Absolute & Relative Paths | D | A | C |
| Slash, Dot, Double Dot | A | B | C |
| Link States | A | D | D |

---

## 6. Hafalan Cepat

### TARGET
- `_self` = tab sekarang.
- `_blank` = tab baru.
- `_parent` = halaman induk.
- `_top` = halaman paling atas.

### PATH
- Absolute = alamat lengkap.
- Relative = berdasarkan lokasi sekarang.
- Absolute URL = alamat website lengkap.

### SIMBOL PATH
- `/` = pemisah folder.
- `./` = folder sekarang.
- `../` = folder induk.

### LINK STATES
- `:link` = belum dikunjungi.
- `:visited` = sudah dikunjungi.
- `:hover` = kursor diarahkan.
- `:focus` = mendapat fokus.
- `:active` = sedang diklik.

---

**Kesimpulan:**

Materi *Working with Links* membahas cara mengatur tujuan link, menentukan lokasi file, memahami alamat file, dan memberikan tampilan berbeda pada link berdasarkan interaksi pengguna.