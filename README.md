# 🤖 Automata Course Coding Assignment

Repositori ini merupakan kumpulan tugas pemrograman mata kuliah **Otomata (Teori Bahasa dan Otomata)** yang dikerjakan secara berkelompok.

## 👥 Anggota Kelompok

| Nama | NRP | Kelas |
| --- | --- | --- |
| Algof Kristian Zega | 5025231235 | Otomata (E) |
| Gregorius Setiadharma | 5025231268 | Otomata (E) |
| Muhammad Davin Aulia Risky | 5025231275 | Otomata (E) |
| Muhammad Aditya Handrian | 5025231292 | Otomata (E) |

---

## 📁 Struktur Repositori

```
automata-course-coding-assignment/
├── week1/          # Binary Checker & Arithmetic Expression Checker
├── week4/          # DFA Simulator
├── week5/          # Moore Machine Simulator
└── week11/         # CYK Algorithm Parser
```

---

## 📚 Daftar Tugas

### 📌 Week 1 - String Validation
Implementasi program untuk validasi string.

| No | Topik | Deskripsi |
| --- | --- | --- |
| 1 | **Binary Checker** | Mengecek apakah string biner valid berdasarkan himpunan substring yang diizinkan |
| 2 | **Arithmetic Expression Checker** | Memvalidasi ekspresi matematika dengan pengecekan tanda kurung dan operator |

🔗 [Lihat Detail Week 1](./week1/README.md)

---

### 📌 Week 4 - Deterministic Finite Automaton (DFA)
Implementasi simulator DFA dengan 3 pendekatan berbeda.

| Versi | Metode Input | Keterangan |
| --- | --- | --- |
| 1 | Hardcoded JSON | Input langsung di dalam kode |
| 2 | File JSON eksternal | Membaca input dari file `.json` |
| 3 | Library `automata-lib` | Menggunakan library DFA Python |

🔗 [Lihat Detail Week 4](./week4/README.md)

---

### 📌 Week 5 - Moore Machine
Implementasi simulator Moore Machine untuk menghasilkan output berdasarkan transisi state.

| Versi | Metode Input | Keterangan |
| --- | --- | --- |
| 1 | Hardcoded JSON | Input langsung di dalam kode |
| 2 | File JSON eksternal | Membaca input dari file `.json` |

🔗 [Lihat Detail Week 5](./week5/README.md)

---

### 📌 Week 11 - CYK Algorithm
Implementasi algoritma **Cocke-Younger-Kasami (CYK)** untuk parsing Context-Free Grammar (CFG) dalam bentuk Chomsky Normal Form (CNF).

| Fitur | Deskripsi |
| --- | --- |
| Input | File JSON berisi grammar dan kalimat yang akan diparse |
| Output | `True` jika kalimat dapat dibentuk oleh grammar, `False` jika tidak |

🔗 [Lihat Detail Week 11](./week11/README.md)

---

## 🛠️ Teknologi

- **Bahasa Pemrograman**: Python 3.x
- **Format Input**: JSON
- **Library** (opsional): `automata-lib` untuk Week 4

---

## 🚀 Cara Menjalankan

1. **Clone repositori**
   ```bash
   git clone https://github.com/algof/automata-course-coding-assignment.git
   cd automata-course-coding-assignment
   ```

2. **Masuk ke direktori minggu yang diinginkan**
   ```bash
   cd week4  # contoh
   ```

3. **Jalankan program Python**
   ```bash
   python source_code_1.py
   ```

> 📝 **Catatan**: Setiap direktori mingguan memiliki README tersendiri yang menjelaskan cara penggunaan secara detail.

---

## 📖 Referensi

- [Teori Bahasa dan Otomata - Michael Sipser](https://www.amazon.com/Introduction-Theory-Computation-Michael-Sipser/dp/113318779X)
- [automata-lib Documentation](https://pypi.org/project/automata-lib/)

---

## 📄 Lisensi

Repositori ini dibuat untuk keperluan akademis pada mata kuliah Otomata di Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember (ITS).

---

<p align="center">
  <i>Made with ❤️ by Kelompok 5 - Otomata (E)</i>
</p>
