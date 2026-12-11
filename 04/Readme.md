# Materi Minggu 4: Konsistensi dan Replikasi pada Sistem Terdistribusi

Prompt : Pahami materi yang terdapat dalam modul ini, saya ditugaskan untuk membuat ringkasan dari modul ini oleh dosen saya, lalu di repositori ke github, buat juga kesimpulannya

# RINGKASAN

## 1. Konsep Konsistensi & Teorema CAP
- Konsistensi Data: Jaminan bahwa seluruh node (server) dalam sistem terdistribusi memiliki atau menampilkan data yang sama dan up-to-date pada waktu tertentu meskipun data tersebar dan diubah secara bersamaan (contoh: menjaga akurasi saldo transfer antar-rekening di server berbeda). 
- Teorema CAP: Dalam sistem terdistribusi, gangguan pemutusan jaringan (Partition Tolerance / P) adalah hal yang tidak dapat dihindari, sehingga sistem harus memilih kompromi di antara dua aspek lainnya saat partisi terjadi:
    - CP (Consistency + Partition Tolerance): Menolak transaksi sampai jaringan pulih agar data tetap seragam (mengorbankan ketersediaan).
    - AP (Availability + Partition Tolerance): Tetap melayani permintaan pengguna di semua wilayah meskipun data antar-server sementara belum sinkron.
- Trade-Off Latensi dengan Konsistensi: Semakin tinggi tingkat konsistensi yang dijamin (menunggu semua server sinkron sebelum merespons), semakin tinggi latensi yang dirasakan pengguna; sebaliknya, konsistensi yang lebih longgar menghasilkan waktu respons yang jauh lebih cepat.

## 2. Model Konsistensi (Consistency Models)
Urutan spektrum model konsistensi dari yang paling ketat (Strong) hingga paling longgar (Weak):
1. Linearizability: Varian terkuat dari strong consistency; setiap operasi tampak dieksekusi secara atomik dan langsung dalam urutan global real-time yang sama bagi semua node (contoh: pengecekan keunikan ID/username pada etcd, ZooKeeper, dan Google Spanner).
2. Strong Consistency: Setiap operasi baca (read) setelah tulis (write) pasti langsung mendapatkan nilai terbaru di seluruh node (menggunakan Two-Phase Commit atau Paxos, misalnya pada sistem perbankan).
3. Sequential Consistency: Semua node melihat urutan eksekusi operasi yang sama, meskipun tidak harus langsung sinkron secara real-time.
4. Causal Consistency: Operasi yang memiliki hubungan sebab-akibat wajib dijaga urutannya (misalnya komentar pada media sosial tidak boleh muncul sebelum postingan aslinya), sedangkan operasi independen boleh berbeda urutan.
5. Read-Your-Writes Consistency: Menjamin pengguna selalu langsung melihat hasil perubahan datanya sendiri (contoh: pesan terkirim langsung muncul di layar pengirim meski belum sampai ke penerima).
6. Monotonic Read Consistency: Menjamin pengguna tidak akan pernah melihat versi data yang lebih lama dibandingkan versi yang sudah pernah dibacanya sebelumnya saat melakukan refresh.
7. Eventual Consistency: Data tidak langsung seragam seketika, tetapi dijamin akan menjadi sama pada akhirnya jika tidak ada pembaruan baru dalam rentang waktu tertentu. Konsep ini menjadi dasar prinsip BASE (Basically Available, Soft-state, Eventual consistency) pada sistem seperti Amazon DynamoDB dan Apache Cassandra.

## 3. Replikasi Data & Strategi Sinkronisasi
- Pengertian & Tujuan: Proses membuat dan memelihara salinan data yang sama di beberapa node untuk meningkatkan ketersediaan (availability), kinerja baca (performance), reliabilitas, dan skalabilitas.
- Jenis Arsitektur Replikasi:
    - Master-Slave (Primary-Secondary): Satu node utama menangani operasi tulis (write) dan node replika melayani operasi baca (read). Konsistensi kuat, tetapi rentan bottleneck di master (contoh: PostgreSQL streaming replication).
    - Multi-Master (Peer-to-Peer): Semua node dapat melakukan tulis dan baca sekaligus; fleksibel namun rawan konflik penulisan (contoh: PostgreSQL logical replication, Cassandra, MongoDB, Apache Ignite).
- Strategi Sinkronisasi Replika:
    - Berdasarkan Waktu: Synchronous (menunggu semua replika commit, paling konsisten namun lambat), Semi-synchronous (menunggu minimal satu replika, digunakan MySQL), dan Asynchronous (langsung commit di sumber tanpa menunggu replika, paling cepat tetapi berisiko kehilangan data jika master gagal).
    - Berdasarkan Cara Penyebaran: Pull-based (replika mengecek pembaruan secara berkala), Push-based (sumber aktif mengirim perubahan lewat CDC, WebSockets, atau SSE), dan Hybrid.
    - Penanganan Konflik: Menggunakan LWW (Last Write Wins) berbasis timestamp terbaru, Vector Clock, CRDT (Conflict-free Replicated Data Types) seperti pada Yjs untuk penyuntingan kolaboratif, serta OT (Operational Transformation) yang menyesuaikan indeks perubahan lokal secara konkuren.

## 4. Protokol Replikasi & Studi Kasus Industri
- Primary-based: Satu node menjadi pusat penulisan dan menyebarkan pembaruan ke replika.
- Quorum-based: Operasi tulis ($W$) dan baca ($R$) dinyatakan sah jika memenuhi syarat irisan $W + R > N$ (total node), sehingga pembacaan selalu menjamin perolehan data versi terbaru.
- State Machine Replication: Leader mengurutkan seluruh perintah ke dalam log dan memastikan semua replika mengeksekusi urutan log yang identik secara deterministik.
- Gossip Protocol: Penyebaran status dan pembaruan data secara epidemik/acak ke beberapa peer setiap detik hingga seluruh klaster terinformasi (digunakan pada Apache Cassandra).
- Chain Replication: Node disusun berantai dari head hingga tail; operasi tulis masuk melalui head dan diteruskan berurutan sampai tail, sedangkan operasi baca dilayani langsung oleh tail.
- Studi Kasus Industri: Penerapan streaming replication pada PostgreSQL 18 dan arsitektur multi-master pada Apache Ignite 3.

# KESIMPULAN
Modul Konsistensi dan Replikasi pada Sistem Terdistribusi menegaskan bahwa replikasi data merupakan kunci utama untuk mencapai ketersediaan tinggi (high availability), keandalan, serta skalabilitas performa dengan cara mendistribusikan salinan data ke berbagai node. Namun, keberadaan banyak salinan data menuntut mekanisme kontrol konsistensi yang tepat karena adanya kompromi mendasar antara konsistensi, ketersediaan, dan toleransi partisi jaringan (Teorema CAP) serta trade-off antara tingkat konsistensi dan latensi. Oleh karena itu, perancang sistem terdistribusi harus memilih kombinasi model konsistensi (mulai dari Linearizability yang ketat hingga Eventual Consistency berbasis BASE), strategi sinkronisasi (synchronous hingga asynchronous), mekanisme resolusi konflik (seperti CRDT dan OT), serta protokol replikasi (seperti Quorum, State Machine, Gossip, atau Chain Replication) yang paling sesuai dengan karakteristik kebutuhan aplikasi di industri.

