#База/Android/Kotlin

- [ ] https://www.youtube.com/watch?v=ah-_5Vy5HMQ Можно рассказать про котлин
- [ ] Прочитать книжку Effective Java 
---
![[Pasted image 20250418220909.png]]
https://www.youtube.com/watch?v=hCP-ysl8bj0
Infix Function
Инфиксивная нотация — это способ вызова функций без точки и скобок, когда:
• Функция имеет один параметр
• Помечена модификатором infx
• Является методом класса или функцией-расширением
---
# Koltin 
- Совместим с Java
- Синтаксический сахар
- [[Null Safety в Kotlin]]
- Мультипарадигальный (Функциональный)

Шпаргалка:
![[RW_Kotlin_Cheatsheet_1_0.pdf]]

# Синтаксис
## Var Val
Ключевое слово (оператор) - определение переменной 
val - изменяемый тип
var - неизменяемый тип (как final в Java) (проперти у которого есть только геттер)
> типы с маленькой - ==примитивы==–
> типы с большой - полноценный объект

> val неизменяемый но потомки и родители его изменяемы, например 
``` kotlin
private val state = mutableStateOf<String>("")
```
> полностью неизменяемый это const


> [!IMPORTANT] Важно
> В котлине только полноценные объекты с большой
> В байт-код объекты уйдут в байткод - по сути они примитивы


``` kotlin
val / var названиеПеременной : ТипПеременной = значение
```



---
## Классы
все классы closed по умолчанию
open позволяет наследоваться
![[Pasted image 20250128185150.png]]

sealed позволяет определять наследников внутри класса
Сделано это для того чтобы компилятор определял сколько у вас наследников класса
![[Pasted image 20250128185403.png]]
И например:
![[Pasted image 20250128185428.png]]
### Конструкторы
Праймари конструктор всегда один
Можно сделать еще один
![[Pasted image 20250128184932.png]]

init блок выполняется после вызова конструктора
![[Pasted image 20250128185049.png]]

### Свойства
Мы можем переопределить гетеры и сеттеры
![[Pasted image 20250128184158.png]]

## Data Class
Классы но в которых сгенерированы следующие методы
![[Pasted image 20250128185712.png]]
Copy позволяет копировать класс с измененными значениями

Но придерживайтесь принципа "если я что-то положил я могу тоже самое взять" ()

---
## Типы данных Kotlin 
Типы - определяют компилятору какие значения она может хранить и что с переменной можно делать.
![[Pasted image 20250128191151.png]]

Если переменной не присвоить тип то Kotlin сам выводит тип 


| Категория                | Типы                               | Пример                                                        |
| ------------------------ | ---------------------------------- | ------------------------------------------------------------- |
| Целые числа              | `Byte`, `Short`, `Int`, `Long`     | `val year: Int = 2020`                                        |
| Беззнаковые целые        | `UByte`, `UShort`, `UInt`, `ULong` | `val score: UInt = 100u`                                      |
| Числа с плавающей точкой | `Float`, `Double`                  | `val currentTemp: Float = 24.5f`, `val price: Double = 19.99` |
| Логические значения      | `Boolean`                          | `val isEnabled: Boolean = true`                               |
| Символы                  | `Char`                             | `val separator: Char = ','`                                   |
| Строки                   | `String`                           | `val message: String = "Hello, world!"`                       |



Для получения дополнительной информации о базовых типах и их свойствах см. [Базовые типы](https://kotlinlang.org/docs/basic-types.html).

### Подтипы
![[Pasted image 20250128191238.png]]
![[Pasted image 20250128191343.png]]

### Any
Супертип почти всех типов в Kotlin
Почти аналог Object из Java 
Методы:
- hashCode()
- toString()
- equals()
![[Pasted image 20250128211526.png]]
### Unit
Пустой тип - аналог Void

### Nothing
Множество значений типа Nothing - пусто
По сути его никогда невозможно получить
![[Pasted image 20250128192219.png]]
Когда получать нечего то возвращать можно Nothing
Nothing тип - bottom-type
![[Pasted image 20250128192327.png]]
Можно использовать например так
![[Pasted image 20250128192409.png]]
Например здесь могут вернуться два типа но после Nothing ничего не может быть поэтому компилятор не жалуется
может быть null
``` kotlin
val test: Nothing? = null // Множество Nothing которое принимает еще и пустое значение

val x = null // Если сделать такую переменную то тип Nothing?
```

### Platform types
Тип который невозможно вызвать, сделанный для работы с Java
![[Pasted image 20250128214606.png]]
![[Pasted image 20250128214748.png]]

> Я не понял про Тип!
### Generics
![[Pasted image 20250128215356.png]]
Пример:
Вы хотите есть, вам подойдет любое место где подают еду
![[Pasted image 20250128215642.png]]
Бургер подтип еды Бургерная подтип места где подают еду
Когда направления стрелок подтипирования совпадает называется **Covariance (out)** (Ковариантность)
> out вы можете поставить только когда generic находится в out позиции (является только возвращаемым типом функции) тогда и только тогда вы можете поставить ключевое слово out и у вас будет covatiance (Это называется Produser)

![[Pasted image 20250129082842.png]]


![[Pasted image 20250129083136.png]]
Курица это подтип мяса, но вы не можете к мясоедам позвать куроедов
Когда стрелки подтипирования идут наоборот **Contravariance (in)** (Контрвариантность)
![[Pasted image 20250129084458.png]]
Он может только приниматься в функцию но не возвращаться из функции

В Java например списки инвариантны:
![[Pasted image 20250129085842.png]]

В Kotlin списки ковариантны 
![[Pasted image 20250129085908.png]]
а мутабл
![[Pasted image 20250129110720.png]]

---
![[Null Safety в Kotlin#Null Safety в Kotlin Кратко]]

---
### if

### when
В Kotlin нет switch. when эквивалент switch но с расширенным функционалом
- не нужен break из switch
- можно проверять несколько значений с помощью запятой или с помощью диапазона in v1..v2

``` kotlin
when (value){
	1 -> {
	
	}
	1,2,3 -> {
	
	}
	in 5..7 -> {
	}
	5 -> {
	
	}
	else -> {
	
	}
}
```


---


# signed/unsigned типы данных

unsigned (неподписанный) - не умеет хранить минусы
``` kotlin
val valueU: UInt = 5u
```
> так как хранить минусы не надо а только плюсы то итоговое макс. число Int сильно больше
---


## Функции 
Функции можно писать вне класса
``` kotlin
fun названиеФункции (названиеПринимаемогоЗначения1: Тип, названиеПринимаемогоЗначения1: Тип2) : ВозвращаемыйТип {

}
```
Например:
``` kotlin
fun sum(a: Int, b: Int) :Int {
	return a + b
}
```
С expression body (функции - выражения):
``` kotlin
fun sum(a: Int, b: Int) = a + b
```
Без возвращаемого значения:
``` kotlin
fun printSum(a: Int, b: Int): Unit {
  print(a + b)
}
/ * или * /
fun printSum(a: Int, b: Int) {
  print(a + b)
}
```


---
## Лямбды
![[Pasted image 20250128190444.png]]
Можно использовать библиотечную функцию map() которая возьмет какую то функцию и применит к каждому элементу списка
![[Pasted image 20250128190504.png]]

А можно так
![[Pasted image 20250128190703.png]]
Если лямбда единственный аргумент то его можно вынести
![[Pasted image 20250128190749.png]]
Есть обязательный элемент it
![[Pasted image 20250128190919.png]]

---
## Коллекции
Коллекция - группировка данных в структуру
Типы:
- [[00_Алгоритмы на Kotlin#List (Списки)]]
- Set (Множества) -  
- Maps (Словари) - 

Итерации по коллекции:
``` kotlin
for (name in names) // Вызывается names.contains(name)
  println(name)
```
Лябмды для фильтрации:
``` kotlin
names
    .filter { it.startsWith("A") }
    .sortedBy { it }
    .map { it.toUpperCase() }
    .forEach { print(it) }
```

### List (Списки)
Списки хранят элементы в порядке их добавления и позволяют хранить дублирующиеся элементы.

Чтобы создать список только для чтения (`List`), используйте функцию `listOf()`.

Чтобы создать изменяемый список (`MutableList`), используйте функцию `mutableListOf()`.

При создании списков Kotlin может вывести тип хранимых элементов. Чтобы явно объявить тип, добавьте его в угловых скобках `<>` после объявления списка:

``` kotlin
// Список только для чтения
val readOnlyShapes = listOf("triangle", "square", "circle")
println(readOnlyShapes) // [triangle, square, circle]

// Изменяемый список с явным объявлением типа
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
println(shapes) // [triangle, square, circle]
```
- Для доступа используется оператор индексированного доступа `[ ]`
- Чтобы получить первый или последний элемент списка, используйте функции `.first()` и `.last()` соответственно:
- Для получения количества элементов в списке используйте функцию `.count()`:
- Чтобы проверить, есть ли элемент в списке, используйте оператор `in`.
- Чтобы добавить или удалить элементы из изменяемого списка, используйте функции `.add()` и `.remove()` соответственно.

Чтобы предотвратить нежелательные изменения, вы можете создать представление списка только для чтения (присвоить тип), присвоив его типу `List`:
``` kotlin
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
val shapesLocked: List<String> = shapes
```

### Set (Множества) 
Множества неупорядаченны и хранят только уникальные элементы 
тобы создать множество только для чтения (`Set`), используйте функцию `setOf()`.

>[!IMPORTANT] **Примечание:**  
> Поскольку множества неупорядочены, вы не можете получить доступ к элементу по индексу.

Чтобы создать изменяемое множество (`MutableSet`), используйте функцию `mutableSetOf()`.

При создании множеств Kotlin может вывести тип хранимых элементов. Чтобы явно объявить тип, добавьте его в угловых скобках `<>` после объявления множества:
``` kotlin
// Множество только для чтения
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")

// Изменяемое множество с явным объявлением типа
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")

println(readOnlyFruit) // [apple, banana, cherry]
```

**Совет:**  
Чтобы предотвратить нежелательные изменения, вы можете создать представление множества только для чтения, присвоив его типу `Set`:
``` kotlin
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")
val fruitLocked: Set<String> = fruit
```

Для получения количества элементов в множестве используйте функцию `.count()`:
``` kotlin
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")
println("В множестве ${readOnlyFruit.count()} элементов")
// В множестве 3 элемента
```
Чтобы проверить, есть ли элемент в множестве, используйте оператор `in`:
``` kotlin
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")
println("banana" in readOnlyFruit) // true
```
Чтобы добавить или удалить элементы из изменяемого множества, используйте функции `.add()` и `.remove()` соответственно:
``` kotlin
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")
fruit.add("dragonfruit") // Добавить "dragonfruit" в множество
println(fruit) // [apple, banana, cherry, dragonfruit]

fruit.remove("dragonfruit") // Удалить "dragonfruit" из множества
println(fruit) // [apple, banana, cherry]
```

### Map (Словари) 
Словари хранят элементы в виде пар "ключ-значение". Вы получаете доступ к значению, ссылаясь на ключ. Словари полезны, если вы хотите найти значение, не используя числовой индекс, как в списке.

**Примечание:**
- Каждый ключ в словаре должен быть уникальным, чтобы Kotlin мог понять, какое значение вы хотите получить.
- В словаре могут быть дублирующиеся значения.

Чтобы создать словарь только для чтения (`Map`), используйте функцию `mapOf()`.

Чтобы создать изменяемый словарь (`MutableMap`), используйте функцию `mutableMapOf()`.

При создании словарей Kotlin может вывести типы ключей и значений. Чтобы явно объявить типы, добавьте их в угловых скобках `<>` после объявления словаря. Например: `MutableMap<String, Int>`. Ключи имеют тип `String`, а значения — тип `Int`.

Самый простой способ создать словарь — использовать `to` между каждым ключом и его значением:
``` kotlin
// Словарь только для чтения
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(readOnlyJuiceMenu) // {apple=100, kiwi=190, orange=100}

// Изменяемый словарь с явным объявлением типа
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(juiceMenu) // {apple=100, kiwi=190, orange=100}
```

**Совет:**  
Чтобы предотвратить нежелательные изменения, вы можете создать представление словаря только для чтения, присвоив его типу `Map`:
``` kotlin
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
val juiceMenuLocked: Map<String, Int> = juiceMenu
```





---



Структура:

1. пакет `ru.design_patterns` - паттерны проектирования
    
    - [Abstract Factory](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Abstract%20Factory.kt)
    - [Adapter](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Adapter.kt)
    - [Bridge](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Bridge.kt)
    - [Builder](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Builder.kt)
    - [Chain Of Responsibilities](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/%D0%A1hain%20Of%20Responsibilities.kt)
    - [Command](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Command.kt)
    - [Composite](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Composite.kt)
    - [Decorator](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Decorator.kt)
    - [Facade](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Facade.kt)
    - [Factory Method](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Factory%20Method.kt)
    - [Flyweight](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Flyweight.kt)
    - [Interpreter](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Interpreter.kt)
    - [Iterator](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Iterator.kt)
    - [Mediator](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Mediator.kt)
    - [Memento](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Memento.kt)
    - [Observer](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Observer.kt)
    - [Prototype](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Prototype.kt)
    - [Proxy](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Proxy.kt)
    - [Singleton](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Singleton.kt)
    - [State](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/State.kt)
    - [Strategy](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Strategy.kt)
    - [Template Method](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Template%20Method.kt)
    - [Visitor](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/design_patterns/Visitor.kt)
2. пакет `ru.structures` - структуры данных
    
    - [Бинарное дерево](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/BinaryTree.kt)
    - [Стэк 1-ая реализация](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/Stack1.kt)
    - [Стэк 2-ая реализация](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/Stack2.kt)
    - [Очередь](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/Queue.kt)
    - [Неориентированный граф](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/Graph.kt)
    - [Ориентированный граф с весами](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/GraphWithWeights.kt)
    - [Матрица](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/Matrix.kt)
    - [Динамический массив](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/DynamicArray.kt)
    - [Односвязный список](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/SingleLinkedList.kt)
    - [Двусвязный список](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/DoubleLinkedList.kt)
    - [Min-куча](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/MinHeap.kt)
    - [Max-куча](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/structures/MaxHeap.kt)
3. пакет `ru.sorting` - алгоритмы сортировки
    
    - [Пузырьковая сортировка](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/BubbleSort.kt)
    - [Сортировка вставками](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/InsertionSort.kt)
    - [Сортировака слиянием](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/MergeSort.kt)
    - [Быстрая сортировка](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/QuickSort.kt)
    - [Сортировка выбором](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/SelectionSort.kt)
    - [Поразрядная сортировка](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/RadixSort.kt)
    - [Tim sort](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/TimSort.kt)
    - [Сортировка подсчётом](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/sorting/CountingSort.kt)
4. пакет `ru.search` - алгоритмы поиска
    
    - [Бинарный поиск](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/search/BinarySearch.kt)
    - [Линейный поиск](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/search/LinearSearch.kt)
5. пакет `ru.other` - другие алгоритмы
    
    - [Конечный автомат](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/BinaryDigitsCounter.kt)
    - [Алгоритм Эвклида](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/EuclidAlgorithm.kt)
    - [Факториал](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/Factorial.kt)
    - [Факториал из Google Guava библиотеки](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/FactorialAdvanced.kt)
    - [Факториал BigInteger'ов с кэшем](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/FactorialBigWithCache.kt)
    - [Факториал с кэшем](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/FactorialWithCache.kt)
    - [FizzBuzz](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/FizzBuzz.kt)
    - [Алгоритм Кнута Морриса Пратта для поиска подстроки](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/KnuthMorrisPrattAlgorithm.kt)
    - [Расстояние Левенштейна](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/LevenshteinLengthAlgorithm.kt)
    - [Поиск максимума](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/MaxAlgorithm.kt)
    - [Поиск минимума](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/MinAlgorithm.kt)
    - [Палиндром](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/PalindromeAlgorithm.kt)
    - [Проверка скобок на корректность](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/ParenthesisCheckAlgorithm.kt)
    - [Алгоритм переворота массива](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/ReverseArrayAlgorithm.kt)
    - [Решето Эратосфена](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/SieveOfEratosthenesAlgorithm.kt)
    - [Квадратный корень из числа](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/Sqrt.kt)
    - [Сравнение строк с помощью хэша](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/StringEqualsHashAlgorithm.kt)
    - [Алгоритм обмена двух переменных](https://github.com/DmitryTsyvtsyn/Kotlin-Algorithms-and-Design-Patterns/blob/develop/src/main/kotlin/other/SwapAlgorithm.kt)

---

![[Type Constraint]]

---
![[Bubble Sort]]

---
![[Insert Sort]]

---
![[Merge Sort]]

---
![[QuickSort]]

---
![[SelectionSort]]

---
# Radix Sort
**Поразрядная сортировка (Radix Sort)** — это алгоритм сортировки, который работает с числами, обрабатывая их поразрядно (по цифрам). В отличие от других алгоритмов сортировки, таких как QuickSort или MergeSort, Radix Sort не сравнивает элементы между собой. Вместо этого он использует свойства цифр чисел для сортировки.

### Основные шаги алгоритма

1. **Разделение чисел по разрядам:**
    - Числа сортируются по младшему разряду (например, по единицам), затем по следующему разряду (десяткам), и так далее до старшего разряда.
2. **Использование устойчивой сортировки:**
    - Для сортировки чисел по каждому разряду используется устойчивый алгоритм сортировки (например, Counting Sort).
3. **Повторение для всех разрядов:**
    - Процесс повторяется для каждого разряда, начиная с младшего и заканчивая старшим.

![[Screenshot-2021-01-23-202147-1536x868.png]]

---

# CountingSort 


---
[Kotlin](https://kotlinlang.org/) is a language by [JetBrains](https://www.jetbrains.com/), the company behind [IntelliJ IDEA](https://www.jetbrains.com/idea), which Android Studio is based on, and other developer tools. Kotlin is purposely built for large scale software projects to improve upon Java with a focus on readability, correctness, and developer productivity.

The language was created in response to limitations in Java which were hindering development of JetBrains' software products and after an evaluation of all other JVM languages proved unsuitable. Since the goal of Kotlin was for use in improving their products, it focuses very strongly on interop with Java code and the Java standard library.

---


# ==Функция Let==

---

# ==Оператор приведения as==

---

# Cтруктуры данных в Kotlin

**Структура данных** — это способ организации информации для более эффективного использования. В программировании структурой обычно называют набор данных, связанных определённым образом. Они позволяют хранить и обрабатывать однотипные и/или логически связанные данные. Для добавления, поиска, изменения и удаления данных структура данных предоставляет некоторый набор функций, составляющих её интерфейс.

## **Характеристики структур данных следующие:**
- данные в памяти представлены определённым образом, который однозначно позволяет определить структуру;
- чаще всего внутрь структуры можно добавить элемент или извлечь оттуда. Это свойство не постоянное — бывают структуры, которые нельзя изменять после создания;
- существуют алгоритмы, которые позволяют взаимодействовать с этой структурой.

## Важные структуры данных

1. массив (Array);
2. динамический массив (Dynamic array);
3. связный список (Linked list);
4. стек (Stack);
5. очередь (Queue);
6. множество (Set);
7. карта (Map);
8. двоичное дерево поиска (Binary search tree);
9. префиксное дерево (Trie);
10. граф (Graph).



---
