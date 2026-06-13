Nama  : Muhammad Yunus 

NIM   : 11231066

Tugas : Praktikum Docker Compose

# Tujuan
Menjalankan satu container Docker relatif mudah karena hanya memerlukan satu perintah. Namun, aplikasi modern umumnya terdiri dari beberapa container seperti frontend, backend, database, dan cache yang saling bergantung. Jika setiap container dijalankan secara terpisah, pengguna harus mengelola konfigurasi jaringan, port, volume, dan urutan startup secara manual sehingga menjadi rumit. Docker Compose hadir untuk menyederhanakan proses tersebut dengan menggabungkan seluruh konfigurasi ke dalam satu file dan menjalankan semua container secara bersamaan menggunakan satu perintah. Docker compose menggunakan format file YAML.

# Instruksi Umum
Menurut dokumentasi docker [1], ada beberapa perintah utama docker compose sebagai berikut.

| Instruksi                                             | Deskripsi |
| ----------------                                      | --------- |
|  `docker compose up`                                        | Menjalankan semua layanan yang ada di file compose.yaml. Kalau ingin menjalankan di background tambahkan -d di belakangnya `docker compose up -d`|
| `docker compose down`                                      | Menghentikan dan menghapus semua container yang dibuat oleh Compose.|
| `docker compose logs`                     | Memantau output dari kontainer yang sedang berjalan dan mendebug masalah |
| `docker compose ps`                          | Menampilkan daftar container dan statusnya. |        

Disisi lain, dari dokumentasi docker [2], terdapat subcommand lainnya yaitu `docker compose create`,`docker compose kill`, `docker compose port`, dan lain sebagainya.

# Praktik Instruksi
## Install Docker Compose

![Cek docker compose terinstall](screenshot/cek-install-compose.png)

Karena disini saya menggunakan Docker Desktop di Windows maka docker compose sudah otomatis terinstall juga. gunakan perintah `docker compose version`.

## Services Top level Element
![Services Top Level](screenshot/service-top-level-element.png)
Penjelasan Praktik Docker Compose – Service Top Level Element
Pada praktik ini, dibuat sebuah file docker-compose.yaml yang menggunakan services sebagai top-level element atau elemen utama. Di dalam blok services tersebut, didefinisikan dua buah service yaitu mysql dan nginx, yang masing-masing dikonfigurasi menggunakan properti container_name dengan nilai mysql-ku dan nginx-ku. Hal ini menunjukkan bahwa services merupakan bagian inti dari Docker Compose yang berfungsi sebagai tempat mendeklarasikan seluruh container yang akan dijalankan dalam satu proyek.

Dengan struktur konfigurasi tersebut, ketika perintah docker compose up dijalankan, Docker Compose akan secara otomatis membuat dan menjalankan kedua container sekaligus tanpa perlu mengeksekusi perintah docker run secara manual satu per satu. Pendekatan ini membuktikan keunggulan Docker Compose dalam mengelola multi-container, di mana seluruh konfigurasi cukup ditulis sekali dalam satu file YAML dan dapat dijalankan dengan satu perintah saja.


## Image Element
![Image Element](screenshot/image-element.png)
Pada praktik ini, dibuat tiga service Nginx dalam file docker-compose.yaml untuk mendemonstrasikan tiga cara berbeda dalam mendefinisikan properti image. Service nginx-1 menggunakan nginx:alpine yang berarti image Nginx dengan tag alpine (versi ringan berbasis Alpine Linux). Service nginx-2 menggunakan nginx tanpa tag, sehingga Docker secara otomatis menggunakan tag latest sebagai nilai default. Sementara service nginx-3 menggunakan format digest nginx@sha256:... yang merujuk pada versi image secara spesifik dan unik berdasarkan hash-nya, sehingga memastikan image yang digunakan selalu sama meskipun tag berubah.

Hasil eksekusi perintah docker compose up -d di terminal menunjukkan bahwa ketiga container berhasil berjalan, yaitu nginx-ku1, nginx-ku2, dan nginx-ku3, masing-masing dengan status Started dalam waktu 1.9 detik. Hal ini dikonfirmasi oleh perintah docker compose ps yang menampilkan ketiga container dalam status Up selama kurang lebih 41 detik dan berjalan pada port 80/tcp. Praktik ini membuktikan bahwa Docker Compose mendukung berbagai format penulisan image, mulai dari tag nama, tag versi, hingga digest SHA256.

## Build Element : Single Dockerfile
![ADD](screenshot/build-element-single.png)
Pada praktik ini, file docker-compose.yaml dikonfigurasi menggunakan properti build sebagai pengganti image yang sebelumnya dikomentari. Nilai build: . berarti Docker Compose diperintahkan untuk membangun (build) image secara langsung dari Dockerfile yang berada di direktori yang sama (ditandai dengan tanda titik .). Hal ini terlihat pula dari munculnya file Dockerfile pada panel Explorer di sebelah kiri, yang menjadi sumber instruksi pembangunan image tersebut.

## Build Element : Multiple Dockerfile
![multiple dockerfile](screenshot/build-element-multiple-dockerfile.png)
Pada praktik ini, konfigurasi docker-compose.yaml dikembangkan menjadi dua service sekaligus, yaitu nginx-1 dan nodejs, di mana masing-masing service menggunakan properti build yang mengarah ke Dockerfile yang berbeda. Service nginx-1 menggunakan build: ./docker/nginx yang merujuk ke Dockerfile di dalam folder docker/nginx, sedangkan service nodejs menggunakan build: ./docker/nodejs yang merujuk ke Dockerfile di dalam folder docker/nodejs. Struktur folder ini terlihat jelas pada panel Explorer yang menampilkan dua subfolder terpisah di dalam direktori docker, masing-masing memiliki Dockerfile-nya sendiri.


## Build Element : Custom Dockerfile Name
![custom dockerfile name](screenshot/build-element-custon-dockerfile-name.png)
Pada praktik ini, konfigurasi docker-compose.staging.yaml mendemonstrasikan cara menggunakan custom nama Dockerfile dengan memanfaatkan dua sub-properti di dalam build, yaitu context dan dockerfile. Properti context menentukan direktori sumber build (misalnya ./docker/nginx dan ./docker/nodejs), sedangkan properti dockerfile digunakan untuk menentukan nama file Dockerfile secara spesifik, dalam hal ini Dockerfile.staging. Hal ini memungkinkan satu direktori memiliki beberapa Dockerfile dengan nama berbeda seperti Dockerfile.prod dan Dockerfile.staging sesuai kebutuhan environment, sebagaimana terlihat pada panel Explorer yang menampilkan kedua file tersebut di masing-masing folder.

Perintah yang dijalankan pun berbeda dari sebelumnya, yaitu docker compose -f docker-compose.staging.yaml up -d --build --force-recreate, di mana flag -f digunakan untuk menentukan file compose yang spesifik, --build memaksa Docker untuk melakukan build ulang image, dan --force-recreate memaksa container dibuat ulang meskipun tidak ada perubahan. Hasilnya, kedua container node-ku dan nginx-ku1 berhasil Started dalam 2.5 detik, dan perintah docker compose -f docker-compose.staging.yaml ps mengonfirmasi keduanya berjalan dengan status Up pada port 80/tcp dan 3000/tcp. Praktik ini membuktikan bahwa Docker Compose mendukung pengelolaan konfigurasi multi-environment seperti staging dan production dalam satu proyek dengan Dockerfile yang berbeda-beda.

## Build Element : Args
![Args](screenshot/build-elements-args1.png)
![Args](screenshot/build-elements-args2.png)
Pada praktik ini, konfigurasi docker-compose.staging.yaml ditambahkan properti args di dalam blok build pada service nginx-1. Properti args digunakan untuk mengirimkan build argument ke dalam Dockerfile saat proses build berlangsung, dalam hal ini VERSION=1.1.1. Pada gambar kedua, terlihat isi Dockerfile.staging milik nginx yang mendefinisikan ARG VERSION=0.0.0 sebagai nilai default, kemudian menjalankan perintah RUN echo "${VERSION}" > version.txt untuk menyimpan nilai versi tersebut ke dalam file version.txt di dalam container. Artinya, nilai VERSION yang dikirim dari docker-compose.staging.yaml akan menimpa nilai default 0.0.0 yang ada di Dockerfile.

Untuk memverifikasi hasilnya, dijalankan perintah docker compose -f docker-compose.staging.yaml exec -it nginx-1 /bin/sh untuk masuk ke dalam shell container. Setelah masuk, perintah ls menampilkan daftar isi direktori root container dan terlihat file version.txt berhasil dibuat. Kemudian perintah cat version.txt mengonfirmasi bahwa isi file tersebut adalah 1.1.1, yang berarti nilai args dari Docker Compose berhasil diteruskan ke Dockerfile dan menggantikan nilai default saat proses build. 


## Ports
![Ports](screenshot/ports-1.png)
![Ports](screenshot/ports-2.png)
Pada praktik ini, konfigurasi docker-compose.staging.yaml ditambahkan properti ports pada kedua service untuk memetakan (mapping) port container ke port host. Service nginx-1 dikonfigurasi dengan 8000:80, artinya port 80 di dalam container Nginx dipetakan ke port 8000 pada komputer host. Sedangkan service nodejs dikonfigurasi dengan 3000:3000, artinya port 3000 di dalam container Node.js dipetakan langsung ke port 3000 pada host. Format penulisan ports menggunakan pola HOST_PORT:CONTAINER_PORT, sehingga akses dari luar container dilakukan melalui port host yang telah ditentukan.

Hasil eksekusi docker compose ps mengonfirmasi bahwa kedua container berjalan dengan port mapping yang benar, yaitu nginx-ku1 terbind pada 0.0.0.0:8000->80/tcp dan node-ku terbind pada 0.0.0.0:3000->3000/tcp. Hal ini dibuktikan lebih lanjut pada gambar pertama yang menampilkan dua tab browser secara bersamaan — localhost:8000 menampilkan halaman "halo from dockerfile" dari Nginx, dan localhost:3000 menampilkan "Hello World!" dari aplikasi Node.js.


## Environment Variables
![Env](Screenshot/environment.png)
Pada praktik ini, konfigurasi docker-compose.staging.yaml ditambahkan properti environment pada service nginx-1 untuk mendefinisikan variabel lingkungan (environment variables) yang akan tersedia di dalam container saat berjalan. Dua variabel yang didefinisikan adalah SPEED=90 dan RATE_LIMIT=true. Berbeda dengan args yang hanya tersedia saat proses build berlangsung, properti environment bersifat persisten dan dapat diakses oleh aplikasi yang berjalan di dalam container kapan saja selama container aktif.

Untuk memverifikasi hasilnya, dijalankan perintah docker compose -f docker-compose.staging.yaml exec -it nginx-1 /bin/sh untuk masuk ke dalam shell container. Output yang tampil di terminal menunjukkan seluruh environment variables yang aktif di dalam container, dan terlihat bahwa SPEED=90 serta RATE_LIMIT=true berhasil terdaftar di antara variabel bawaan Nginx lainnya seperti NGINX_VERSION=1.31.1 dan NJS_VERSION=0.9.9.

## Depend-on
![Depend-on](screenshot/depend-on.png)
Pada praktik ini, file docker-compose.yaml dikonfigurasi dengan dua service yaitu nginx dan mysql, di mana service nginx ditambahkan properti depends_on yang berisi mysql. Properti depends_on berfungsi untuk mengatur urutan eksekusi container, sehingga Docker Compose akan memastikan container mysql dijalankan terlebih dahulu sebelum container nginx dimulai. Service mysql sendiri dikonfigurasi menggunakan image mysql:8.0 dan menyertakan environment variable MYSQL_ROOT_PASSWORD=root sebagai konfigurasi wajib untuk menjalankan MySQL.

Hasil eksekusi docker compose up -d di terminal membuktikan urutan yang benar, yaitu image mysql:8.0 di-Pull terlebih dahulu dalam 34.8 detik, kemudian network dibuat, lalu container mysql-ku di-Started dalam 2.4 detik, dan barulah container nginx-ku di-Started dalam 1.2 detik setelahnya. Perintah docker compose ps mengonfirmasi kedua container berjalan dengan status Up, di mana mysql-ku terbuka pada port 3306/tcp dan 33060/tcp, sementara nginx-ku berjalan pada port 80/tcp. Terakhir, perintah docker compose down menghentikan dan menghapus seluruh container serta network secara berurutan.


## Restart Element: on-failure
![on-failure](screenshot/restart-on-failure.png)
Pada praktik ini, ditambahkan service baru bernama test-onfailure pada docker-compose.yaml untuk mendemonstrasikan perilaku properti restart: on-failure. Service ini menggunakan image alpine dan dikonfigurasi dengan properti command yang menjalankan perintah sleep 10 lalu exit 1, di mana exit 1 merupakan simulasi kegagalan (error) yang disengaja. Dengan restart: on-failure, Docker Compose akan secara otomatis me-restart container setiap kali container berhenti dengan kode error (exit code bukan 0), namun tidak akan me-restart jika container berhenti secara normal.

Hasil di terminal membuktikan perilaku tersebut, di mana perintah docker ps yang dijalankan beberapa kali menunjukkan container test-onfailure terus berjalan dengan waktu Up yang terus bertambah (2 detik, 4 detik, 5 detik), menandakan container berulang kali di-restart secara otomatis setelah gagal. Untuk mengecek jumlah restart yang terjadi, dijalankan perintah docker inspect test-onfailure | sls RestartCount (menggunakan sls karena environment Windows PowerShell tidak mengenal perintah grep), dan hasilnya menunjukkan RestartCount: 15, artinya container telah di-restart sebanyak 15 kali. 

## Restart Element: always
![always](screenshot/restart-always.png)
Pada praktik ini, ditambahkan service nginx baru pada docker-compose.yaml dengan container bernama nginx-test-always, menggunakan image nginx:alpine, port mapping 8000:80, dan dikonfigurasi dengan properti restart: always. Berbeda dengan restart: on-failure yang hanya me-restart container ketika terjadi error, restart: always akan me-restart container dalam kondisi apapun — baik ketika container berhenti karena error, maupun ketika container dihentikan secara manual, bahkan saat Docker daemon atau sistem di-reboot sekalipun. Ini menjadikan restart: always pilihan yang tepat untuk service yang harus selalu aktif seperti web server.

Hasil eksekusi docker compose up -d menunjukkan container nginx-test-always berhasil Started dalam 0.7 detik. Perintah docker compose ps yang dijalankan dua kali dengan jeda waktu mengonfirmasi bahwa kedua container nginx-test-always dan test-onfailure tetap berstatus Up secara konsisten. Terdapat pula pesan peringatan "Found orphan containers ([test-onfailure])" yang muncul karena service test-onfailure dari praktik sebelumnya masih aktif namun tidak lagi terdefinisi dalam file compose yang sedang dijalankan.

## Resource Limitation
![resource limitation](screenshot/resource-limits.png)
Pada praktik ini, konfigurasi docker-compose.yaml pada service nginx ditambahkan properti deploy.resources yang berfungsi untuk membatasi dan mereservasi penggunaan sumber daya (resource) sistem pada container. Di dalam blok resources terdapat dua sub-properti, yaitu limits dan reservations. Bagian limits menetapkan batas maksimum penggunaan CPU sebesar 0.50 (setara 50% dari satu core) dan memori sebesar 20M (20 Megabyte), artinya container tidak akan diizinkan menggunakan sumber daya melebihi batas tersebut. Sedangkan reservations menetapkan jaminan sumber daya minimum yang selalu dialokasikan untuk container, yaitu CPU 0.25 dan memori 10M, sehingga container dijamin mendapatkan setidaknya sumber daya tersebut meskipun host sedang dalam kondisi sibuk.
Untuk memverifikasi konfigurasi tersebut, dijalankan perintah docker inspect nginx-ku yang menampilkan detail konfigurasi container dalam format JSON. Terlihat nilai "Memory": 20971520 yang merupakan hasil konversi dari 20M ke dalam satuan byte (20 × 1024 × 1024 = 20.971.520 bytes).

## Network Top-Level
![network top level](screenshot/network-top-level.png)
Penjelasan Praktik Docker Compose – Network Top Level Element
Pada praktik ini, docker-compose.yaml dikonfigurasi dengan menambahkan networks sebagai top-level element di baris 60-62, yaitu network-ku dengan driver bridge. Network ini kemudian dihubungkan ke dua service sekaligus, yaitu service nginx (baris 45-46) dan service alpine (baris 57-58), keduanya sama-sama terdaftar di network-ku. Service alpine sendiri dikonfigurasi untuk menjalankan perintah index add curl dan tail -f /dev/null agar container tetap aktif, sekaligus menginstal curl yang dibutuhkan untuk pengujian koneksi antar container. Dengan berada dalam satu network yang sama, kedua container dapat saling berkomunikasi menggunakan nama container sebagai hostname.

Hal ini dibuktikan melalui terminal di sebelah kanan, di mana setelah masuk ke dalam container alpine menggunakan docker compose exec alpine /bin/sh, dijalankan perintah curl nginx-ku:80. Hasilnya, container alpine berhasil mengakses container nginx menggunakan nama container nginx-ku sebagai hostname dan menampilkan respons berupa HTML halaman default Nginx ("Welcome to nginx!").


## Volume Top-Level Element
![volume top leve](screenshot/volume-top-level-1.png)
![volume top leve](screenshot/volume-top-level-2.png)
Pada praktik ini, docker-compose.yaml dikonfigurasi dengan menambahkan volumes sebagai top-level element (baris 42-43) dengan nama mysql-dari-compose. Volume tersebut kemudian dipasangkan pada service mysql melalui properti volumes di baris 39-40 dengan format mysql-dari-compose:/var/lib/mysql, yang berarti seluruh data MySQL di dalam container disimpan secara persisten ke volume tersebut. Perintah docker volume ls mengonfirmasi bahwa volume praktikum-docker-compose_mysql-dari-compose berhasil dibuat dan terdaftar di sistem.

Untuk membuktikan persistensi data, dilakukan pengujian dengan masuk ke dalam container MySQL menggunakan docker exec -it mysql-ku mysql -u root -p, kemudian membuat database baru bernama mantap dengan perintah create database mantap. Pada gambar kedua, setelah container di-recreate ulang dan masuk kembali ke MySQL, perintah show databases menampilkan database mantap masih tetap ada bersama database bawaan lainnya seperti information_schema, mysql, performance_schema, dan sys. 

## Existing Volume
![Existing Volume](screenshot/existing-volume.png)
Pada praktik ini, dikonfigurasi penggunaan existing volume atau volume yang sudah dibuat sebelumnya di luar Docker Compose, dengan menambahkan properti external: true pada deklarasi volume di top-level element. Terlihat pada baris 52-55, terdapat dua volume yang didefinisikan yaitu mysql-dari-compose (tanpa external, dibuat otomatis oleh Compose) dan volume-nginx yang ditandai dengan external: true. Properti external: true memberitahu Docker Compose bahwa volume tersebut tidak perlu dibuat otomatis, melainkan menggunakan volume yang sudah ada sebelumnya. Volume volume-nginx ini kemudian dipasangkan pada service nginx-1 di baris 40 dengan path /usr/share/nginx/html, yaitu direktori default konten web Nginx.

Alur praktik ini terlihat jelas pada terminal di sebelah kanan, di mana pertama-tama dijalankan docker volume ls untuk melihat daftar volume yang ada, kemudian dibuat volume baru secara manual menggunakan perintah docker volume create volume-nginx. Setelah volume berhasil dibuat dan terdaftar, barulah docker compose up -d --build --force-recreate dijalankan, menghasilkan container nginx-ku1 dan mysql-ku yang keduanya berhasil Started. Perintah docker compose ps mengonfirmasi nginx-ku1 berjalan pada port 8081:80 dan mysql-ku pada port 3306:3306.

## Bind Mounts
![bind mounts](screenshot/bind-mount-1.png)
![bind mounts](screenshot/bind-mount-2.png)
Pada praktik ini, konfigurasi docker-compose.yaml pada service nginx-1 menggunakan bind mount sebagai pengganti named volume maupun external volume. Terlihat pada baris 39-40, properti volumes diisi dengan ./docker/nginx:/usr/share/nginx/html, yang berarti direktori ./docker/nginx pada komputer host di-mount langsung ke direktori /usr/share/nginx/html di dalam container. Berbeda dengan named volume yang dikelola sepenuhnya oleh Docker, bind mount menghubungkan folder fisik di sistem host secara langsung ke container, sehingga setiap perubahan file di folder host akan langsung tercermin di dalam container tanpa perlu build ulang. Konfigurasi top-level volumes pada baris 52-55 dikomentari karena tidak diperlukan lagi dalam pendekatan bind mount.

Hasil eksekusi docker compose up -d --build --force-recreate menunjukkan container nginx-ku1 berhasil Started dalam 0.9 detik, dan docker compose ps mengonfirmasi container berjalan pada port 8081:80. Hal ini dibuktikan pada gambar pertama yang menampilkan browser mengakses localhost:8081 dan menampilkan konten "halo from dockerfile", yang merupakan isi dari file index.html yang ada di dalam folder ./docker/nginx pada host. 

# Daftar Pustaka
[1] Docker Inc., "How Compose works," Docker Documentation. [Online]. Available: https://docs.docker.com/compose/intro/compose-application-model/. [Accessed: Jun. 12, 2026].
[2] Docker Inc., "docker compose," Docker Documentation. [Online]. Available: https://docs.docker.com/reference/cli/docker/compose/. [Accessed: Jun. 12, 2026].
