# C++ Struct

## Nerede karşılaştım?

C++ hakkında internette araştırma yaparken struct konusuyla karşılaştım.

## Ne öğrendim?

C++ dilinde struct ile farklı veri türlerini tek bir yapı içinde bir araya getirebileceğimi öğrendim.

## Örnek

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Araba {
    string marka;
    int model;
    double fiyat;
};

int main() {
    Araba araba = {"Toyota", 2020, 850000};

    cout << araba.marka << endl;
    cout << araba.model << endl;
    cout << araba.fiyat << endl;

    return 0;
}
```

## Kaynak

[Microsoft Learn - Struct](https://learn.microsoft.com/tr-tr/cpp/cpp/struct-cpp?view=msvc-170)
