# 🗓️ Aplikasi Penghitung Hari
**Tugas 4 - Pemrograman Berbasis Objek (Java)**  
Dibuat oleh: **Muhammad Syarif Riduan**
npm:**2310010459**

## 📘 Deskripsi
Aplikasi ini merupakan program berbasis **Java Swing** yang digunakan untuk menghitung jumlah hari dalam bulan tertentu serta selisih hari antara dua tanggal.  
Aplikasi ini dirancang menggunakan **NetBeans IDE** dengan antarmuka **JFrame Form** dan komponen tambahan **JCalendar (com.toedter.calendar)** untuk memudahkan pengguna memilih tanggal.

## ⚙️ Fitur Utama
- Menampilkan jumlah hari dalam bulan dan tahun tertentu.  
- Menampilkan hari pertama dan hari terakhir dalam bulan tersebut (misalnya Senin, Selasa, dll).  
- Menghitung selisih hari antara dua tanggal yang dipilih pengguna.  
- Otomatis menyesuaikan nilai bulan dan tahun ketika pengguna memilih tanggal di kalender.  
- Menggunakan `Spinner` untuk input tahun tanpa format desimal.  

## 🧩 Komponen GUI yang Digunakan
- **JPanel** – sebagai wadah utama antarmuka.  
- **JComboBox** – memilih nama bulan.  
- **JSpinner** – memilih tahun.  
- **JCalendar** – menampilkan kalender utama.  
- **JDateChooser** – memilih tanggal awal dan akhir untuk perhitungan selisih hari.  
- **JButton** – tombol aksi ("Hitung" dan "Hitung Selisih").  
- **JLabel** – menampilkan hasil perhitungan.  

## 🧮 Cara Kerja Program
1. Pengguna memilih **bulan** dan **tahun** dari combo box dan spinner.  
2. Menekan tombol **Hitung** akan menampilkan:
   - Jumlah hari pada bulan tersebut.
   - Hari pertama dan hari terakhir dalam bulan.  
3. Untuk menghitung selisih hari:
   - Pilih dua tanggal menggunakan **DateChooser**.
   - Tekan tombol **Hitung Selisih** untuk menampilkan jumlah selisih hari.  
4. Program menggunakan **`java.time`** API (kelas `LocalDate`, `YearMonth`, dan `ChronoUnit`) untuk pengolahan tanggal yang akurat.

## 💻 Teknologi yang Digunakan
- **Java SE 8+**
- **Swing GUI (JFrame Form)**
- **Library JCalendar (com.toedter.calendar)**
- **NetBeans IDE**

## 🧠 Konsep Pemrograman yang Diterapkan
- Event Handling (`ActionListener`, `ChangeListener`)
- Manipulasi tanggal dengan `LocalDate` dan `YearMonth`
- Pemformatan tanggal menggunakan `TextStyle` dan `Locale`
- Validasi input pengguna (memastikan tanggal terisi)

## 🖼️ Tampilan Aplikasi
<img width="933" height="669" alt="image" src="https://github.com/user-attachments/assets/f46255d4-db0a-43d4-b644-dd3f3c6a1665" />
