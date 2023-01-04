**Lessons:**
* _14-09-2022_ - [Lesson 01 - Introduction and Kotlin Characteristics](#lesson-01)
* _16-09-2022_ - [Lesson 02 - Encapsulation and Limit Mutability](#lesson-02)
* _16-09-2022_ - [Lesson 03 - Unit Testing](#lesson-03)
* _21-09-2022_ - [Lesson 04 - Types](#lesson-04)
* _23-09-2022_ - [Lesson 05 - Types](#lesson-05)
* _23-09-2022_ - [Lesson 06 - Enumerated Types](#lesson-06)
* _28-09-2022_ - [Lesson 07 - Polymorphism _versus_ Pattern Matching](#lesson-07)
* _30-09-2022_ - [Lesson 08 - Domain model](#lesson-08)
* _30-09-2022_ - [Lesson 09 - Manage instances and states](#lesson-09)
* _07-10-2022_ - [Lesson 10 - OOP _versus_ Functional](#lesson-10)
* _07-10-2022_ - [Lesson 11 - Generics](#lesson-11)
* _12-10-2022_ - [Lesson 12 - Unit test of console IO](#lesson-12)
* _14-10-2022_ - Lesson 13 - Lab 1 - Workout
* _14-10-2022_ - Lesson 14 - Lab 2 - Workout
* _19-10-2022_ - [Lesson 15 - Storage, Data Mapper, Factory and Serialization](#lesson-15)
* _21-10-2022_ - [Lesson 16 - Serialization](#lesson-16)
* _21-10-2022_ - [Lesson 17 - TicTactToe between processes](#lesson-17)
* _26-10-2022_ - **No classroom to replace lecturer on i31d**
* _28-10-2022_ - Lesson 18 - Lab 3 - Workout
* _28-10-2022_ - Lesson 19 - Lab 4 - Workout
* _02-10-2022_ - [Lesson 20 - Storage with MongoDb](#lesson-20)
* _04-11-2022_ - Lesson 21 - Lab 5 - Workout
* _04-11-2022_ - Lesson 22 - Lab 6 - Workout
* _09-11-2022_ - [Lesson 23 - Compose Intro](#lesson-23)
* _11-11-2022_ - [Lesson 24 - TicTacToe GUI with Compose (single device without storage)](#lesson-24)
* _11-11-2022_ - [Lesson 25 - Compose `Dialog` and `MenuBar`](#lesson-25)
* _16-11-2022_ - [Lesson 26 - UI thread and blocking issues](#lesson-26)
* _18-11-2022_ - [Lesson 27 - Non-blocking IO _versus_ Threads _versus_ Coroutines](#lesson-27)
* _18-11-2022_ - [Lesson 28 - Coroutines](#lesson-28)
* _23-11-2022_ - [Lesson 29 - TicTacToe GUI multi device](#lesson-29)
* _25-11-2022_ - Lesson 30 - Lab 7 - `MongoStorageAsync` and beginning _checkers_ GUI compose 
* _25-11-2022_ - [Lesson 31 - Composing suspending functions](#lesson-31)
* _30-11-2022_ - [Lesson 32 - Exam 1 2021](#lesson-32)
* _02-12-2022_ - [Lesson 33 - Lab 8 - Workout](#lesson-33)
* _02-12-2022_ - Lesson 34 - Lab 9 - Workout
* _07-12-2022_ - [Lesson 35 - Constructors and Properties](#lesson-35)
* _09-12-2022_ - Lesson 36 - Lab 10 - Workout
* _09-12-2022_ - Lesson 37 - Lab 11 - Workout
* _14-11-2022_ - [Lesson 38 - Exam 2 2021](#lesson-38)
* _16-12-2022_ - Lesson 39 - Lab 12 - Workout
* _16-12-2022_ - Lesson 40 - Lab 13 - Workout
* _14-11-2022_ - [Lesson 41 - Exam 1 2021](#lesson-41)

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

* `Any` - the root of the Kotlin class hierarchy
* Canonical functions: `equals`, `hashCode` e `toString`
* Modifiers: `abstract`, `open`, and `override`
* E.g. `override fun toString(): String = "$day-$month-$year"`
* Classes and data classes (provides implementation of canonical methods based on its properties)
* Inspecting resulting data classes with `javap` (e.g. `toString()` and `equals()`)
* Equality - Structural equality (`==` a check for `equals()`)
* Referential equality (`===` two references point to the same object)
* Properties with _custom accessors_ - called every time you access the property (this way you can implement a computed property)
* Property _versus_ Custom getter:
  * `val nextMonth = month % 12 + 1` => `private final int nestMonth;` (JVM field)
  * `val nextMonth get() = month % 12 + 1` => `private final int getNextMonth();` (JVM function)

## <a name="lesson-06">Lesson 06 - Enumerated Types</a>

* Implement a prefix calculator for integer expressions.
* Object oriented approach => `interface IntExpr { fun eval() : Int }`
  * `IntExpr` `<|-----` `IntExprLiteral`
  * `IntExpr` `<|-----` `IntExprOperator`
* v1 – without typed operator - Operator is a `Char`
* v2 – with a typed operator (i.e. Strongly Typed)
* Enumerated Type (e.g. Kotlin `enum class`):
  * A data type with a set of named values, i.e. _constants_ (e.g. `SUM`, `DIV`, etc)
  * Each _constant_ is an instance of its enumerated type (e.g. `Operator`)
* _Companion Object_ - its members can be called simply by using the class name as the qualifier (e.g. `Operator.parse(...)`)
* E.g. 
```kotlin
enum class Operator(private val opr: Char) {
  ...
  companion object {
      fun parse(opr: Char) : Operator {
          return values().find { it.opr == opr } ?: throw IllegalArgumentException()
      }
  }
}
```
***
* [Homework 04](homework#homework-04---naifdate-21-9-2022)

## <a name="lesson-07">Lesson 07 - Polymorphism _versus_ Pattern Matching</a>

* Object declarations - `object` - _singleton_ pattern.
* Operator overloading, e.g. binary operations
* Association `--->` _versus_ Inheritance  `-----|>`
* UML classes diagrams. 
* E.g. `NaifDate` with `Month` and `IntExprOperator` with `Operator`
* <a href="https://yuml.me/edit/e24d189d"><img height="300" src="https://yuml.me/e24d189d.svg"></a>
* **Sealed** classes and interfaces represent restricted class hierarchies that provide more control over inheritance
* `sealed` _versus_ `open`
* Implementing functional approach for `IntExpr`
* [Dynamic dispatch]( https://en.wikipedia.org/wiki/Dynamic_dispatch) (polymorphism) _versus_ [Pattern matching]( https://en.wikipedia.org/wiki/Pattern_matching)
* E.g. dynamic dispatch - `invokeinterface`
* E.g. pattern matching
```kotlin
fun IntExpr.eval(): Int = when(this) {
    is IntExprLiteral -> nr
    is IntExprOperator -> opr.eval(a.eval(), b.eval())
}
```

## <a name="lesson-08">Lesson 08 - Domain model</a>

* Structuring modules to build a TicTacToe game for UI console and GUI (graphical user interface):
   1. `tictactoe-model`
   2. `ui` – console single-device
   3. `storage` - persistence in Document Database - NoSQL | MongoDB
   4. `ui` – console between devices
   5. `gui` - graphical user interface
* <a href="http://yuml.me/edit/90eda8c8"><img  height="200" src="https://yuml.me/90eda8c8.svg"></a>
* `tictactoe-model`: `Player`, `Position`, `Move` and `Board`
* <a href="http://yuml.me/edit/d451f938"><img  height="200" src="https://yuml.me/d451f938.svg"></a>
* Control illegal arguments and states:
  * `IllegalArgumentException` and `IllegalStateException`

## <a name="lesson-09">Lesson 09 - Manage instances and states</a>

* runtime checks — `require()` and `check()`
  * `IllegalArgumentException` and `IllegalStateException`
* Manage `Position` instances
* ` private constructor`
* Make `Position(..., ...)` forward to:
  * `companion object { operator fun invoke(l: Int, c: Int): Position {...}}`
* Parentheses are translated to calls to `invoke` with appropriate number of arguments.
* Manage invalid states
* <a href=" https://yuml.me/edit/16d53e0b"><img  height="300" src="https://yuml.me/16d53e0b.svg"></a>
* [Type checks and casts](https://kotlinlang.org/docs/typecasts.html)
* "Unsafe" cast operator, E.g. `(board as BoardWin).winner`

## <a name="lesson-10">Lesson 10 - OOP _versus_ Functional</a>

* `lesson10-tictactoe-ui` module depending of `lesson09-tictactoe-model`
*  `lesson10-tictactoe-ui\build.gradle.kts` contains:
   * `dependencies { implementation(project(":lesson09-tictactoe-model"))` ... }
* _Command_ processing loop (i.e. `readCommandsOop`):
  1. Read console input arguments
  2. Parse arguments and find corresponding _command_
  3. Execute _command_ and show:
     1. the new State (i.e. `Board`) on success
     2. error message if failed.
* `fun readCommandsOop(cmds: Map<String, CommandOop>)`
* _Command_ OOP _versus_ Functional:
<table>
<tr>
<td>

```kotlin
interface CommandOop {
  fun action(board: Board?, args: List<String>) : Board?
  fun show(board: Board)
  val syntax : String
}
...
object CmdQuitOop : CommandOop {
  override fun action(board: Board?, args: List<String>) = null
  override fun show(board: Board) {}
  override val syntax: String get() = "quit"
}

```

</td>
<td>

```kotlin
class CommandFp (
  val action: (Board?, List<String>) -> Board?,
  val show: (Board?) -> Unit,
  val syntax : String
)
...
val cmdQuitFp = CommandFp(
    action = { _, _ -> null },
    show = { },
    syntax = "quit"
)

```

</td>
</tr>
</table>

## <a name="lesson-11">Lesson 11 - Generics</a>

* Generic classes with _type parameters_, e.g. `class A<T> { ... }`
* Generic functions with _type parameters_, e.g. `fun <T> foo() { ... }`
* Generic classes or functions are used with _type arguments_:
  * `A<String>()`
  * `foo<Int>()`
* If the _type arguments_ can be inferred, for example, from the _actual parameters_, you can omit the _type arguments_
* E.g. `Board` may be inferred in `readCommandsOop<Board>(mapOf("QUIT" to QuitCommandOop, ..))`
* Refactor `tictactoe-ui` with an auxiliary `ui-generic` module. 

## <a name="lesson-12">Lesson 12 - Unit test of console IO</a>

* [Kotlin Lambdas](https://kotlinlang.org/docs/lambdas.html#anonymous-functions)
* `return` with label e.g. `return@filter`
* Function Reference
***
* Standard input and output, i.e. `System.in` and `System.out`
* Redirect standard IO, i.e. `System.setIn()` and `System.setOut()`
* `java.io` and `InputStream` and `OutputStream` hierarchy.
* Filters e.g. `PrintStream`
* IO in memory `ByteArrayInputStream` and `ByteArrayOutputStream`
* Implementing an utility function
```kotlin
fun redirectInOut(stmts: List<String>, block: () -> Unit) : List<String>
```

## <a name="lesson-15">Lesson 15 - Storage, Data Mapper, Factory and Serialization</a>

* Review development plan for TicTacToe:
   1. [x] `tictactoe-model`
   2. [x] `ui` – console single-device
   3. [ ] `storage` - persistence in MongoDB or File system.
   4. [ ] `ui` – console between different processes and/or devices
   5. [ ] `gui` - graphical user interface
* Design storage operations for `Board` of _tictactoe_ domain.
* Use a _unique identifier_ such as a String `name`.
* [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) - four basic operations of persistent storage.
* Design generic interface `Storage<K, T>` inspired by [Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html) design pattern.
* Implementation of `FileStorage<K,V>` for file system.
* Dependency of _factory_, i.e. `() -> T` inspired by [Abstract Factory Pattern](https://en.wikipedia.org/wiki/Abstract_factory_pattern)
```kotlin
interface Storage<K, T> {
    fun new(id: K): T
    fun load(id: K): T?
    fun save(id: K, obj: T)
    fun delete(id: K)
}

```
* [Serialization](https://en.wikipedia.org/wiki/Serialization) -  process of translating _object state_ into a _stream_ that can be stored or transmitted, and reconstructed.
* `serialize(object) -> stream`
* `deserialize(stream) -> object`
* Resulting _stream_ can be in binary or text format (e.g. XML, YAML, JSON, or other).
* Given `obj: Any` then `deserialize(serialize(obj)) == obj`
* Define interface for String serialization:
```kotlin
interface StringSerializer<T> {
    fun write(obj: T): String
    fun parse(input: String): T
}
```
* Unit tests for `FileStorage` with a simple `DummyEntity`
* Serialization of a complex graph of objects.
* E.g. `Board` `--->` `Move` `--->` `Position`
* Implement auxiliary functions `serialize()` and `deserializeTo...()` on each entity: `Board`, `Move`.
* Unit test for `FileStorage<String, Board>` with a `StringSerializer<Board>`


## <a name="lesson-16">Lesson 16 - Serialization</a>

* Serialization of a complex graph of objects.
* E.g. `Board` `--->` `Move` `--->` `Position`
* Implement auxiliary functions `serialize()` and `deserializeTo...()` on each entity: `Board`, `Move`.
* Unit test for `FileStorage<String, Board>` with a `StringSerializer<Board>`
***
* Serialization of `Board` with different kind of boards: `BoardRun`, `BoardDraw` and `BoardWin`.
* `KClass` - Kotlin class information of a class.
* Deserialization based on information of `KClass` of each object.
```kotlin
when(kind) {
  BoardRun::class.simpleName -> BoardRun(moves, moves.last().player)
  BoardDraw::class.simpleName -> BoardDraw(moves)
  BoardWin::class.simpleName -> BoardWin(moves, moves.last().player)
}
```
* `MyClass::class` -  getting the runtime reference to a Kotlin class.

## <a name="lesson-17">Lesson 17 - TicTactToe between processes</a>

* Remove argument Player (`X | O`) of command play, e.g. `play X 1 1`.
* Instead of `play X 1 1` now should be `play 1 1`.
* Each `tictactoe-ui` process should keep its `Player` and the `Board`.
* New entity `Game`.
* `data class Game(val name: String, val board: Board, val player: Player = CROSS)`
* Reimplement commands for `Game`, i.e. `CommandOop<Game>`
* New commands depend of `Storage<String, Board>`
* Deploy and run tictactoe UI:
```
gradlew lesson17-tictactoe-ui-storage:jar
java -jar lesson17-tictactoe-ui-storage\build\libs\lesson17-tictactoe-ui-storage.jar
```

## <a name="lesson-20">Lesson 20 - Storage with MongoDb</a>

* MongoDB data model: _db_ `-->*` _collection_ `-->*` _document_
* _collection_ like a folder or table and _document_ like a file or row.
* cloud.mongodb.com: _organization_ `-->*` _project_ `-->*` _cluster_ `-->*` _db_
* Implement `class MongoStorage<K : String, T>(...) : Storage<K, T>`
* `tictactoe-ui-storage-mongo`

## <a name="lesson-23">Lesson 23 - Compose Intro</a>

[Compose Mental Model:](https://developer.android.com/jetpack/compose/mental-model)
* _Declarative UI model_ `=>` regenerate the entire screen from scratch, then apply only the necessary changes.
* _Compose_ is a declarative UI framework - build UI by defining a set of _composable functions_.
* _composable function_ = take in data and emit UI elements. E.g.:
```kotlin
@Composable fun Greeting(name: String) { Text("Hello $name") }
```
* _composable function_ is idempotent and free of side-effects.
  * _indempotent_ - behaves the same way when called multiple times with the same argument.
  * _free of side-effects_, such as modifying properties or global variables.
* When the user interacts with the UI, the UI raises _Events_ e.g. `onClick`.
* _Events_ `=>` notify the app logic `=>` change the app's _State_
* _State_ changes `=>` _composable functions_ are called with new data `=>` UI elements are redrawn
* _Recomposition_:
  * Composable functions can execute in any order
  * Composable functions can run in parallel
  * Recomposition skips as much as possible
* _composable function's_ arguments are representations of the UI _State_.
* [Managing State](https://developer.android.com/jetpack/compose/state)
***
* gradle _Run scripts_
* InteliJ Settings - _Build and run using_: `Gradle`
* `build.graddle.kts`:
```kotlin
plugins {
    id('org.jetbrains.kotlin.jvm') version "1.7.20"
    id("org.jetbrains.compose") version "1.2.0"
}
dependencies {
    implementation(compose.desktop.currentOs)
    ...
}
compose.desktop {
    application {
        mainClass = "pt.isel.AppKt"
    }
}
```

## <a name="lesson-24">Lesson 24 - TicTacToe GUI with Compose (single device without storage)</a>

* Outline:
  * [x] 1. [Compose Mental Model:](https://developer.android.com/jetpack/compose/mental-model)
  * [x] 2. [Managing State](https://developer.android.com/jetpack/compose/state)
  * [ ] 3. [Compose modifiers](https://developer.android.com/jetpack/compose/modifiers)
  * [ ] 4. [Material Components and layouts](https://developer.android.com/jetpack/compose/layouts/material)
***
* TicTacToe GUI with Compose (single device without storage)
  * `@Composable fun Cell(lin: Int, col: Int, player: Player?, action: (Position) -> Unit )`
  * `@Composable fun BoardView(board: Board, action: (Position) -> Unit)`

## <a name="lesson-25">Lesson 25 - Compose `Dialog` and `MenuBar`</a>

* [Dialogs](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Window_API_new#dialogs)
* [MenuBar](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Tray_Notifications_MenuBar_new#menubar)

## <a name="lesson-26">Lesson 26 - UI thread and blocking issues</a>

* Blocking IO, e.g.:
  * File streams: `val str = file.readText()`
  * MongoDB driver: `val doc = collection.findOneById(id)`
  * HTTP: `val body = URL(...).readText()`
* Blocking IO `=>` the _Result_ `==` _Returned value_, i.e. `str`, `doc`, `body`
* Blocking IO `=>` the caller's _thread_ waits (i.e. _blocking_) for operation completion.
* UI Thread is blocking whenever it performs blocking IO.
* UI Thread is blocking `=>` GUI will freeze (e.g. circular tap shadow in the center of the board).
<br>
<img src="tictactoe-gui-freeze.png" width="200">

## <a name="lesson-27">Lesson 27 - Non-blocking IO _versus_ Threads _versus_ Coroutines</a>

* ["_For decades, as developers we are confronted with a problem to solve - how to prevent our applications from **blocking**._"](https://kotlinlang.org/docs/async-programming.html)
* Synchronous Calls `=>` the _Result_ `==` _Returned value_ (_Blocking_)
* Concurrent Calls `=>` [many approaches](https://kotlinlang.org/docs/async-programming.html):
  1. Multithreading: `thread { r1 = f1() ... }; r2 = f2() ...` (**!!!! Blocking !!!**)
  2. Callbacks: `f1 { err, r1 -> ... }; f2 { err, r2 -> ... }`
  3. [Promises](https://en.wikipedia.org/wiki/Futures_and_promises): `f1().then { r1 -> ... }; f2().then { r2 -> ... };`
  4. [Async function](https://en.wikipedia.org/wiki/Async/await): `async function foo { const r1 = await f1(); const r2 = await f2(); }`
  5. Suspend function: `suspend fun foo() { val r1 = f1(); val r2 = f2(); }`
* **Notice** 1. despite being **concurrent**, it is **blocking** each calling thread.
* **Notice** 4. and 5. are running `f1()` and `f2()` **NOT concurrently** (although, **non-blocking**).
* `requestChuckNorrisParallel()` - New thread to perform blocking IO.
  * Avoid it !!!! Threads are for CPU bound work!
* `requestChuckNorrisNio()` - With non-blocking IO via native JDK `HttpClient`.
***
* How to choose third party library for non-blocking IO?
  1. Popularity
  2. Idiomatic API according to the programming environment, e.g. kotlin idiomatic suspend functions.
  3. Reliability => ensure it really uses native non-blocking IO.
* !!! **NOTICE** !!! Many libraries with Asynchronous API are **not** using non-blocking IO techniques.
* Using `Ktor` library to implement suspend function `requestChuckNorris()`

## <a name="lesson-28">Lesson 28 - Coroutines</a>

* _Coroutine_ - instance of _suspendable_ computation.
* A _coroutine_ is NOT bound to any particular _thread_.
* _Structured Concurrency_:
  *  new coroutines can be only launched in a specific CoroutineScope, which delimits the lifetime of the coroutine. 
  * ensures that coroutines  are not lost and do not leak.
  * An outer scope cannot complete until all its children coroutines complete.
* Special functions:
  * `launch {...} ` - _coroutine builder_ that starts a separate coroutine and returns a `Job` `<=>` `Promise<Void>`
  * `async {...} ` - _coroutine builder_ that starts a separate coroutine and returns a `Deferred<T>` `<=>` `Promise<T>`
  * `delay()` -  special _suspending function_
  * `runBlocking {...}` - _coroutine builder_ that bridges the non-coroutine world with coroutines.
  * `coroutineScope {...}` - used inside any suspending function to perform multiple concurrent operations.

## <a name="lesson-29">Lesson 29 - TicTacToe GUI multi device</a>

* New interface `StorageAsync` for non-blocking IO
* `StorageAsync` `<|----` `FileStorageAsync` `---->` `AsynchronousFileChannel`
* New `Game` extensions dealing with `StorageAsync`
* New `GameState` commands launching coroutines to interact with `StorageAsync`
* `InputDialog` for the name of the new game.

## <a name="lesson-31">Lesson 31 - Composing suspending functions</a>

* Multiple HTTP requests concurrently.
* [Composing suspending functions](https://kotlinlang.org/docs/composing-suspending-functions.html)
* [Cancellation](https://kotlinlang.org/docs/cancellation-and-timeouts.html)

## <a name="lesson-32">Lesson 32 - Exam 1 2021</a>

[TDS-2122_T1-parte2.pdf](TDS-2122_T1-parte2.pdf)

```kotlin
fun main() = application {
  MaterialTheme {
    val state = WindowState(width= 250.dp, height= Dp.Unspecified)
    Window(onCloseRequest= ::exitApplication, state= state, title= "Occupancy") {
      MainContent()
    }
  }
}
```

<img src="TDS-2122_T1-parte2.jpg" width="500">

## <a name="lesson-33">Lesson 33 - Lab 8</a>

* [Image And Icons Manipulations](https://github.com/JetBrains/compose-jb/tree/master/tutorials/Image_And_Icons_Manipulations)

## <a name="lesson-35">Lesson 35 - Constructors and Properties</a>

* Primary and secondary [constructors](https://kotlinlang.org/docs/classes.html#constructors).
* `init` - Initialization code in _initializer blocks_.
* Default values in constructor parameters.
* Defining properties in the primary constructor.
* Getter in properties readOnly(`val`)
* Setter on read/write properties (`var`)
* Getters and Setters on global properties.
* Late-init read/write properties (`lateinit`)
* Delegated properties (`by`)

## <a name="lesson-38">Lesson 38 - Exam 2 2021</a>

[TDS-2122_T2.pdf](TDS-2122_T2.pdf)

## <a name="lesson-41">Lesson 41 - Exam 1 2021</a>

[TDS-2122_T2.pdf](TDS-2122_T1.pdf)
