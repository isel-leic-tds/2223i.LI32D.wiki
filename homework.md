Share your source code with user `fmcarvalho` in a private Github repository named `isel-tds-2223-your_number`.

## Homework 01 -NaifDate (_12-9-2022_)

Implement the `NaifDate` class and its member functions `nextMonth(): Int` and `addDays(inc: Int): NaifDate` according to the following behavior:

```
    println(NaifDate(28, 10, 2022).nextMonth()) // 11
    println(NaifDate(28, 11, 2022).nextMonth()) // 12
    println(NaifDate(28, 12, 2022).nextMonth()) // 1

    println(NaifDate(28, 9, 2022).addDays(73))  // 10-12-2022
    println(NaifDate(28, 9, 2022).addDays(117)) // 23-01-2023

    val d2 = NaifDate(28, 12, 2022)
    println(d2.addDays(43)) // 9-2-2023
```
