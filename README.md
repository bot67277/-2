## Задача 1
```C++
#include <iostream>
using namespace std;

int main() {
	int a, b, c;
	cin >> a >> b >> c;

	if (a + b > c && a + c > b && b + c > a)
		cout << "Yes" << endl;
	else
		cout << "No" << endl;

	return 0;
}
```
Этот код смотрит больше ли сумма 2 сторон треугольника третьей. Если да, то треугольник существует и код выводит "Yes".

## Задача 2
```C++
#include <iostream>
using namespace std;

int main() {
	int mx, mn, a, b, c;
	cin >> a >> b >> c;
	
	mx = max(a, b);
	mx = max(c, mx);

	mn = min(a, b);
	mn = min(c, mn);
	
	cout << (a + b + c) - mx - mn << endl;

	return 0;
}
```
Этот код находит минимальное и максимальное из 3 данных чисел, потом вычитает их из суммы всех чисел. Полученное число будет стоять между 2 другими после упорядочивания.

## Задача 3.1
```C++
#include <iostream>
using namespace std;

int main() {
	int a, b, c;
	cin >> a >> b >> c;
	
	if (a < b && b < c)
		cout << "Yes" << endl;
	else
		cout << "No" << endl;

	return 0;
}
```
Этот код смотрит выполняется ли условие (a < b < c). Если да, то список возрастающий и код выводит "Yes".

## Задача 3.2
```C++
#include <iostream>
using namespace std;

int main() {
	int a, b, c;
	cin >> a >> b >> c;

	if (a <= b && b <= c)
		cout << "Yes" << endl;
	else
		cout << "No" << endl;
	
	return 0;
}
```
Этот код смотрит выполняется ли условие (a <= b <= c). Если да, то список неубывающий и код выводит "Yes".
