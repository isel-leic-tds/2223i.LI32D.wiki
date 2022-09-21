**Lessons:**
* _14-09-2022_ - [Lesson 01 - Introduction and Kotlin Characteristics](#lesson-01)
* _16-09-2022_ - [Lesson 02 - Encapsulation and Limit Mutability](#lesson-02)
* _16-09-2022_ - [Lesson 03 - Unit Testing](#lesson-03)
* _21-09-2022_ - [Lesson 04 - Types](#lesson-04)

---

## <a name="lesson-01">Lesson 01 - Introduction and Kotlin Characteristics</a>

* Characterizing Kotlin programming environment:
  * Statically typed
  * For JVM and for native and cross-platform
  * Multiparadigm: imperative, object-oriented and functional.
* Programming languages retrospective and comparison with Kotlin.
* Since _functional programming_ languages to _object oriented_, Lisp, Java, JavaScript, C#, Scala, etc
* Software and source code quality criteria: _Reliability_, _Testability_, _Readability_ and _Extensibility_.
* Lessons approach:
  * Git repository
  * Multi-module project (one module per lesson) with gradle wrapper (version 7.5.1)
  * Kotlin release 1.6....
  * IntelliJ 2022
  * Homework workouts
***
* [Homework 01](homework#homework-01--naifdate-12-9-2022)

## <a name="lesson-02">Lesson 02 - Encapsulation and Limit Mutability</a>

* _Interface_ as a contract (e.g. `Stack<T>`) with abstract member functions
* _Abstract_ classes => cannot be instantiated
* Instantiate => create an instance of a class
* Object's state => values of the object's properties
***
* Restricting and managing access to object’s state (i.e. instance _properties_ or _fields_).
* Hide properties inside the class (`private`)
* Provide methods/functions to access object’s state:
   *  e.g. `NaifDate` member functions `nextMonth()` and `addDays(inc)`
***
* Limit Mutability
* Kotlin _mutable properties_ (`var`) versus _immutable_ (`val`)
* Implement `Stack` interface based on auxiliary `class Node<T>(val item: T, val next: Node<T>?)` with the expected behavior:
<table>
<tr>
<td>

```kotlin
interface Stack<T> {
  fun push(item: T)
  fun peek(): T
  fun isEmpty(): Boolean
  fun pop(): T
}
```

</td>
<td>

```kotlin
fun main() {
  val stk = StackImpl<String>()
  stk.push("ISEL")
  stk.push("TDS")
  println(stk.peek()) // TDS
  while( !stk.isEmpty() ) println( stk.pop() ) // TDS ISEL
  stk.peek() // throws NoSuchElementException
}
```

</td>
</tr>
</table>

***
* [Encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))
* [Immutable object](https://en.wikipedia.org/wiki/Immutable_object)
***
* [Homework 02](homework#homework-02---fixedstack-14-9-2022)

## <a name="lesson-03">Lesson 03 - Unit Testing</a>

* "_isolate each part of the program and show that the individual parts are correct_"
* E.g. refactoring the former `main()` in individual _unit tests_:
  * `new instance of Stack should be empty`
  * `last pushed item is the peeked item`
  * `after pop of a Stack with single item it stays empty`
  * `pop an empty stack throws NoSuchElementException`
  * `peek an empty stack throws NoSuchElementException`
* Unit testing frameworks (e.g. JUnit, TestNG, etc) provide:
  * Strict, written contract, through annotations (e.g. `@Test`, `@Expect`, etc).
  * API to express and evaluate the expected behavior (i.e. _assertions_).
  * Automated runtime to scan, perform and collect tests results.
* E.g. `kotlin.test.` API:
  * `assertEquals(expected, actual)`
  * `assertTrue(condition)`
  * `assertFailsWith<ExceptionClass> { ... /* block */ ... }`
***
* [Unit testing](https://en.wikipedia.org/wiki/Unit_testing)

## <a name="lesson-04">Lesson 04 - Types</a>

* Limit Mutability, E.g. Implementation of an immutable `FixedStack`
* Implementation of an immutable `NaifDate`
* Classes and data classes
* Classes may have a primary constructor and one or more secondary constructors. 
* The primary constructor is a part of the class header.
* Initialization code can be placed in _initializer blocks_ prefixed with the `init` keyword.
***
* [Homework 03](homework#homework-03--naifdate-19-9-2022)

## <a name="lesson-05">Lesson 05 - Types</a>

*`Any` - the root of the Kotlin class hierarchy
  * Canonical functions: `equals`, `hashCode` e `toString`
* Modifiers: `abstract`, `open`, and `override`
* E.g. `override fun toString(): String = "$day-$month-$year"`
