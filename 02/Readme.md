# Materi Minggu 2: Proses dan Komunikasi Antar Proses pada Sistem Terdistribusi

Prompt : Pahami dulu secara menyeluruh untuk modul ini, sekarang, buatkan ringkasn untuk isi modul sertakan kesipulannya.

## 1. Proses & Sistem Terdistribusi
- Proses: Program di dalam disk yang dimuat ke RAM untuk dieksekusi oleh CPU melalui penjadwalan (scheduling) dan context switch.
- Manajemen Proses OS: Meliputi pembuatan proses (creation), pemindahan proses antar CPU/node (migration), dan pemantauan kinerja (monitoring).
- Sistem Terdistribusi: Kumpulan komputer independen (nodes) yang berkomunikasi lewat jaringan untuk bekerja sebagai satu kesatuan logis (contoh: WhatsApp, Gojek/Grab, multiplayer games).

## 2. Komunikasi Antar Proses (IPC)
Karena node yang terpisah tidak memiliki shared memory, komunikasi antar proses di sistem terdistribusi bergantung pada pengiriman pesan melalui jaringan:   

- Model Pesan: Komunikasi langsung (socket TCP/UDP), tidak langsung (message queue/mailbox), dan pola Publish/Subscribe.
- Message Passing: Pertukaran data langsung antar proses (standar: MPI v5.0, OpenMPI, mpi4py).
- RPC (Remote Procedure Call): Memanggil fungsi pada komputer jarak jauh seolah-olah pemanggilan lokal menggunakan Stub (contoh: gRPC).
- MOM (Message-Oriented Middleware): Pertukaran pesan secara asinkron melalui infrastruktur perantara (protokol: AMQP, MQTT, DDS, XMPP).
- Microservices & Protokol: Layanan mandiri yang berkomunikasi secara sinkron (menunggu respons) atau asinkron (tidak menunggu respons) menggunakan HTTP/HTTPS, TCP, UDP/QUIC, REST, GraphQL, dan gRPC.

## 3. Sinkronisasi Waktu & Koordinasi
- Sinkronisasi Fisik: Menyelaraskan jam lokal tiap node menggunakan referensi Atomic Clock/GPS lewat protokol NTP atau PTP (lebih presisi).
- Lamport Logical Clock: Metode mengurutkan urutan kejadian (event) tanpa jam fisik dengan aturan: tiap kejadian lokal menaikkan nilai jam ($+1$), dan saat menerima pesan, nilai jam diperbarui menjadi $\max(\text{jam lokal}, \text{jam pesan}) + 1$ (dikembangkan lebih lanjut menjadi Vector Clocks, Interval Tree Clocks, dll.).
- Koordinasi Proses: Mencegah konflik seperti deadlock dan race condition menggunakan layanan koordinasi (contoh: ZooKeeper, etcd, Consul, KRaft).

## 4. Tantangan, Solusi, dan Isu Terkini
#### 1. Tantangan & Solusi:
- Message loss - Acknowledgement & transmisi ulang.
- Ordering (urutan) - FIFO pipes, message queues, TCP.
- Deadlock - Timeout & deteksi algoritma.
- Data inconsistency - Algoritma konsensus (Raft, Paxos).
- Security $\rightarrow$ Enkripsi (SSL/TLS) & autentikasi (OAuth2).

#### 2. Isu Terkini: Edge & Fog Computing, Observability/Telemetry, serta orkestrasi kontainer (Kubernetes, Docker Swarm).

## KESIMPULAN
Modul Proses dan Komunikasi Antar Proses pada Sistem Terdistribusi menyimpulkan bahwa agar sekumpulan komputer independen (nodes) dapat beroperasi secara harmonis sebagai satu kesatuan logis, diperlukan mekanisme komunikasi, sinkronisasi, dan koordinasi yang andal melalui jaringan.
- Ketiadaan Shared Memory: Karena proses berjalan pada node yang terpisah secara fisik, komunikasi tidak dapat mengandalkan memori bersama (shared memory), melainkan harus melalui pertukaran pesan jaringan menggunakan mekanisme Message Passing, RPC (Remote Procedure Call), maupun MOM (Message-Oriented Middleware).
- Pola Komunikasi Fleksibel: Arsitektur modern seperti microservices memadukan komunikasi sinkron dan asinkron di atas protokol jaringan standar (TCP, UDP/QUIC, HTTP/HTTPS, REST, GraphQL, dan gRPC) sesuai kebutuhan latensi dan keandalan layanan.
- Sinkronisasi Tanpa Jam Tunggal: Perbedaan jam fisik antar node diatasi melalui penyelarasan waktu eksternal (NTP/PTP) dan pengurutan kejadian secara kausal menggunakan Logical Clock (seperti Lamport Clock dan Vector Clock) agar konsistensi data tetap terjaga.
- Keandalan, Koordinasi, dan Keamanan: Keberhasilan sistem terdistribusi bergantung pada manajemen konflik sumber daya (menggunakan layanan koordinasi seperti ZooKeeper atau etcd), penanganan message loss serta deadlock melalui algoritma konsensus (Raft/Paxos), dan penerapan keamanan komunikasi (SSL/TLS serta OAuth2), yang kini terus berkembang ke arah Edge/Fog Computing, Observability, dan orkestrasi kontainer.
