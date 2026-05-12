# Requirements Document

## Introduction

Game platformer 2D bergaya Mario Bros yang dibangun menggunakan GDScript di Godot Engine. Proyek ini bertujuan sebagai media pembelajaran game development sekaligus menghasilkan game yang dapat dimainkan. Game menampilkan karakter pemain yang dapat bergerak dan melompat di atas platform, mengumpulkan koin, menghindari atau mengalahkan musuh, serta maju melalui beberapa level dengan tingkat kesulitan yang meningkat.

---

## Glossary

- **Player**: Karakter yang dikendalikan oleh pemain.
- **World**: Keseluruhan lingkungan permainan yang terdiri dari satu atau lebih Level.
- **Level**: Satu tahap permainan dengan layout platform, musuh, dan item yang unik.
- **Platform**: Permukaan padat yang dapat dipijak oleh Player.
- **Ground**: Platform dasar yang membentuk lantai Level.
- **Enemy**: Karakter non-pemain yang bergerak dan dapat merugikan Player.
- **Coin**: Item kolektibel yang memberikan poin kepada Player.
- **Power_Up**: Item yang memberikan kemampuan tambahan kepada Player.
- **Health**: Jumlah nyawa yang dimiliki Player sebelum Game Over.
- **Score**: Nilai numerik yang mencerminkan performa Player dalam permainan.
- **Game_Manager**: Sistem pusat yang mengelola state permainan, skor, dan transisi level.
- **HUD**: Heads-Up Display — antarmuka layar yang menampilkan informasi permainan kepada pemain.
- **Checkpoint**: Titik simpan sementara dalam Level yang menjadi posisi respawn Player.
- **Spawn_Point**: Titik kemunculan awal Player di setiap Level.
- **Goal_Flag**: Objek di akhir Level yang menandai penyelesaian Level.
- **Tile_Map**: Sistem peta berbasis tile yang digunakan untuk membangun layout Level.
- **Camera**: Komponen yang mengikuti pergerakan Player dan menampilkan area permainan.
- **Physics_Engine**: Sistem fisika Godot yang menangani gravitasi, tumbukan, dan pergerakan.

---

## Requirements

### Requirement 1: Pergerakan Dasar Player

**User Story:** Sebagai pemain, saya ingin menggerakkan karakter ke kiri dan kanan serta melompat, agar saya dapat menjelajahi level dan menghindari rintangan.

#### Acceptance Criteria

1. WHEN tombol arah kiri atau kanan ditekan, THE Player SHALL bergerak secara horizontal dengan kecepatan 200 piksel per detik.
2. WHEN tombol lompat ditekan dan Player berada di atas Platform atau Ground, THE Player SHALL melompat dengan kecepatan vertikal awal sebesar 500 piksel per detik ke atas.
3. WHILE Player berada di udara, THE Physics_Engine SHALL menerapkan gravitasi sebesar 980 piksel per detik kuadrat ke bawah pada Player.
4. WHILE Player bergerak secara horizontal, THE Player SHALL menghadap ke arah pergerakan.
5. WHEN Player tidak menekan tombol arah horizontal, THE Player SHALL berhenti bergerak secara horizontal dalam waktu 0,1 detik.
6. IF Player menekan tombol lompat saat berada di udara, THEN THE Player SHALL mengabaikan input lompat tersebut.
7. THE Player SHALL memiliki animasi idle, berjalan, melompat, dan jatuh yang berbeda-beda.

---

### Requirement 2: Fisika dan Tumbukan Platform

**User Story:** Sebagai pemain, saya ingin karakter berdiri di atas platform dan tidak menembus objek padat, agar pergerakan terasa nyata dan dapat diprediksi.

#### Acceptance Criteria

1. WHEN Player menyentuh permukaan atas Platform atau Ground, THE Physics_Engine SHALL menghentikan pergerakan vertikal Player ke bawah.
2. WHEN Player menyentuh sisi samping Platform, THE Physics_Engine SHALL menghentikan pergerakan horizontal Player ke arah Platform tersebut.
3. WHEN Player menyentuh permukaan bawah Platform dari bawah, THE Physics_Engine SHALL memantulkan Player ke bawah.
4. THE Tile_Map SHALL mendefinisikan area tumbukan untuk setiap tile Platform dan Ground.
5. WHILE Player berdiri di atas Platform, THE Player SHALL mengikuti pergerakan Platform apabila Platform tersebut bergerak.

---

### Requirement 3: Sistem Musuh

**User Story:** Sebagai pemain, saya ingin ada musuh yang bergerak di level, agar permainan memiliki tantangan dan saya harus berhati-hati.

#### Acceptance Criteria

1. THE Enemy SHALL bergerak secara horizontal dengan kecepatan 80 piksel per detik.
2. WHEN Enemy mencapai tepi Platform atau bertabrakan dengan dinding, THE Enemy SHALL berbalik arah.
3. WHEN Player mendarat di atas Enemy dari atas (posisi vertikal Player lebih tinggi dari titik tengah Enemy), THE Game_Manager SHALL menghilangkan Enemy dari Level dan memberikan 100 poin kepada Score.
4. WHEN Player mendarat di atas Enemy, THE Player SHALL memantul ke atas dengan kecepatan vertikal 300 piksel per detik.
5. WHEN Player menyentuh sisi samping atau bawah Enemy, THE Game_Manager SHALL mengurangi Health Player sebesar 1.
6. THE Enemy SHALL memiliki animasi berjalan dan mati yang berbeda.
7. IF Enemy jatuh ke luar batas bawah Level, THEN THE Game_Manager SHALL menghilangkan Enemy tersebut dari Level.

---

### Requirement 4: Sistem Koin dan Item Kolektibel

**User Story:** Sebagai pemain, saya ingin mengumpulkan koin yang tersebar di level, agar saya mendapatkan poin dan merasa termotivasi untuk menjelajahi setiap sudut level.

#### Acceptance Criteria

1. WHEN Player menyentuh Coin, THE Game_Manager SHALL menghilangkan Coin dari Level dan menambahkan 50 poin ke Score.
2. THE Game_Manager SHALL melacak total Coin yang dikumpulkan Player sepanjang sesi permainan.
3. WHEN Player mengumpulkan 100 Coin, THE Game_Manager SHALL menambahkan 1 Health kepada Player dan mereset penghitung Coin ke 0.
4. THE Coin SHALL memiliki animasi berputar yang berjalan terus-menerus selama berada di Level.
5. WHEN Player menyentuh Power_Up jenis bintang, THE Game_Manager SHALL memberikan status invincible kepada Player selama 10 detik.
6. WHILE Player memiliki status invincible, THE Player SHALL dapat menghilangkan Enemy hanya dengan menyentuh sisi samping Enemy.

---

### Requirement 5: Sistem Health dan Game Over

**User Story:** Sebagai pemain, saya ingin memiliki nyawa yang terbatas, agar permainan memiliki konsekuensi dan saya terdorong untuk bermain dengan hati-hati.

#### Acceptance Criteria

1. THE Game_Manager SHALL memberikan Player 3 Health pada awal setiap sesi permainan baru.
2. WHEN Health Player berkurang, THE Game_Manager SHALL menampilkan animasi kematian Player dan mereset posisi Player ke Spawn_Point atau Checkpoint terakhir dalam waktu 2 detik.
3. WHEN Health Player mencapai 0, THE Game_Manager SHALL menampilkan layar Game Over.
4. WHEN layar Game Over ditampilkan, THE Game_Manager SHALL memberikan opsi kepada pemain untuk memulai ulang dari Level pertama atau kembali ke Main Menu.
5. IF Player jatuh ke luar batas bawah Level, THEN THE Game_Manager SHALL mengurangi Health Player sebesar 1 tanpa memandang status invincible.
6. THE HUD SHALL menampilkan jumlah Health Player saat ini menggunakan ikon hati di sudut layar.
7. WHILE Player dalam kondisi invincible, THE Player SHALL tidak kehilangan Health akibat tumbukan dengan Enemy.

---

### Requirement 6: Sistem Skor

**User Story:** Sebagai pemain, saya ingin melihat skor saya meningkat saat melakukan aksi positif, agar saya termotivasi untuk bermain lebih baik dan mencapai skor tertinggi.

#### Acceptance Criteria

1. THE Game_Manager SHALL menginisialisasi Score dengan nilai 0 pada awal setiap sesi permainan baru.
2. THE HUD SHALL menampilkan Score saat ini di bagian atas layar dan diperbarui secara real-time setiap kali Score berubah.
3. WHEN Player menyelesaikan Level, THE Game_Manager SHALL menambahkan bonus poin berdasarkan sisa waktu Level kepada Score.
4. THE Game_Manager SHALL menyimpan High Score tertinggi secara lokal menggunakan sistem penyimpanan Godot.
5. WHEN layar Game Over atau layar penyelesaian Level ditampilkan, THE Game_Manager SHALL menampilkan Score akhir dan High Score kepada pemain.

---

### Requirement 7: Layout Level dan Tile Map

**User Story:** Sebagai pemain, saya ingin menjelajahi level yang dirancang dengan baik, agar pengalaman bermain terasa menarik dan bervariasi.

#### Acceptance Criteria

1. THE Tile_Map SHALL mendefinisikan layout setiap Level menggunakan tile berukuran 16x16 piksel.
2. THE Level SHALL memiliki batas kiri, kanan, dan bawah yang mencegah Player keluar dari area permainan secara horizontal, namun membiarkan Player jatuh ke batas bawah untuk memicu pengurangan Health.
3. THE Level SHALL memiliki Goal_Flag di ujung kanan Level yang dapat dijangkau Player.
4. WHEN Player menyentuh Goal_Flag, THE Game_Manager SHALL menandai Level sebagai selesai dan memulai transisi ke Level berikutnya.
5. THE Level SHALL memiliki minimal satu Spawn_Point di awal Level.
6. WHERE Checkpoint tersedia dalam Level, THE Game_Manager SHALL menyimpan posisi Checkpoint sebagai titik respawn Player ketika Player menyentuh Checkpoint tersebut.
7. THE Camera SHALL mengikuti posisi horizontal Player dengan batas kiri kamera tidak melampaui batas kiri Level.

---

### Requirement 8: Sistem Level Progression

**User Story:** Sebagai pemain, saya ingin maju ke level berikutnya setelah menyelesaikan level saat ini, agar permainan terasa memiliki kemajuan dan tujuan yang jelas.

#### Acceptance Criteria

1. THE Game_Manager SHALL mengelola urutan Level yang harus diselesaikan Player secara berurutan.
2. WHEN Player menyelesaikan Level terakhir yang tersedia, THE Game_Manager SHALL menampilkan layar kemenangan (Victory Screen) beserta Score akhir.
3. THE Game_Manager SHALL menyimpan Level terjauh yang pernah dicapai Player secara lokal.
4. WHEN pemain memulai permainan baru dari Main Menu, THE Game_Manager SHALL memberikan opsi untuk melanjutkan dari Level terakhir yang tersimpan atau memulai dari Level pertama.
5. WHEN transisi antar Level terjadi, THE Game_Manager SHALL menampilkan animasi transisi layar selama minimal 0,5 detik sebelum Level berikutnya dimuat.

---

### Requirement 9: Antarmuka Pengguna (HUD dan Menu)

**User Story:** Sebagai pemain, saya ingin melihat informasi permainan yang relevan di layar dan dapat mengakses menu dengan mudah, agar saya selalu mengetahui status permainan saya.

#### Acceptance Criteria

1. THE HUD SHALL menampilkan Score, jumlah Health, jumlah Coin yang terkumpul, dan nomor Level saat ini secara bersamaan selama permainan berlangsung.
2. THE Game_Manager SHALL menyediakan Main Menu dengan opsi New Game, Continue, dan Quit.
3. WHEN tombol pause ditekan selama permainan berlangsung, THE Game_Manager SHALL menghentikan sementara semua proses permainan dan menampilkan Pause Menu.
4. THE Pause Menu SHALL menyediakan opsi Resume, Restart Level, dan Kembali ke Main Menu.
5. WHEN opsi Restart Level dipilih dari Pause Menu, THE Game_Manager SHALL mereset Level saat ini beserta posisi Player, musuh, dan item ke kondisi awal Level.

---

### Requirement 10: Audio dan Visual Feedback

**User Story:** Sebagai pemain, saya ingin mendapatkan umpan balik audio dan visual saat melakukan aksi, agar permainan terasa hidup dan responsif.

#### Acceptance Criteria

1. WHEN Player melompat, THE Player SHALL memainkan efek suara lompat.
2. WHEN Player mengumpulkan Coin, THE Game_Manager SHALL memainkan efek suara koin.
3. WHEN Player menghilangkan Enemy, THE Game_Manager SHALL memainkan efek suara musuh mati.
4. WHEN Player kehilangan Health, THE Player SHALL memainkan efek suara terluka dan menampilkan animasi kedip selama 2 detik sebagai tanda invincibility sementara.
5. THE Level SHALL memainkan musik latar secara berulang selama Level berlangsung.
6. WHEN Player menyentuh Goal_Flag, THE Game_Manager SHALL menghentikan musik latar Level dan memainkan efek suara kemenangan Level.
7. THE Game_Manager SHALL menyediakan pengaturan volume untuk musik dan efek suara yang disimpan secara lokal.
