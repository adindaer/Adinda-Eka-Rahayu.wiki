# Simple Search & Binary Search
**Simple search** adalah jenis pencarian yang dilakukan dengan menggunakan kata kunci atau frase untuk menemukan informasi di dalam sebuah basis data, dokumen, atau di internet. Sedangkan **Binary Search** merupakan sebuah teknik pencarian data dengancara berulang kali membagi separuh dari jumlah data yang dicari hingga memperkecil lokasi pencarian menjadi satu data dengan syarat data tersebut harus terurut. Ketika elemen yang dicari terdapat pada list maka binary search akan mengembalikan posisi nilai tersebut, namun bila elemen yang dicari tidak ditemukan maka binary search akan mengembalikan nilai **null**.

Secara umum, jika kita menggunakan simple search, maka akan dibutuhkan **n** pengecekan untuk kondisi terburuknya. Sedangkan pada binary search, untuk mencari elemen dari sejumlah **n** hanya dibutuhkan **log2 n** untuk kondisi terburuknya. Contoh: Kita memiliki sebanyak 8 elemen dan ingin melakukan pencarian dengan menggunakan binary search. Maka, jumlah pencarian terburuknya adalah **log2 8 = 3** karena 2^3 = 8. Dengan kata lain, untuk mencari elemen dari 8 elemen hanya dibutuhkan pengecekan sebanyak 3 kali untuk kondisi terburuknya.

### Implementasi Binary Search
![image](https://github.com/adindaer/Adinda-Eka-Rahayu/assets/162329825/368fffdc-d720-45b5-a67a-8beb8e023220)

Note: Pada code di atas akan memunculkan letak index pada angka yang kita cari di dalam list. Selain angka yang ada di dalam list, hasil code akan memunculkan nilai **None**.


# Running Time & Big O Notation
Running time adalah istilah yang sering digunakan dalam analisis algoritma dan ilmu komputer secara umum. Ini mengacu pada jumlah waktu yang diperlukan oleh sebuah program komputer atau algoritma untuk menyelesaikan tugas tertentu. Analisis running time penting untuk mengevaluasi kinerja algoritma dalam berbagai situasi. Algoritma yang memiliki running time lebih cepat dianggap lebih efisien daripada yang memerlukan waktu lebih lama untuk menyelesaikan tugas yang sama. Evaluasi running time juga membantu dalam pemilihan algoritma yang tepat untuk diterapkan dalam situasi tertentu, terutama ketika menangani masalah dengan skala data yang besar.

Big O Notation adalah notasi khusus yang bisa kita gunakan untuk mendeskripsikan seberapa cepat suatu algoritma. Big O Notation sangat berguna dalam membandingkan kinerja relatif dari algoritma yang berbeda dan dalam memprediksi bagaimana kinerja algoritma akan berubah dengan meningkatnya ukuran masukan. Hal ini membantu dalam pemilihan algoritma yang paling sesuai untuk digunakan dalam suatu konteks tertentu. Contoh: Terdapat list yang dimisalkan sebagai **n**, lalu simple search butuh untuk melakukan pengecekan untuk setiap elemennya. Untuk itu dibutuhkan sejumlah n operations, segingga penulisan Big O Notation-nya adalah **O(n)**. Untuk itu, untuk menotasikan Big O Notation Binary search adalah **O(log n)**.

Urutan Big O Notation dari yang tercepat hingga yang terlambat yang paling umum dijumpai (Penulisan Big O Notation: big o(nunber of operation)):
* O(log n) => bisa disebut dengan Log time. Contoh logaritma: binary search
* O(n) => bisa disebut dengan Linear time. Contoh logaritma: simple search
* O(n * log n) => Contoh algoritma: quicksort
* O(n^2) => Contoh algoritma: selection sort
* O(n!) => Contoh kasus: the traveling sales person problem 

Kesimpulan:
* Kecepatan algoritma tidak diukur dengan satuan detik, melainkan diukur berdasarkan pertumbuhan dari jumlah operasinya.
* Di sini topik bahasannya adalah mencari tahu seberapa cepat peningkatan run time dari suatu algoritma seiring bertambahnya jumlah input
* Run time dari algoritma diekspresikan dengan Big O Notation
* O(log n) lebih cepat dibandingkan O(n). Perbedaan kecepatan ini akan semakin signifikan seiring bertambahnya jumlah n.