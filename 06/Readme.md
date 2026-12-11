# Materi Minggu 6: Distributed File System

Prompt : Pahami materi yang terdapat dalam modul ini secara menyeluruh, saya ditugaskan untuk membuat ringkasan dari modul ini oleh dosen saya, lalu di repositori ke github, buat juga kesimpulannya.

# RINGKASAN
## 1. Konsep Dasar File System (FS)
- Pengertian: Metode yang digunakan sistem operasi untuk mengelola, mengatur, dan menyimpan file pada media penyimpanan fisik (seperti harddisk, SSD, dan USB flashdisk).
- Contoh pada Berbagai OS: Linux menggunakan ext4, XFS, btrfs, dan ReiserFS; DOS/Windows menggunakan FAT16, FAT32, dan NTFS; sedangkan macOS menggunakan APFS.
- Alur Akses & Hierarki FS: Aplikasi pada user space mengakses file melalui System Call Interface (read(), write()), diteruskan ke Virtual File System (VFS), kemudian ke driver kernel hingga ke perangkat keras penyimpanan. Pengguna hanya melihat hierarki FS (struktur direktori dan file seperti standar FHS) tanpa perlu mempedulikan jenis FS di baliknya.

## 2. Distributed File System (DFS) & Perbandingan Infrastruktur Penyimpanan
- Pengertian DFS: Sistem abstraksi perangkat lunak yang terkoordinasi atas sekumpulan media penyimpanan yang tersebar di banyak node. DFS menyembunyikan heterogenitas, kegagalan perangkat keras, dan konkurensi sehingga bagi pengguna tetap terlihat sebagai satu media penyimpanan tunggal yang terintegrasi dan berkinerja tinggi melalui Global Namespace.
- Perbandingan Arsitektur Penyimpanan:
    - DAS (Direct-Attached Storage): Penyimpanan yang terpasang langsung ke satu komputer/server lokal (menjadi fondasi penyimpanan tiap node pada DFS).
    - NAS (Network-Attached Storage): Penyimpanan bersama berbasis file system yang diakses melalui jaringan umum dengan manajemen yang lebih mudah.
    - SAN (Storage Area Network): Penyimpanan bersama tingkat blok (block storage) melalui jaringan khusus (dedicated network) berkecepatan tinggi namun berbiaya mahal (umumnya untuk database besar atau virtualisasi).
- Contoh Implementasi DFS: Google File System (GFS) dan penerusnya Colossus (dipakai di YouTube, Gmail, Google Docs), CephFS, GlusterFS, HDFS (Hadoop Distributed File System), dan Lustre.

## 3. Studi Kasus: Hadoop Distributed File System (HDFS)
- Karakteristik: Sistem berkas terdistribusi open-source yang dirancang untuk menyimpan dan memproses dataset berukuran sangat besar secara scalable dan fault-tolerant di atas klaster commodity hardware (perangkat keras standar yang murah dan mudah diganti).
- Arsitektur Master-Slave:
    - NameNode (Master): Mengelola metadata sistem berkas (nama file, direktori, lokasi blok, serta jumlah replika).
    - DataNodes (Slave): Menyimpan blok-blok data fisik secara aktual di berbagai rack server dan mereplikasinya antar-node untuk menjamin ketersediaan tinggi (high availability).
- Lingkungan Eksekusi: Apache Hadoop versi 3.5.0 dikompilasi menggunakan JDK 17 dan dapat dijalankan dengan Java 17 (pada server) maupun Java 17/21 (pada sisi klien).

## 4. Cloud Storage & Relasinya dengan DFS
- Pengertian Cloud Storage: Model penyimpanan data jarak jauh berbasis internet di mana kapasitas penyimpanan fisik dari banyak server dikelola sebagai satu pool logis oleh penyedia layanan komputasi awan (contoh: Amazon S3, Azure Blob Storage, dan Google Cloud Storage).
- Relasi dengan DFS: Cloud storage berperan sebagai wadah penyimpanan data mentah, sementara pengorganisasian dan operasi sistem berkasnya dapat dikelola oleh DFS—misalnya HDFS yang dikonfigurasi melalui core-site.xml (fs.s3a) untuk membaca dan menulis data langsung ke Amazon S3.
- Tipe Cloud Storage:   
    - Block Storage: Menggunakan protokol FC atau iSCSI dengan antarmuka DAS/SAN; berlatensi rendah dan optimal untuk data terstruktur.
    - File Storage: Menggunakan TCP/IP dengan antarmuka NFS/SMB; cocok untuk file sharing dan global file locking.
    - Object Storage: Menggunakan TCP/IP dengan antarmuka HTTP/REST (seperti S3); menawarkan skalabilitas tanpa batas dan mudah diakses lintas LAN maupun WAN.
Studi Kasus Sistem Penyimpanan Modern: Ceph (penyimpanan terdistribusi terpadu), CubeFS (mendukung antarmuka S3, HDFS, dan POSIX sekaligus untuk kebutuhan big data dan AI/LLM), RustFS dan PGSTY SILO (alternatif open-source berkinerja tinggi yang kompatibel dengan S3/MinIO), serta Rook (orkestrator penyimpanan cloud-native untuk Kubernetes).

# KESIMPULAN
Modul Distributed File System menyimpulkan bahwa seiring pertumbuhan skala data dan kebutuhan komputasi terdistribusi, pengelolaan berkas konvensional pada satu mesin (local file system maupun DAS) tidak lagi memadai dan harus berevolusi menjadi Distributed File System (DFS). Melalui lapisan abstraksi perangkat lunak yang terkoordinasi, DFS menyatukan berbagai media penyimpanan di banyak node ke dalam satu ruang nama global (Global Namespace) yang andal, toleran terhadap kegagalan, dan berkinerja tinggi—sebagaimana diwujudkan pada arsitektur master-slave (NameNode dan DataNode) milik HDFS. Pada ekosistem modern, konsep DFS berintegrasi erat dengan teknologi Cloud Storage (khususnya tipe Object, File, dan Block Storage) serta platform penyimpanan cloud-native seperti Ceph, CubeFS, dan Rook untuk mendukung pemrosesan big data, AI, dan infrastruktur kontainer berskala masif.
