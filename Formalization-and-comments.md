# Оформление и комментарии
## Оформление

* Блоки кода следует оформлять так, как показано в примере 1 (рекомендуется) или в примере 2, но ни в коем случае не так, как показано в примере 3. Оформление функций и классов должно следовать примеру 2.
```cpp
while (!done)
{
	doSomething();
	done = moreToDo();
}
```
```cpp
while (!done) {
	doSomething();
	done = moreToDo();
}
```
```cpp
while (!done)
	{
		doSomething();
		done = moreToDo();
	}
```
Пример 3 использует лишние отступы, что мешает ясному отображению логической структуры кода.

* Объявления классов следует оформлять следующим образом:
```cpp
class CSomeClass : public CBaseClass
{
	public:
		...

	protected:
		...

	private:
		...
}
```

* Определения методов следует оформлять следующим образом:
```cpp
void SomeMethod()
{
	...
}
```

* Конструкцию `if-else` следует оформлять следующим образом:
```cpp
if (condition)
{
	statements;
}

if (condition)
{
	statements;
}
else
{
	statements;
}
```
Причём написание `else` на той же строке, где стоит закрывающая фигурная скобка первого блока, не является запрещённым:
```cpp
if (condition)
{
	statements;
} else {
	statements;
}
```

* Цикл `for` следует оформлять следующим образом:
```cpp
for (initialization; condition; update)
{
	statements;
}
```

* Цикл `for` с пустым телом следует оформлять следующим образом:
```cpp
for (initialization; condition; update)
	;
```
Делает акцент для читающего на том, что тело пусто. Однако циклов, не имеющих тела, следует избегать.

* Цикл `while` следует оформлять следующим образом:
```cpp
while (condition)
{
	statements;
}
```

* Цикл `do-while` следует оформлять следующим образом:
```cpp
do
{
	statements;
} while (condition);
```

* Конструкцию `switch` следует оформлять следующим образом:
```cpp
switch (condition) {
	case ABC:
		statements;
		// Отсутствует "break"

	case DEF:
		statements;
		break;

	case XYZ:
		statements;
		break;

	default:
		statements;
		break;
}
```
Обратите внимание, что каждое слово `case` имеет отступ относительно всей конструкции, что помогает её выделить. Если где-то отсутствует ключевое слово `break`, то предупреждением об этом должен служить комментарий. Программисты часто забывают ставить это слово, поэтому случай нарочного его пропуска должен описываться специально. 

* Конструкцию `try-catch` следует оформлять следующим образом:
```cpp
try
{
	statements;
} catch (Exception& exception)
{
	statements;
}
```

* Если конструкция `if-else`/`while`/`for` содержит только одно выражение в теле, фигурные скобки можно опускать.
```cpp
if (condition)
  	statement;

while (condition)
	statement;

for (initialization; condition; update)
	statement;
```
Рекомендуется всё же не опускать фигурные скобки.

# Пробелы

* 
— Операторы следует отбивать пробелами.
— После зарезервированных ключевых слов языка C++ следует ставить пробел.
— После запятых следует ставить пробелы.
— Двоеточия следует отбивать пробелами.
— После точек с запятой в цикле `for` следует ставить пробелы.
```cpp
a = (b + c) * d; // НЕ РЕКОМЕНДУЕТСЯ: a=(b+c)*d

while (true)   // НЕ РЕКОМЕНДУЕТСЯ: while(true) 
{
  ...

doSomething(a, b, c, d);  // НЕ РЕКОМЕНДУЕТСЯ: doSomething(a,b,c,d);

condition ? true_statement : false_statement  // НЕ РЕКОМЕНДУЕТСЯ: condition?true_statement:false_statement

for (i = 0; i < 10; i++) {  // НЕ РЕКОМЕНДУЕТСЯ: for(i=0;i<10;i++){
	...
```
Выделяет отдельные части выражений. Улучшает читаемость. Сложно дать всеобъемлющий набор рекомендаций относительно пробелов в языке C++. Рекомендации выше должны показать общие принципы.

* Логические блоки в коде следует отделять пустой строкой.
```cpp
Matrix4x4 matrix = new Matrix4x4();

double cosAngle = Math.cos(angle);
double sinAngle = Math.sin(angle);

matrix.setElement(1, 1,  cosAngle);
matrix.setElement(1, 2,  sinAngle);
matrix.setElement(2, 1, -sinAngle);
matrix.setElement(2, 2,  cosAngle);

multiply(matrix);
```
Улучшает читаемость.

* Переменные в объявлениях можно выравнивать.
```cpp
AsciiFile* pFile;
int        points;
float      x, y;
```
Улучшает читаемость. Чётче видны пары тип — переменная.

* Используйте выравнивание везде, где это улучшает читаемость.
```cpp
if      (a == lowValue)    CompueSomething();
else if (a == mediumValue) ComputeSomethingElse();
else if (a == highValue)   ComputeSomethingElseYet();

value = (potential        * oilDensity)   / constant1 +
        (depth            * waterDensity) / constant2 +
        (zCoordinateValue * gasDensity)   / constant3;

minPosition     = ComputeDistance(min,     x, y, z);
averagePosition = ComputeDistance(average, x, y, z);

switch (value) {
	case PHASE_OIL   : strcpy(phase, "Oil");   break;
	case PHASE_WATER : strcpy(phase, "Water"); break;
	case PHASE_GAS   : strcpy(phase, "Gas");   break;
}
```
Есть множество случаев, когда код можно дополнительно выравнивать, даже если это нарушает установленные ранее правила. 

# Комментарии

* *Сложный код, написанный с использованием хитрых ходов, следует не комментировать, а переписывать!
Следует делать как можно меньше комментариев, делая код самодокументируемым путём выбора правильных имён и создания ясной логической структуры.

* Используйте // для всех комментариев, включая многострочные.
```cpp
// Комментарий, расположенный
// на нескольких строках.
```
Если следовать этой рекомендации, многострочные комментарии `/* */` можно использовать для отладки и иных целей.
После `//` следует ставить пробел, а сам комментарий следует начинать писать с большой буквы.

* Комментарии следует располагать так, чтобы они относились к тому, что они описывают.
```cpp
while (true) {
	// Do something
	something();
}

// НЕ РЕКОМЕНДУЕТСЯ:
while (true) { 
// Do something
	something();
}
```
Это делается с тем, чтобы избежать ситуацию, когда комментарии нарушают логическую структуру программы.

* Комментарии к классам и заголовкам методов следует делать в соответствии с соглашениями [XML Documentation](https://docs.microsoft.com/ru-ru/cpp/build/reference/xml-documentation-visual-cpp).