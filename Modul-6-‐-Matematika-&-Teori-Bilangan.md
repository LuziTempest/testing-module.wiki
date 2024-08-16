# Matematika dan Teori Bilangan

## Aritmatika Modular

Modulo (% atau _mod_) merupakan operator matematika untuk mendapatkan sisa bagi suatu bilangan terhadap suatu bilangan lainnya. Operasi a _mod_ m biasa dibaca "a modulo m" yang menghasilkan sisa bagi hasil a terhadap m. Sebagai contoh:

- 5 _mod_ 2 = 1
- 10 _mod_ 4 = 2
- 21 _mod_ 7 = 0

Sifat dasar dari operasi modulo:

- (a+b) mod m = ((a mod m)+(b mod m)) mod m
- (a-b) mod m = ((a mod m)-(b mod m)) mod m
- (axb) mod m = ((a mod m)x(b mod m)) mod m
- a<sup>b</sup> _mod_ m = (a _mod_ m)b _mod_ m
- (-a) _mod_ m = (-(a _mod_ m)+m) _mod_ m

## Bilangan Prima

### Definisi Bilangan Prima

Bilangan prima merupakan bilangan bulat **positif** yang tepat **memiliki dua faktor** (pembagi), yakni 1 dan dirinya sendiri. Contoh bilangan prima adalah 2, 3, 5, 7, dst.

Bilangan prima memiliki lawan yakni **bilangan komposit**. Berbalik dengan bilangan prima, bilangan komposit adalah bilangan yang memiliki lebih dari dua faktor. Contoh bilangan komposit adalah 4, 6, 24, 26, dst.

### Uji Keprimaan (_Primality Testing_)

Uji keprimaan merupakan aktivitas untuk mengecek apakah bilangan bulat _N_ adalah bilangan prima. Solusi yang paling sederhana untuk mengecek apakah _N_ merupakan bilangan prima adalah dengan mengecek apakah ada bilangan selain 1 dan _N_ yang dapat habis membagi _N_. Beberapa cara untuk melakukan uji keprimaan antara lain:

1. Melakukan iterasi dari 2 hingga _N_ - 1

   Dengan cara yang pertama ini, dilakukan iterasi dari 2 hinggan _N_ - 1 untuk mengetahui apakah ada angka selain 2 dan _N_ yang habis membagi _N_.

   ```cpp
   bool isPrimeNaive(int n){
       if(n<=1){
           return false;
       }
       for(int i=2; i<n;i++){
           if(n%i==0){
               return false;
           }
       }
       return true;
   }
   ```

   Cara uji yang pertama ini memiliki kompleksitas _O(n)_

2. Memanfaatkan observasi sehingga mengecek dengan iterasi hingga $\sqrt{_N}$

   Terdapat cara yang lebih efektif ketimbang cara dengan kompleksitas _0(N)_ diatas, yakni dengan memanfaatkan observasi bahwa jika _N_ = a $\times$ b, dan a $\leq$ b, maka a $\leq$ $\sqrt{_N}$ dan b $\geq$ $\sqrt{_N}$. Dengan memanfaatkan observasi ini, hanya diperlukan pemeriksaan hingga $\sqrt{_N}$ sehingga kompleksitas waktunya adalah _O($\sqrt{_N}$)_

## FPB
FPB(Faktor Persekutuan Terbesar dari dua bilangan bulat adalah bilangan bulat terbesar yang sama-sama membagi habis kedua bilangan bulat tersebut.
Sintaks yang digunakan dalam mencari FPB adalah sebagai berikut.
```
#include <bits/stdc++.h>

using namespace std;

long long fpb(long long int a, long long int b)
{
  if (b == 0)
    return a;
  return fpb(b, a % b);
}

int main()
{
    int a = 15, b = 20;
    cout << "FPB dari " << a << " dan " 
         << b << " adalah " << fpb(a, b);
    return 0;
}
```

Output
```
FPB dari 15 dan 20 adalah 5
```

## KPK
KPK(Kelipatan Persekutuan Terkecil adalah bilangan bulat terkecil yang dapat dibagi habis oleh dua atau lebih bilangan bulat. Dalam kata lain, KPK adalah kelipatan terkecil yang dapat dibagi oleh semua bilangan yang diberikan.
Sintaks yang digunakan dalam mencari KPK adalah sebagai berikut.
```
#include <bits/stdc++.h>

using namespace std;

int kpk(int a, int b)
{
    int terbesar = max(a, b);
    int terkecil = min(a, b);
    for (int i = terbesar; ; i += terbesar) {
        if (i % terkecil  == 0)
            return i;
    }
}

int main()
{
    int a = 15, b = 20;
    cout << "KPK dari " << a << " dan " 
         << b << " adalah " << kpk(a, b);
    return 0;
}

```

Output
```
KPK dari 15 dan 20 adalah 60
```