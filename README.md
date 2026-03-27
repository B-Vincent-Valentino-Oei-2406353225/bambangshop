# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [x] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [x] Commit: `Create Subscriber model struct.`
    -   [x] Commit: `Create Notification model struct.`
    -   [x] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [x] Commit: `Implement add function in Subscriber repository.`
    -   [x] Commit: `Implement list_all function in Subscriber repository.`
    -   [x] Commit: `Implement delete function in Subscriber repository.`
    -   [x] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [x] Commit: `Create Notification service struct skeleton.`
    -   [x] Commit: `Implement subscribe function in Notification service.`
    -   [x] Commit: `Implement subscribe function in Notification controller.`
    -   [x] Commit: `Implement unsubscribe function in Notification service.`
    -   [x] Commit: `Implement unsubscribe function in Notification controller.`
    -   [x] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [x] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [x] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [x] Commit: `Implement publish function in Program service and Program controller.`
    -   [x] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [x] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. Dalam kasus ini secara spesifik, karena kita hanya memiliki satu jenis subscriber (via HTTP Request), kita bisa menggunakan satu struct saja untuk menyimpan data subscriber, menggunakan trait terasa berlebihan. Namun, jika kita memiliki beberapa jenis subscriber berbeda, maka lebih baik bagi kita untuk menggunakan trait sehingga dapat memanfaatkan polymorphism.

2. Untuk prototyping sederhana, mungkin Vec sudah cukup, namun secara realistis, kita memerlukan sebuah data structure seperti map untuk dapat mengakses, memutasi (add, remove, update) dalam O(log N) dibandingkan Vec yang O(N) untuk setiap operasi, karena kita mengakses dan mengubah data dengan id, bukan index di array, walaupun kita menggunakan index, sebenarnya remove tetap bekerja worst case O(N). Sehingga sebaiknya kita menggunakan map.

3. Ya, kita masih perlu DashMap. Singleton design pattern hanya membatasi jumlah instance dari struct tertentu, namun tidak membatasi akses ke instance tersebut. Dengan menggunakan DashMap, kita dapat memastikan bahwa akses ke data tidak mengalami race condition, karena DashMap sudah dirancang untuk concurrent access. Tanpa DashMap, kita harus mengimplementasikan mekanisme locking sendiri untuk memastikan thread safety, yang bisa menjadi kompleks dan rentan terhadap kesalahan.


#### Reflection Publisher-2
1. Untuk menerapkan Single Responsibility Principle. Dengan memisahkan Service dan Repository, kita dapat memastikan bahwa setiap komponen memiliki tanggung jawab yang jelas dan terpisah. Repository bertanggung jawab untuk mengelola akses ke data, sedangkan Service bertanggung jawab untuk mengelola logika bisnis. Membuat kode lebih rapi dan mudah dimaintain.

2. Jika hanya menggunakan Model, maka model tidak lagi bertanggung jawab hanya untuk representasi data, namun juga harus mengurus akses data dan bahkan logika bisnis. Hal ini akan membuat model menjadi sangat kompleks dan sulit untuk dikelola, karena harus menangani banyak tanggung jawab sekaligus. Interaksi antara model Program, Subscriber, dan Notification akan menjadi rumit karena setiap model harus mengetahui detail implementasi dari yang lain, sehingga meningkatkan coupling dan mengurangi modularitas.

3. Postman sangat membantu dalam menguji endpoint REST API yang kita buat. Dengan Postman, kita dapat dengan mudah mengirim berbagai jenis HTTP request (GET, POST, PUT, DELETE) dan melihat respons yang diberikan oleh server. Untuk fitur diluar fitur diatas, saya belum mengeksplorasi lebih jauh.


#### Reflection Publisher-3
1. Dalam kasus ini, kita menggunakan Push model, dimana publisher secara aktif mengirimkan notifikasi ke subscriber setiap kali ada perubahan. Subscriber tidak perlu secara aktif melakukan pooling, melainkan hanya menerima notifikasi yang dikirim oleh publisher.

2. Jika kita menggunakan Pull model, maka subscriber harus secara aktif melakukan pooling ke publisher untuk memeriksa apakah ada perubahan atau notifikasi baru. Keuntungan dari Pull model adalah bahwa subscriber memiliki kontrol penuh atas kapan mereka ingin menerima notifikasi, sehingga dapat mengurangi beban pada publisher jika ada banyak subscriber. Namun, kerugiannya adalah bahwa ini dapat menyebabkan latensi yang lebih tinggi dalam menerima notifikasi, karena subscriber mungkin tidak segera mengetahui perubahan yang terjadi di publisher. Selain itu, Pull model dapat menyebabkan beban tambahan pada publisher karena harus menangani banyak permintaan pooling dari subscriber, terutama jika ada banyak subscriber yang melakukan pooling secara bersamaan.

3. Jika kita tidak menggunakan multi-threading dalam proses notifikasi, maka setiap kali publisher mengirimkan notifikasi ke subscriber, proses tersebut akan berjalan secara sinkron. Ini berarti bahwa publisher harus menunggu hingga semua notifikasi dikirim dan diterima oleh subscriber sebelum dapat melanjutkan dengan operasi lainnya. Akibatnya, jika ada banyak subscriber atau jika proses pengiriman notifikasi memakan waktu lama (misalnya karena jaringan lambat), maka publisher akan mengalami penundaan yang signifikan dalam menjalankan operasi lainnya, yang dapat mengurangi performa dan responsivitas aplikasi secara keseluruhan.
