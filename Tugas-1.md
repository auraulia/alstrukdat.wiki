# Algoritma Serching
Wiki ini disusun untuk menyelesaikan tugas rangkuman 2 video pada LMS, jadi rangkumannya jadi satu bu, terima kasih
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
Big O Notation digunakan untuk menotasikan seberapa cepat algoritma tersebut berjalan. Big O Notation tidak menampilkan ukuran angka cepat, namun hanya akan menampilkan peningkatan dan perbandingan kecepatan per algoritma search. Big O Notation digunakan supaya kita dapat membandingkan per Algoritma sehingga nantinya kita dapat mengetahui ALgoritma yang lebih cepat sebelum mengambil keputusan. Hal tersebut dilakukan untuk menghemat waktu, lebih efektif, membandingkan waktu yang nantinya agar yang kita kerjakan dapat teroutput dengan baik. Algoritma Searching yang telah dijelaskan sebelumnya, sebenarnya tiap Algoritma memiliki Big O NOtation atau waktu optimal sendiri. Perlu diketahui juga bahwa semakin banyak elemen, Binary Search akan semakin cepat, begitu pula sebaliknya.

## Jenis Big O Notation

Berikut beberapa jenis Big O Notation yang sering digunakan dan diurutkan dari yang paling cepat hingga yang paling lembat.
 
## 1. Linear Time
Linear Time adalah waktu optimal dari Simple Search. Linear Time dapat dilambangkan O(n). Funfact disebut Big O Notation karena terdapat angka O sebelum (n).
## 2. Logarithmic Time
Logarithmic Time atau yang kerap dipanggil Log Time sering dikaitkan dengan  Binary Search. Log Time dilambangkan dengan menggunakan O(n^2)
O(log n). Log pada Algoritma Searching selalu bernilai Log2

## 3. O * Log(n)
Contohnya ada a fast sorting algorithm, seperti quicksort

## 4. Kuadrating O(n^2)
Contohnya a slow sorting algoritm, seperti selection sort

## 5. Factorial
Contohnya a really slow Algorithm, seperti traveling sales person

## Contoh Kasus Penerapan Linear dan Logarithmic Time
Ketika kita ingin membagi kertas origami menjadi 16 bagian. Linear Time akan membaginya satu persatu dari 1 kotak sampai pada kotak terakhir, artinya Linear Time yang diperlukan sama dengan jumlah operasi yang dilakukan, sehingga jika membuat 16 kotak maka linear timenya juga 16. Hal berikut juga sesuai dengan persamaan bahwa Linear Time dinyatakan n yaitu angka dia sendiri. Sedangkan Binary Time langsung mengambil patokan, dia langsung melipat kertas menjadi dua bagian sama besar, selanjutnya melipatnya menjadi 4 bagian, dan seterusnya sampai 16 bagian. Setiap lipatan Logarithmic menghasilkan angka 2, 4, 8, 16. Hal ini juga bisa dinyatakan dengan persamaan Log n = Log2 16 = 4. Jadi Binary Search hanya membutuhkan 4 kali untuk melipat kertas origami, tentunya hal ini menjadi lebih mudah, efektif, dan cepat bukan?

### Untuk mempermudah memahami kecepatan setiap Big O Notation yang telah dijelaskan tadi, maka akan kita bedah satu-satu di bawah ini.
Ketika ingin membuat 16 kotak dari kertas origami tadi, Linear Time membutuhkan waktu 1.6s, hal ini diperoleh dari jumlah operasi dibagi dengan 10 yaitu 1,6 s. Perhitungan ini juga berlaku pada Big O Notation yang lain. Untuk Binary Time diperoleh 0.4s, O * Log n bisa menghasilkan 6.4s, Kuadrating bisa menghasilkan 25.6s, sedangkan factorial menghasilkan 66301 years(the slowest). Seperti yang telah dijelaskan sebelumnya, semakin bertambah elemennya maka Big O Notation juga akan semakin cepat. Misalnya ingin membagi atau melipat kertas menjadi 256 bagian. Maka Linear time akan menghasilkan 25.6s, Bianry Time 0.8s, O * Log n menghasilkan 3.4s, Kuadrating menghasilkan 1.8 jam, sedangkan factorial menghasilkan 8.6 x 10^548 tahun. Hal berikut ini adalah gambaran agar kecepatan Big O Notation dapat dipahami dengan mudah.

## Binary Search dalam Python
Pada Python Binary Search harus disusun dalam array dan berurutan dengan indeks pertama 0, indeks kedua 1, indeks ketiga 2, dan seterusnya. Berikut adalah contoh penerapan Binary Search di Python
```
def binary_seacrh(list,item):
low = 0
high = len(list)-1

while low <= high:
mid = (low + high) // 2
guess = list[mid]
if guess == item:
return mid
if guess > item:
high = mid - 1
else :
low = mid + 1
return None

my_list = [1,3,5,7,9]
print(binary_seacrh(my_list,3))
'''

### Mungkin itu  aja yang bisa dibahas kali ini, kita sudah belajar mulai dari pengertian Algoritma Searching, jenis-jenis Algoritma Searching, dan penerapan dalam kehidupan sehari-hari. Nantikan pembahasan selanjutnya ya! ^^





