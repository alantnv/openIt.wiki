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