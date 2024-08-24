## Daftar Isi

- [Pengantar Struktur Data](#pengantar-struktur-data)
- [Array](#array)
  - [Tipe Array](#tipe-array)
  - [Deklarasi dan Inisialisasi Array](#deklarasi-dan-inisialisasi-array)
  - [Mengakses Nilai pada Array](#mengakses-nilai-pada-array)
  - [Assign Nilai ke dalam Array](#assign-nilai-ke-dalam-array)
- [Vector](#vector)
  - [Deklarasi dan Inisialiasi _Vector_](#deklarasi-dan-inisialiasi-vector)
  - [Operasi pada _Vector_](#operasi-pada-vector)
  - [Aplikasi _Vector_](#aplikasi-vector)
- [Stack](#stack)
  - [Deklarasi dan Inisialiasi _Stack_](#deklarasi-dan-inisialiasi-stack)
  - [Operasi pada _Stack_](#operasi-pada-stack)
  - [Aplikasi _Stack_](#aplikasi-stack)
- [Queue](#queue)
- [Heap](#heap)
- [Set](#set)
- [Map](#map)

## Pengantar Struktur Data

Struktur data merupakan tata cara untuk merepresentasikan dan menyimpan data, sehingga memungkinkan dilakukan operasi terhadap data tersebut dengan efisien. Struktur data merupakan hal yang sangat umum dan wajib untuk dikuasai mengingat banyak sekali kasus dalam kehidupan nyata dapat diselesaikan dengan menggunakan pendekatan struktur data. Sebagai contoh, ketika sedang memesan sebuah makanan di restoran, kita perlu mengantri jika terdapat beberapa orang sebelumnya yang telah terlebih dahulu datang. Kasus ini merupakan salah satu contoh penerapan data _Queue_ atau **Antrian**. Pendekatan ini dipilih karena suatu alasan, yakni pelanggan yang pertama datang adalah yang pertama juga untuk dilayani atau dikenal dengan konsep _First Come First Serve_.

Struktur data memiliki banyak sekali jenis, mulai dari yang sederhana hingga yang sangat kompleks. Pada modul ini, dijelaskan beberapa contoh struktur data sederhana beserta konsepnya, antara lain _array_, _vector_, _stack_, _queue_, _heap_, _set_, dan _map_. Masing-masing struktur data akan dijelaskan lebih rinci pada sub bab berikut.

## Array

### Tipe Array

Secara garis besar, _array_ terbagi menjadi dua jenis yakni:

- Static Array

  Static Array merupakan array yang memorinya dialokasikan pada saat kompilasi dengan ukuran yang tetap, sehingga kita tidak dapat mengubah atau memperbarui ukuran _array_.

- _Dynamic Array_

  _Dynamic Array_ merupakan array yang memorinya dialokasikan pada saat dijalankan namun tidak memiliki ukuran tetap. Dynamic array memungkinkan perubahan ukuran, baik bertambah maupun berkurang, mengikuti banyaknya data yang disimpan. Fitur ini merupakan sebuah keuntungan apabila kita tidak tahu berapa banyak elemen yang akan disimpan ke dalam array.

### Deklarasi dan Inisialisasi Array

- Deklarasi Array

  Deklarasi array merupakan aktivitas untuk membuat dan menyiapkan (deklarasi) suatu variabel yang akan dibuat sebuah array. Berikut adalah salah satu contoh deklarasi array yang paling sederhana.

  ```cpp
  int arr[5];
  ```

  Pada contoh diatas, dilakukan inisialisasi array dengan nama `arr` dengan ukuran `5`, yang berarti array dapat diisi dengan 5 elemen.

- Insialisasi Array

  - Inisialisasi Array dengan Nilai

    ```cpp
    int arr[5] = {1, 2, 3, 4, 5}
    ```

  - Inisialisasi Array dengan Nilai tanpa Ukuran

    ```cpp
    int arr[] = {1, 2, 3, 4, 5}
    ```

  - Inisialisasi Array setelah deklarasi

    ```cpp
    int ARRAY_SIZE = 5;
    int arr[ARRAY_SIZE];
    for (int i = 0; i < ARRAY_SIZE; i++) {
        arr[i] = i;
    }
    ```

  - Inisialisasi Array Parsial

    ```cpp
    int arr[5] = {1, 2};
    ```

  - Inisialisasi Array dengan Seluruh Elemen bernilai 0

    Dengan menggunakan cara ini, seluruh elemen sebanyak ukuran _array_ akan diisi dengan nilai didalam kurung kurawal.

    ```cpp
    int arr[5] = {0};
    ```

  - Inisialisasi menggunakan _class_ `array` yang ada pada C++11

    ```cpp
    #include <iostream>
    #include <array>
    using namespace std;

    int main() {
      int ARRAY_SIZE = 4;
      array<int, ARRAY_SIZE> arr1;
      array<int, 5> arr2;
    }
    ```

### Mengakses Nilai pada Array

Ketika kita mempunyai sebuah array dan ingin mengakses data atau elemen tertentu didalamnya, kita membutuhkan cara tertentu untuk mendapatkan nilainya. Pada array, dikenal istilah **_indeks_** yang merupakan semacam "identifier" untuk masing-masing elemen pada array. Indeks dimulai dari 0. Untuk mendapatkan nilai tertentu dari sebuah _array_ kita perlu mengetahui indeks dari elemen yang ingin diambil.

```cpp
int arr[4] = {10, 8, 7, 2}
```

Apabila kita memiliki _array_ seperti contoh diatas, berarti kaitan indeks - value dari array tersebut adalah:

  <center>

| Indeks | Value |
| :----: | :---: |
|   0    |  10   |
|   1    |   8   |
|   2    |   7   |
|   3    |   2   |

  </center>

Maka untuk mendapatkan nilai 7 pada _array_ diatas dapat dilakukan dengan cara:

```cpp
#include <iostream>
using namespace std;

int main() {
  int arr[4] = {10, 8, 7, 2};
  cout << arr[2];
}
```

### _Assign_ nilai ke dalam Array

Selain mendapatkan nilai di dalam _array_, kita juga dapat mengisi atau mengubah value pada indeks tertentu yang ada di dalam array.

```cpp
 #include <iostream>
 using namespace std;

 int main() {
   int arr[4] = {10, 8, 7, 2};
   cout << "Nilai elemen pada indeks ke 2 sebelum diubah:" << arr[2] << endl;
   arr[2] = 9;
   cout << "Nilai elemen pada indeks ke 2 setelah diubah:" << arr[2] << endl;
 }
```

Output:

```
Nilai elemen pada indeks ke 2 sebelum diubah: 7
Nilai elemen pada indeks ke 2 setelah diubah: 9
```

## Vector

_Vector_ adalah sebuah array dinamis yang dapat menyesuaikan ukurannya sendiri. Tidak seperti array biasa yang ukurannya tetap, vector dapat bertambah atau berkurang ukurannya sesuai dengan elemen yang ditambahkan atau dihapus. Hal ini membuat vector sangat berguna ketika kita membutuhkan struktur data yang fleksibel seperti array di C++.

### Deklarasi dan Inisialiasi _Vector_

Untuk mendeklarasikan dan menginisialisasi vector di C++, kita dapat menggunakan kelas vector dari Standard Template Library (STL).

```cpp
#include <vector>
using namespace std;

int main()
{
   vector<tipe_data> vector_name // tipe_data bisa berupa int, char, string, dll
}
```

Selain itu, kita juga bisa menginisialisasi vector dengan ukuran tertentu atau daftar elemen yang kita inginkan.

```cpp
vector<int> vec1(5); // Vector dengan ukuran 5
vector<int> vec2 = {1, 2, 3, 4, 5}; // Vector diinisialisasi dengan daftar nilai integer {1, 2, 3, 4, 5}
```

### Operasi pada _Vector_

Selanjutnya yang tidak kalah penting adalah bagaimana mengoperasikan data yang disimpan kedalam _vector_. Terdapat beberapa fungsi yang berasosiasi dengan _vector_ untuk mengoperasikan data, antara lain:

- **_Push Back_**

   Fungsi push_back() digunakan untuk menambahkan elemen ke akhir vector. 

   ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int> vec;  // [ ]
        vec.push_back(1); // [1]
        vec.push_back(2); // [1, 2]
    }
   ```

- **_Pop Back_**

   Fungsi pop_back() digunakan untuk menghapus elemen terakhir dari vector.

   ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        vec.pop_back(); // [1]
    }
   ```

- **_Size_**

   Fungsi size() digunakan untuk mengembalikan jumlah elemen di dalam vector.

   ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << "Jumlah Elemen : " << vec.size(); 
    }
   ```

   Output
   ```
   Jumlah Elemen : 2
   ```
- **_Empty_**

   Fungsi empty() digunakan untuk memeriksa apakah vector kosong (size = 0) atau tidak. Jika vector kosong maka fungsi akan mengembalikan nilai true dan false untuk kondisi sebaliknya.
  
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec;
        cout << vec.empty();
    }
  ```

  Output
  ```
  1
  ```

  Output berisi 1 karena vector vec kosong.

- **_Front_**

  Fungsi front() berguna untuk mendapatkan elemen paling depan dari vector.
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << vec.front(); 
    }
  ```
  Output
  ```
  1
  ```
  Output berisi 1 karena data paling depan dari vector (indeks 0) bernilai 1.

- **_Back_**

  Fungsi back() berguna untuk mendapatkan elemen paling akhir dari vector.
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << vec.back(); 
    }
  ```
  Output
  ```
  2
  ```
  Output berisi 2 karena data paling akhir dari vector (indeks terakhir) bernilai 2.

- **_Clear_**

  Fungsi clear() berguna untuk menghapus semua elemen di dalam vector. Pemanggilan fungsi vector ini akan mengakibatkan vector menjadi kosong.

  ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        vec.clear();  // [ ] Vector sekarang kosong
    }
  ```

### Aplikasi _Vector_

Vector sangat fleksibel dan dapat digunakan dalam berbagai aplikasi. Salagh satunya sebagai array dinamis yang bisa digunakan saat kita tidak mengetahui ukuran array yang dibutuhkan pada waktu kompilasi. Untuk informasi lebih lanjut mengenai vector pada C++, dapat dibaca [di sini](https://en.cppreference.com/w/cpp/container/vector).

## Stack

_Stack_ adalah struktur data yang menyimpan data sesuai dengan namanya yakni tumpukan. Informasi terbaru akan disimpan ke posisi paling atas tumpukan. Informasi atau data yang dapat diakses atau dihapus adalah data yang berada pada posisi paling atas tumpukan. Maka daripada itu, _stack_ memiliki konsep yang disebut dengan **_LIFO_** atau **_Last In First Out_**

<div align="center">

![image](https://github.com/user-attachments/assets/72415be2-ae6f-48fe-8b59-e7e6ecda4f8c)

<em>Ilustrasi Struktur Data Stack</em>

</div>

### Deklarasi dan Inisialiasi _Stack_

Untuk melakukan deklarasi dan inisialisasi _Stack_ di C++ cukup mudah dengan memanfaatkan _standard library_ yang ada.

```
  stack<data_types> stack_name
```

Setelah diinisialisasi, stack akan kosong sebelum dilakukan operasi untuk menambah dan menghapus data kedalam stack.

### Operasi pada _Stack_

Selain mengetahui konsep kerja dari _stack_ dan mengetahui cara inisialisasi _stack_, selanjutnya yang tidak kalah penting adalah bagaimana mengoperasikan data yang disimpan kedalam _stack_. Terdapat beberapa fungsi yang berasosiasi dengan _stack_ untuk mengoperasikan data, antara lain:

- _Push_

  _Push_ merupakan operasi yang digunakan untuk memasukkan atau menambahkan elemen baru ke posisi paling atas _stack_. _Push_ membutuhkan satu argumen yangmana merupakan elemen yang akan ditambahkan ke dalam _stack_ dan elemen yang ditambahkan harus memiliki tipe data yang sesuai dengan deklarasi _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;	// []
    s.push(1);		// [1]
    s.push(2);		// [1, 2]
    s.push(3);		// [1, 2, 3]
  }
  ```

- _Pop_

  _Pop_ merupakan operasi yang digunakan untuk menghapus elemen baru dari posisi paling atas _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;	// []
    s.push(1);		// [1]
    s.push(2);		// [1, 2]
    s.push(3);		// [1, 2, 3]
    s.pop();		// [1, 2]
    s.pop();		// [1]
    s.pop();		// []
  }
  ```

- _Top_

  _Top_ merupakan fungsi yang digunakan untuk mendapatkan elemen yang berada di posisi paling atas _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;
    s.push(1);
    s.push(2);
    s.push(3);
    cout << s.top()
  }
  ```

  Output:

  ```
  3
  ```

  Output yang didapat adalah 3 karena 3 merupakan elemen terakhir yang ditambahkan sehingga berada di posisi paling atas _stack_. Kita tidak dapat menggunakan fungsi _top_ apabila kondisi _stack_ kosong, hal ini akan menyebabkan _runtime error_.

- _size_

  _Size_ merupakan fungsi yang digunakan untuk mendapatkan ukuran dari _stack_. Fungsi ini akan mengembalikan `int` yang merupakan jumlah elemen yang berada di dalam _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;
    s.push(1);
    s.push(2);
    s.push(3);
    cout << s.size();
  }
  ```

  Output:

  ```
  3
  ```

- _empty_

  _empty_ adalah fungsi yang digunakan untuk mengecek apakah suatu _stack_ kosong atau tidak. Fungsi ini akan mengembalikan `boolean`, **true** jika _stack_ kosong atau tidak memiliki elemen, **false** jika sebaliknya.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s1, s2;
    s1.push(1);
    s1.push(2);
    cout << "isEmpty Stack 1 : " << s1.empty() << endl;
    cout << "isEmpty Stack 2 : " << s2.empty() << endl;
  }
  ```

  Output:

  ```
  isEmpty Stack 1 : 0
  isEmpty Stack 2 : 1
  ```

### Aplikasi _Stack_

- Fungsi rekursif

  Eksekusi fungsi rekursif dapat dilakukan menggunakan _stack_. Pemanggilan fungsi rekursif yang menambah kedalaman berarti melakukan _push_ pada _stack_ eksekusi fungsi. Fungsi yang akan dieksekusi adalah fungsi yang berada di posisi paling atas _stack_. Ketika fungsi paling atas selesai dieksekusi, dilakukan _pop_ dan eksekusi dilanjutkan ke fungsi yang ada di tumpukan paling atas selanjutnya. Fungsi akan benar-benar selesai jika _stack_ sudah kosong dan tidak ada lagi fungsi yang dieksekusi. Apabila terjadi pemanggilan fungsi rekursif yang terlalu dalam, hal ini dapat menimbulkan masalah yang kerap kali dikenal sebagai **_stack overflow_**.

- Notasi _postfix_

  _Stack_ dapat digunakan untuk kalkulator ekspresi matematika, khususnya dalam notasi _postfix_. Notasi _postfix_ adalah notasi penulisan ekspresi matematika dengan urutan _operand_, _operand_, _operator_. Notasi ini digunakan oleh komputer karena komputer tidak dapat membedakan operator dan tanda kurung dengan mudah, sehingga akan sulit untuk dilakukan prioritas perhitungan. Dengan notasi ini komputer akan sangat mudah memproses ekspresi dari kiri ke kanan, meski ekspresi dinyatakan tanpa tanda kurung.

  Sebagai contoh, berikut adalah notasi _postfix_:

  ```
  1 2 3 + - 4 x yang berarti (1 - (2 + 3)) x 4
  ```

  Mekanisme pembacaan ekspresi _postfix_ dengan menggunakan _stack_ dijelaskan pada langkah-langkah berikut:

  1. Jika ditemukan _operand_, _push_ ke dalam stack
  2. Jika ditemukan _operator_, _pop_ dua kali untuk mendapatkan dua _operand_ teratas kemudian kalkulasikan kedua _operand_ dengan _operator_, dan _push_ hasilnya ke dalam _stack_

  Pada contoh `1 2 3 + - 4 x`, didapatkan hasil pembacaan ekspresi sebagai berikut:

  | STACK     |    EKSPRESI     |          OPERASI          |  KALKULASI   |
  | :-------- | :-------------: | :-----------------------: | :----------: |
  | []        |  Initial State  |                           |              |
  | [1]       | [1] 2 3 + - 4 x |           PUSH            |
  | [1, 2]    | 1 [2] 3 + - 4 x |           PUSH            |
  | [1, 2, 3] | 1 2 [3] + - 4 x |           PUSH            |
  | [1, 2]    | 1 2 3 [+] - 4 x |            POP            |              |
  | [1]       | 1 2 3 [+] - 4 x |            POP            |  2 + 3 = 5   |
  | [1, 5]    | 1 2 3 [+] - 4 x | PUSH 5 (Hasil Kalkulasi)  |
  | [1]       | 1 2 3 + [-] 4 x |            POP            |
  | []        | 1 2 3 + [-] 4 x |            POP            |  1 - 5 = -4  |
  | [-4]      | 1 2 3 + [-] 4 x | PUSH -4 (Hasil Kalkulasi) |
  | [-4, 4]   | 1 2 3 + - [4] x |           PUSH            |
  | [-4]      | 1 2 3 + - 4 [x] |            POP            |
  | []        | 1 2 3 + - 4 [x] |            POP            | -4 x 4 = -16 |
  | [-16]     |   Final State   |  PUSH -16 (HASIL AKHIR)   |

## Queue

## Heap

## Set

## Map
