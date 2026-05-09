---
created_by: Nikita Dombrosky
sources:
  - KotlinEnglish/SOLID.md
tags:
  - SOLID
  - Kotlin
created_at: 2026-05-09
updated_at: 2026-05-09
---

# SOLID-принципы

**Concept:**
SOLID — пять принципов проектирования объектно-ориентированного ПО, делающих код гибким, расширяемым и легко поддерживаемым. Применимы к классам, методам и интерфейсам.

**Mechanism:**

**S — Single Responsibility Principle (SRP)**
Каждый класс должен иметь единственную ответственность. Логика, не относящаяся к цели класса — переносится в другой класс. Класс с множеством ответственностей называют «God Class» — антипаттерн.

**O — Open/Closed Principle (OCP)**
Сущности (классы, методы) должны быть открыты для расширения, но закрыты для модификации. Новое поведение добавляется через создание новых классов/методов, а не изменение существующих.

**L — Liskov Substitution Principle (LSP)**
Объект дочернего класса должен быть подставляем вместо объекта родительского класса без изменения корректности программы. Подкласс может переопределять методы родителя, но обязан соблюдать их семантику и ожидаемое поведение. Также называется «Design by Contract».

**I — Interface Segregation Principle (ISP)**
Интерфейсы должны быть узкими и специфичными для клиента. Клиент не должен зависеть от методов, которые он не использует. Предпочтительнее несколько мелких интерфейсов, чем один «толстый».

**D — Dependency Inversion Principle (DIP)**
Конкретный класс A не должен зависеть от конкретного класса B — только от абстракции (интерфейса или абстрактного класса) B. Модули верхнего уровня не зависят от модулей нижнего уровня — оба зависят от абстракций.

**Code Snippet:**
```kotlin
// S — SRP: разделение ответственностей
class UserRepository(private val db: Database) {
    fun getUser(id: Int): User = db.query(id)
}

class UserValidator {
    fun isValid(user: User): Boolean = user.name.isNotBlank()
}

// O — OCP: расширение через наследование, не модификация
interface Shape {
    fun area(): Double
}
class Circle(val radius: Double) : Shape {
    override fun area() = Math.PI * radius * radius
}
class Rectangle(val w: Double, val h: Double) : Shape {
    override fun area() = w * h
}

// L — LSP: дочерний класс подставляется вместо родителя
open class Animal {
    open fun makeSound() = println("...")
}
class Dog : Animal() {
    override fun makeSound() = println("Woof") // соблюдает контракт
}
fun playWithAnimal(animal: Animal) = animal.makeSound()

// I — ISP: мелкие специфичные интерфейсы
interface Readable {
    fun read(): String
}
interface Writable {
    fun write(data: String)
}
// Реализуй только нужное — не все сразу

// D — DIP: зависимость от абстракции
interface UserDataSource {
    fun fetchUser(id: Int): User
}
class RemoteUserDataSource(private val api: ApiService) : UserDataSource {
    override fun fetchUser(id: Int) = api.getUser(id)
}
class UserViewModel(private val dataSource: UserDataSource) {
    // Зависит от интерфейса, а не от RemoteUserDataSource
}
```

**Pitfalls:**
- SRP не означает «один метод на класс» — речь об одной причине для изменения
- LSP нарушается когда подкласс бросает исключения там, где родитель их не бросает
- ISP нарушается при создании «универсальных» интерфейсов с десятками методов
- DIP не означает отказ от конкретных классов — они нужны, но на уровне деталей, а не бизнес-логики

**Connections:**
- [[Hilt-основы-DI]] — Hilt реализует DIP через инжекцию зависимостей
- [[MVVM-и-MVI]] — архитектура MVVM опирается на SRP и DIP для разделения слоёв
- [[Паттерны ООП]] — паттерны проектирования как практическое применение SOLID
