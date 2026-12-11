# Materi Minggu 5: Fault Tolerance

Prompt : Lakukan hal yang sama pada modul ini, pahami materi yang terdapat dalam modul ini, saya ditugaskan untuk membuat ringkasan dari modul ini oleh dosen saya, lalu di repositori ke github, buat juga kesimpulannya yaa

# RINGKASAN
## 1. Konsep & Urgensi Fault Tolerance
- Pengertian: Kemampuan suatu sistem untuk tetap mempertahankan operasionalnya secara tepat meskipun terjadi kegagalan atau kesalahan pada satu maupun beberapa komponennya.
- Arti Penting: Sangat krusial bagi sistem terdistribusi dan terdesentralisasi yang tersusun atas banyak komponen terhubung, terutama pada aplikasi high availability, mission-critical, dan life-critical yang menuntut layanan tetap berjalan tanpa henti meski koneksi antar-komponen bermasalah.

## 2. Jenis & Klasifikasi Fault
- Berdasarkan Karakteristik Perilaku:
    - Transient Fault: Kegagalan yang terjadi sementara akibat gangguan eksternal sesaat (contoh: sambaran petir).
    - Intermittent Fault: Kegagalan yang muncul dan hilang secara berulang (contoh: overheat pada perangkat keras).
    - Permanent Fault: Kegagalan bersifat tetap atau permanen hingga komponen diperbaiki/diganti.
    - Byzantine Fault: Kondisi paling kompleks di mana komponen yang gagal memberikan hasil atau sinyal yang acak, menyesatkan, dan tidak konsisten antar-node (dianalogikan sebagai pengkhianat/traitor).
- Berdasarkan Sumber Kegagalan :
    - Hardware Faults: Kerusakan fisik perangkat keras seperti disk crash atau power failure.
    - Software Faults: Kesalahan internal perangkat lunak seperti bugs, memory leak, atau race condition.
    - Communication Faults: Gangguan transmisi jaringan seperti packet loss dan network partition.

## 3. Teknik & Design Patterns untuk Mencapai Fault Tolerance
- Redundancy and Replication: Menggandakan sumber daya dan data ke berbagai node agar sistem tidak bergantung pada satu titik kegagalan (single point of failure).
- Load Balancing: Mendistribusikan beban trafik ke beberapa instance aplikasi aktif menggunakan load balancer seperti HAProxy atau Nginx.
- Checkpointing and Rollback Recovery: Menyimpan status sistem secara berkala (checkpointing) ke media penyimpanan agar ketika terjadi kegagalan, sistem dapat dipulihkan dari titik simpan terakhir (rollback recovery) tanpa mengulang dari awal, sehingga meminimalkan kehilangan data dan waktu pemrosesan.
- Heartbeat and Failure Detection: Pengiriman sinyal berkala (heartbeat) antar-komponen untuk memastikan status aktif; jika sinyal tidak diterima dalam batas waktu tertentu, komponen dianggap gagal dan tidak responsif.
- Retry Mechanism: Mencoba kembali panggilan ke layanan eksternal yang gagal secara otomatis (misalnya menggunakan library tenacity di Python).
- Circuit Breaker Pattern: Pola desain pada microservices untuk mencegah kegagalan berantai (cascading failure) menggunakan mesin status (state machine):
    - Closed: Permintaan berjalan normal sambil dipantau tingkat kegagalannya.
    - Open: Jika batas kegagalan terlewati, panggilan langsung diblokir sementara agar layanan punya waktu pulih.
    - Half-Open: Setelah batas waktu (timeout) selesai, sejumlah permintaan terbatas diizinkan masuk untuk menguji apakah layanan sudah pulih.
- Consensus and Coordination: Mekanisme antar-node untuk menyepakati satu nilai, status, atau urutan operasi yang sah meskipun terjadi kegagalan atau keterlambatan jaringan (contoh: algoritma Raft pada database leader election, komitmen mayoritas pada cloud storage seperti Google Drive, serta validasi transaksi pada blockchain).

## 4. Actor Model & Implementasi pada Bahasa Pemrograman
- Actor Model untuk Supervisi Proses: Arsitektur komputasi konkuren di mana setiap actor berkomunikasi secara asinkron melalui mailbox. Dalam hierarki supervisi (Supervisor-Worker), supervisor memantau kesehatan actor di bawahnya (check if alive) dan melakukan tindakan pemulihan seperti restart otomatis apabila terjadi kegagalan.
- Implementasi di Berbagai Bahasa & Peranti:
    - Dukungan Bawaan (Built-in): Erlang/Elixir (memiliki mekanisme bawaan Actor Model dan Supervisor-Worker) serta Pony (bahasa yang dirancang khusus berbasiskan Actor Model).
    - Pustaka Pihak Ketiga (3rd Party Library): Python menggunakan Xoscar, tenacity (retry), dan pybreaker (circuit breaker); Java menggunakan Apache Pekko (Actor Model) dan Resilience4j (fault tolerance); serta ekosistem lain seperti paket di npm (JavaScript) dan crates.io (Rust).

# KESIMPULAN 
Modul Fault Tolerance menyimpulkan bahwa kegagalan perangkat keras, perangkat lunak, maupun jaringan—termasuk kegagalan kompleks seperti Byzantine fault—merupakan hal yang tidak terhindarkan dalam arsitektur sistem terdistribusi dan terdesentralisasi. Untuk menjamin ketersediaan tinggi (high availability) dan keandalan operasional tanpa henti, sistem harus dirancang menggunakan kombinasi pola pertahanan dan pemulihan berlapis, mulai dari redundansi serta load balancing, deteksi kegagalan dini melalui heartbeat, retry, dan circuit breaker, hingga pemulihan status lewat checkpointing-rollback dan kesepakatan klaster melalui algoritma konsensus. Penerapan konsep ini semakin kokoh dengan dukungan paradigma Actor Model beserta hierarki Supervisor-Worker yang tersedia baik secara bawaan (seperti pada Erlang/Elixir dan Pony) maupun melalui pustaka modern pada bahasa seperti Python dan Java.
