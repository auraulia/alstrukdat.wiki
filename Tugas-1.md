# Algoritma Serching
## Pengertian Algoritma
Algoritma adalah sekumpulan instruksi untuk menyelesaikan tugas. Algoritma juga bisa disebut sebagai langkah-langkah untuk mengerjakan sesuatu

Pada pembahasan kali ini, akan dibahas tentang Algoritma Searching mulai dari Binary Search dan algoritma-algoritma lain yang berkaitan atau sejenis Penasaran ada berapa jenis dari Algoritma Searching? Bagaimana penggunaanya? Yuk kepoin dan pahami penjelasannya beikut ini!

## Contoh Penerapan dalam kehidupan sehari-hari
Sebenarnya Algoritma dari Binary Search sering kita jumpai di kehidupan sehari-hari, namun kita tidak menyadarinya. Contoh ketika kamu mencari kata-kata dari kamus terjemahan bahasa inggris, pastinya kamu langsung mencari kata kunci dari huruf awal yang ingin kamu cari bukan? Hal tersebut adalah salah satu contoh sederhana Binary Search dalam kehidupan sehari-hari.

## Jenis Algoritma Searching
1. Simple Search
Simple Searching dapat diartikan sebagai kasus pencarian sederhana, dimana pada Algoritma Searching ini, pencarian dilakukan dengan cara yang mudah dan dan dasar. Contoh kasus ketika bermain tebak-tebak an angka bersama teman kamu. Misalnya kamu memikirkan angka 1-100, maka teman kamu akan menebak 100 kali secara berurutan. Artinya teman kamu harus menebak selama 100 kali tanpa ada angka yang terlewatkan satupun.

2. Binary Search
Binary Search adalah salah satu cara yang lebih baik daripada menggunakan Simple Search, karena pada Binary Search menggunakan patokan atau titik tengah dan otomatis akan mengeliminasi separuhnya. Contoh pada kasus yang sama ketika kamu dan temanmu bermain tebak-tebak an. Kamu memikirkan angka 55, maka temanmu dapat menebak mulai dari angka 50, ketika kamu mengatakan "too low" dimana artinya dari angka kurang dari 50 sudah tidak termasuk kategori tebakan sehingga 0-50 dapat dieliminasi sehingga fokus kita hanya lebih dari 50. Selanjutnya temanmu menebak angka 75, lalu kamu mengatakan "too high", dimana pastinya akan lebih jelas bahwa angka akan berada pada range 50-75. Hal tersebut dilakukan sampai menemukan angka yang tepat. Setidaknya dengan menggunakan Binary Search, kamu dapat menghemat waktu untuk melakukan pencarian dengan menggunakan metode patokan/pertengahan. Namun perlu diketahui bahwa Binary Search hanya akan bekerja pada list yang sudah terurut

## Big O Notation
Big O NOtation digunakan untuk menotasikan seberapa cepat algoritma tersebut berjalan. Big O Notation tidak menampilkan ukuran angka cepat, namun hanya akan menampilkan peningkatan dan perbandingan kecepatan per algoritma search. Big O Notation digunakan supaya kita dapat membandingkan per Algoritma sehingga nantinya kita dapat mengetahui ALgoritma yang lebih cepat sebelum mengambil keputusan. Hal tersebut dilakukan untuk menghemat waktu, lebih efektif, membandingkan waktu yang nantinya agar yang kita kerjakan dapat teroutput dengan baik. Algoritma Searching yang telah dijelaskan sebelumnya, sebenarnya tiap Algoritma memiliki Big O NOtation atau waktu optimal sendiri. Perlu diketahui juga bahwa semakin banyak elemen, Binary Search akan semakin cepat, begitu pula sebaliknya.
 
### 1. Linear Time
Linear Time adalah waktu optimal dari Simple Search. Linear Time dapat dilambangkan O(n). Funfact disebut Big O Notation karena terdapat angka O sebelum (n).
2. Logarithmic Time
Logarithmic Time atau yang kerap dipanggil Log Time sering dikaitkan dengan  Binary Search. Log Time dilambangkan dengan menggunakan O(n^2)
O(log n) 



