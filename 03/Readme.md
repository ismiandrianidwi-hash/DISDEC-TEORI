# Materi Minggu 3: Sinkronisasi dan Koordinasi pada Sistem Terdistribusi

Prompt : Lakukan hal yang sama pada modul teori yang ketiga ini, Pahami dulu secara menyeluruh, lalu buat ringkasan dari yang sudah di pahami, sertakan kesimpulannya

# RINGKASAN

## 1. Konsep & Urgensi Sinkronisasi
1. Definisi: Koordinasi proses, data, dan sumber daya lintas node agar sistem beroperasi secara konsisten, koheren, dan andal.
2. Masalah Konkurensi Utama:
    - Data Race (Low-level): Terjadi saat minimal dua thread mengakses lokasi memori fisik yang sama secara bersamaan (minimal satu operasi write) tanpa mekanisme penguncian (mutex/lock), sehingga memicu korupsi memori atau nilai yang hilang (lost update).
    - Race Condition (High-level): Kesalahan pada alur logika bisnis akibat urutan eksekusi yang tidak terprediksi (contoh: dua pengguna membeli stok terakhir barang secara bersamaan, atau penarikan saldo ganda yang membuat saldo minus).
    - Deadlock: Kondisi kebuntuan di mana sekumpulan proses saling menunggu sumber daya yang sedang dipegang oleh proses lain secara melingkar.

3. Tantangan Utama: Latensi dan partisi jaringan (network partitioning), skalabilitas, toleransi kesalahan (fault-tolerance), kontrol konkurensi, konsistensi data, serta perbedaan jam antar mesin.

## 2. Sinkronisasi Waktu Fisik (Physical Time)
1. Tujuan & Standar: Menyelaraskan jam nyata (real-time clock) antar node untuk keperluan korelasi log dan penjadwalan event. Standar yang digunakan saat ini adalah UTC (Coordinated Universal Time) yang berlandaskan pada TAI (International Atomic Time), menggantikan GMT.
2. Sumber Referensi: Atomic clock pada satelit GPS (beroperasi di orbit MEO), fasilitas darat (seperti USNO), atau perangkat keras penerima sinyal seperti USB GPS Dongle (gpsd pada Linux).
3. Protokol Utama:
    - NTP (Network Time Protocol, RFC 5905): Bekerja secara hierarkis (stratum) menggunakan implementasi seperti chrony (chronyd & chronyc), menghasilkan akurasi dalam hitungan milidetik hingga mikrodetik di LAN.
    - PTP (Precision Time Protocol, IEEE 1588): Jauh lebih presisi daripada NTP karena memanfaatkan hardware timestamping pada NIC (menggunakan tool linuxptp seperti ptp4l dan phc2sys).

## 3. Sinkronisasi Waktu Logis (Logical Time)
1. Konsep Kausalitas: Menetapkan urutan sebab-akibat antar kejadian (happens-before relationship: jika A -> B dan B -> C, maka A -> C) tanpa bergantung pada jam fisik dunia nyata.
2. Vector Clocks: Pengembangan dari Lamport Clock yang menggunakan struktur array/vektor berukuran sejumlah proses ($N$), misalnya [0, 0, 0] untuk 3 proses.
    - Setiap kejadian lokal atau pengiriman pesan akan menambah nilai indeks proses itu sendiri sebesar $+1$.
    - Saat menerima pesan, proses mengambil nilai maksimum per elemen (element-wise max) antara vektor lokal dan vektor pesan, lalu menambah indeksnya sendiri sebesar $+1$.
    - Aturan Perbandingan: Kejadian $A$ terjadi sebelum $B$ ($A \rightarrow B$) jika seluruh elemen vektor $A \le B$ dan minimal ada satu elemen yang lebih kecil. Jika tidak memenuhi syarat tersebut, keduanya bersifat independen (concurrent).

## 4. Mutual Exclusion Terdistribusi
1. Tujuan: Memastikan hanya satu proses yang boleh masuk ke dalam Critical Section (CS) untuk mengakses sumber daya bersama pada satu waktu. Syarat wajibnya meliputi Mutual Exclusion, Progress, Bounded Waiting, dan Fairness.
2. Perbandingan Algoritma Solusi:
Dalam menyelesaikan masalah Mutual Exclusion pada sistem terdistribusi, terdapat tiga pendekatan algoritma utama yang memiliki karakteristik berbeda. Pertama adalah Centralized Algorithm, di mana satu node ditunjuk sebagai koordinator tunggal yang bertugas mengatur antrean izin bagi proses yang ingin memasuki Critical Section (CS) dan memberikan akses apabila sumber daya sedang bebas. Pendekatan ini memiliki kelebihan karena mekanismenya sederhana serta biaya pesan yang rendah, namun memiliki kelemahan fatal berupa ketergantungan pada satu titik kegagalan (single point of failure) dan rentan mengalami hambatan lalu lintas permintaan (bottleneck).<br>   

Pendekatan kedua adalah Ricart-Agrawala Algorithm, yang bekerja secara terdistribusi penuh tanpa keberadaan koordinator. Dalam mekanisme ini, setiap proses yang ingin mengakses sumber daya bersama akan mengirimkan pesan permintaan berstempel waktu (timestamp) ke seluruh node lain, dan baru diizinkan masuk ke Critical Section setelah menerima balasan persetujuan (OK) dari semua node tersebut (membutuhkan $2 \times (N - 1)$ pesan). Keunggulan algoritma ini terletak pada sifatnya yang toleran terhadap kegagalan (fault tolerant), meskipun harus dibayar dengan overhead lalu lintas komunikasi pesan yang sangat tinggi di dalam jaringan.<br>

Pendekatan ketiga adalah Token-Based Algorithm, yang mengandalkan sebuah token unik yang diedarkan secara bergantian di antara proses-proses dalam sistem. Hanya proses yang sedang memegang atau menyimpan token tersebut yang berhak memasuki Critical Section. Algoritma ini sangat efisien karena hanya memerlukan satu pesan per entri Critical Section, tetapi memiliki tantangan tersendiri berupa sulitnya mendeteksi dan memulihkan kondisi sistem apabila token tersebut hilang di tengah jalan.

## 5. Pemilihan Koordinator (Leader Election)
    - Fungsi: Memilih satu pemimpin secara otomatis untuk mengelola sumber daya bersama, menyinkronkan operasi, atau mengambil keputusan global ketika koordinator lama gagal (crash) atau ada node baru bergabung.
    - Algoritma & Implementasi Industri: Menggunakan Bully Algorithm, Ring Algorithm, maupun algoritma berbasis konsensus seperti Raft (dipakai oleh Kubernetes melalui etcd) dan Paxos / Zab (dipakai oleh Apache ZooKeeper).

# KESIMPULAN
Modul ini menegaskan bahwa sinkronisasi dan koordinasi merupakan fondasi utama untuk mencegah kekacauan data dan kebuntuan eksekusi (data race, race condition, dan deadlock) pada sistem terdistribusi yang berjalan secara paralel tanpa memori bersama. Permasalahan perbedaan waktu dan urutan kejadian diatasi melalui dua pendekatan saling melengkapi: penyelarasan jam perangkat keras berpresisi tinggi menggunakan standar UTC melalui NTP atau PTP, serta pelacakan hubungan sebab-akibat secara logis menggunakan Vector Clocks. Selanjutnya, untuk menjamin akses eksklusif ke sumber daya kritis (Mutual Exclusion) sekaligus menjaga ketersediaan sistem saat terjadi kegagalan node, sistem terdistribusi mengandalkan algoritma terdesentralisasi (seperti Ricart-Agrawala dan Token-Based) serta mekanisme pemilihan pemimpin berbasis konsensus seperti Raft dan Paxos/Zab yang menjadi tulang punggung infrastruktur modern seperti Kubernetes dan Apache ZooKeeper.

