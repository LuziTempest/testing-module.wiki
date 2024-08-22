## Daftar Isi

- [Pengantar Struktur Data](#pengantar-struktur-data)
- [Array](#array)
  - [Tipe Array](#tipe-array)
  - [Deklarasi dan Inisialisasi Array](#deklarasi-dan-inisialisasi-array)
  - [Mengakses Nilai pada Array](#mengakses-nilai-pada-array)
  - [Assign Nilai ke dalam Array](#assign-nilai-ke-dalam-array)
- [Vector](#vector)
- [Stack](#stack)
- [Queue](#queue)
- [Heap](#heap)
- [Set](#set)
- [Map](#map)

## Pengantar Struktur Data

Struktur data merupakan tata cara untuk merepresentasikan dan menyimpan data, sehingga memungkinkan dilakukan operasi terhadap data tersebut dengan efisien. Struktur data merupakan hal yang sangat umum dan wajib untuk dikuasai mengingat banyak sekali kasus dalam kehidupan nyata dapat diselesaikan dengan menggunakan pendekatan struktur data. Sebagai contoh, ketika sedang memesan sebuah makanan di restoran, kita perlu mengantri jika terdapat beberapa orang sebelumnya yang telah terlebih dahulu daatang. Kasus ini merupakan salah satu contoh penerapan data _Queue_ atau **Antrian**. Pendekatan ini dipilih karena suatu alasan, yakni pelanggan yang pertama datang adalah yang pertama juga untuk dilayani atau dikenal dengan konsep _First Come First Serve_.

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

  | Indeks | Value |
  | :----: | :---: |
  |   0    |  10   |
  |   1    |   8   |
  |   2    |   7   |
  |   3    |   2   |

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

## Stack

## Queue

## Heap

## Set

## Map
