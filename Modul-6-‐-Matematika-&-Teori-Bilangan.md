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
  return gcd(b, a % b);
}

int main(){
int a = 15;
int b = 20;
cout <<"FPB" << a << " dan "
         << b << " adalah " << fpb(a, b); 
return 0;
}
```

## KPK
KPK(Kelipatan Persekutuan Terkecil adalah bilangan bulat terkecil yang dapat dibagi habis oleh dua atau lebih bilangan bulat. Dalam kata lain, KPK adalah kelipatan terkecil yang dapat dibagi oleh semua bilangan yang diberikan.
Sintaks yang digunakan dalam mencari KPK adalah sebagai berikut.
`

`