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