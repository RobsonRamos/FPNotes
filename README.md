<div align="center">

# λ FP Notes

**A concise field guide to functional programming concepts, with examples in Scala.**

[![Scala](https://img.shields.io/badge/Scala-DC322F?logo=scala&logoColor=white)](https://www.scala-lang.org/)
[![Topic](https://img.shields.io/badge/topic-Functional_Programming-6f42c1)](#)
[![Type](https://img.shields.io/badge/type-study_notes-blue)](#)

</div>

---

## 🔎 About

These notes collect the core ideas of **functional programming (FP)**, from pure functions and immutability to currying, tail recursion, monads and FP-style domain modeling. Each concept gets a short explanation and a small Scala example.

| | |
|---|---|
| **Field of study** | Programming language theory · Software design · Functional programming |
| **Language** | Scala (the concepts carry over to Haskell, F#, Kotlin, JavaScript and others) |
| **Audience** | Developers coming from imperative / OOP languages |

### 🧠 Why FP is challenging (and worth it)

Moving to FP is a change of **mindset**, not of syntax. You give up mutable variables, loops and exceptions, the tools most developers learned first, and you reason about programs as **algebra**: values in, values out, no hidden side effects. Concepts such as *referential transparency*, *currying* and *monads* come from mathematics (lambda calculus, category theory) and can feel abstract at first. In return, the code is easier to test, easier to reason about and safe under concurrency.

---

## 📑 Table of contents

1. [Imperative programming](#1-imperative-programming)
2. [What is FP?](#2-what-is-fp)
3. [Why immutable values?](#3-why-immutable-values)
4. [Lambda calculus](#4-lambda-calculus)
5. [Terminology](#5-terminology)
6. [FP is like algebra](#6-fp-is-like-algebra)
7. [Statements vs. expressions](#7-statements-vs-expressions)
8. [Partially applied functions](#8-partially-applied-functions)
9. [Currying](#9-currying)
10. [Currying vs. partially applied functions](#10-currying-vs-partially-applied-functions)
11. [Recursion](#11-recursion)
12. [Tail recursion](#12-tail-recursion)
13. [State in FP applications](#13-state-in-fp-applications)
14. [For comprehensions](#14-for-comprehensions)
15. [Functional error handling](#15-functional-error-handling)
16. [Monads](#16-monads)
17. [Domain modeling](#17-domain-modeling)
18. [Concurrency](#18-concurrency)

---

## 1. Imperative programming

Imperative programming is a paradigm that uses **statements that change a program's state**. A program is a series of commands for the computer to perform, and the focus is on describing *how* it operates, step by step.

## 2. What is FP?

- FP applications consist **only of immutable values and pure functions**.
- A **pure function** is one where:
  - (a) the output depends **only on its input parameters**, and
  - (b) it has **no side effects**: no reading user input, no writing to a screen, disk, web service, and so on.

> "Functional code is characterized by one thing: the absence of side effects. It (a pure function) doesn't rely on data outside the current function, and it doesn't change data that exists outside the current function. Every other 'functional' thing can be derived from this property. Use it as a guide rope as you learn."

## 3. Why immutable values?

The best FP code reads like algebra, and in algebra you never reuse variables. Not reassigning variables has many benefits: no hidden state changes, easier reasoning and safe sharing between threads.

## 4. Lambda calculus

*Lambda calculus* is "a formal way to think about functions":

> "Lambda calculus provides a theoretical framework for describing functions and their evaluation. Although it is a mathematical abstraction rather than a programming language, it forms the basis of almost all functional programming languages today."

## 5. Terminology

Most FP terms come from mathematics, especially **category theory**.

| Term | Meaning |
|---|---|
| **Functor** | Something that can be mapped over |
| **Combinator** | A style of organizing libraries around combining things, such as chaining functions like a Unix pipeline |
| **Lambda** | Another word for an anonymous function |
| **Referential transparency (RT)** | An expression is RT if it can be replaced by its value without changing the program's behavior |

## 6. FP is like algebra

Algebraic equations translate directly into pure functions. Assuming integer values:

```scala
def f(x: Int) = x + 1
def f(x: Int, y: Int) = x + y
def f(a: Int, b: Int, c: Int, x: Int) = a*x*x + b*x + c
```

## 7. Statements vs. expressions

Pure functional code is a series of **expressions** that combine pure functions. This is also called *Expression-Oriented Programming* (EOP): every line evaluates to a result.

❌ **Statements** have no return value and run only for their side effects:

```scala
order.calculateTaxes()
order.updatePrices()
```

✅ **Expressions** return values:

```scala
val tax   = calculateTax(order)
val price = calculatePrice(order)
```

The change looks small, but its effect on your overall coding style is large.

## 8. Partially applied functions

**Partial application** means applying a function to *some* of its arguments. You get back a new function that takes the remaining ones.

```scala
scala> def plus(a: Int)(b: Int) = a + b
plus: (a: Int)(b: Int)Int

scala> def plus2 = plus(2)(_)
plus2: Int => Int

scala> plus2(2)
res0: Int = 4

scala> plus2(3)
res1: Int = 5
```

`plus2` has been "seeded" with the value `2` and waits for another `Int`. It behaves like `def plus2(b: Int) = 2 + b`.

## 9. Currying

**Currying** translates a function that takes multiple arguments into a sequence of functions that each take one argument:

```text
result = f(x)(y)(z)

// is mathematically the same as
f1 = f(x)
f2 = f1(y)
result = f2(z)
```

In Scala you can curry an ordinary function:

```scala
def add(x: Int, y: Int) = x + y

scala> val addFunction = add _
addFunction: (Int, Int) => Int = <function2>

val addCurried = (add _).curried
addCurried(1)(2) // 3
```

## 10. Currying vs. partially applied functions

The two are related but not the same:

- **Currying** turns an *n*-argument function into *n* single-argument functions. It is central in Haskell, where **every** function is curried. In Scala it is mostly useful theory.
- **Partial application** is something you do by hand: you supply **fewer arguments** than the function defines and get a new function back.

## 11. Recursion

A recursive function is a function that calls itself.

*"Why not just use a `for` loop?"* Loop-based algorithms need mutable `var` fields, and functional programmers don't use `var`.

## 12. Tail recursion

Deep recursion can crash with a `StackOverflowError`. The fix is to write the function in **tail-recursive** style: the very last action is a call to itself. The Scala compiler can then turn the recursion into a loop that uses **a single stack frame**.

```scala
import scala.annotation.tailrec

// tail-recursive solution
def sum(list: List[Int]): Int = {
  @tailrec
  def sumWithAccumulator(list: List[Int], currentSum: Int): Int =
    list match {
      case Nil     => currentSum
      case x :: xs => sumWithAccumulator(xs, currentSum + x)
    }
  sumWithAccumulator(list, 0)
}
```

## 13. State in FP applications

In FP you don't mutate objects. You create new objects based on existing ones. The pattern is **"update as you copy"**:

1. Copy the existing object into a new one.
2. During the copy, supply new values for the fields you want to change.

In Scala this is the `copy` method that comes with every `case class`.

## 14. For comprehensions

The name comes from mathematics (set comprehensions) by way of Haskell. Comprehensions are a way to **filter, transform and combine** collections. A Scala `for` comprehension can contain:

| Element | Form | Purpose |
|---|---|---|
| **Generator** | `pattern <- expression` | Iterates and binds each element |
| **Definition** | `pattern = expression` | Binds a new value |
| **Filter** | `if expression` | Drops elements for which the condition is false |

```scala
case class Person(firstName: String, lastName: String)

val people = List(
  Person("barney", "rubble"),
  Person("fred", "flintstone")
)

val namesStartingWithB = for {
  p     <- people               // generator
  fname  = p.firstName          // definition
  if fname startsWith "b"       // filter
} yield fname.toUpperCase
```

## 15. Functional error handling

**Pure functions never throw exceptions.** A function's signature is a binding contract with its caller:

```scala
def foo(a: String): Int = ...
```

If it says it returns an `Int`, it can't return an `Int` most of the time and throw an exception some of the time, because then the signature would be a lie. The idiomatic approach is to handle errors **inside** the function and return a type that makes failure explicit, such as `Option`, `Either` or `Try`.

## 16. Monads

"Monad" sounds scary, but in practice it means a data type that implements `map` and `flatMap`, so it can be used in `for` expressions. You can think of monads as **wrappers**: `Option`, `List`, `Future` and the `IO` monad are all boxes that a `for` expression knows how to open.

## 17. Domain modeling

In FP, **data and the operations on that data are kept apart**. Unlike OOP, you are not forced to encapsulate them together.

It works like numerical algebra:

- a **set of values** (e.g. `0, 1, 2 … Int.MaxValue`)
- a **set of operators** on those values (e.g. `+`, `-`, `*`)

**Modeling data:** use `case class`es with immutable fields. The result is a *skinny domain object*, with clear attributes and relationships, like a relational schema, as opposed to OOP's *rich domain models*.

**Modeling behavior**, common approaches:

- Functions in "Utils" objects
- Functions in companion objects
- A modular programming style
- A "functional objects" approach

## 18. Concurrency

Functional style makes the state your code works with **explicit**, which makes it much easier to reason about. In a completely pure system, **race conditions are impossible**:

> "Immutable objects are always thread-safe."

---

## 📚 References

- Alvin Alexander, *Functional Programming, Simplified (Scala edition)*, the main source of these notes and quotes.
- Paul Chiusano & Rúnar Bjarnason, *Functional Programming in Scala*.
- Simon Thompson, *Haskell: The Craft of Functional Programming*.
- Miran Lipovača, *Learn You a Haskell for Great Good!*

---

## 📄 License

These notes are licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Quoted passages remain the property of their original authors (see [References](#-references)).

---

<div align="center">

Written by [Robson Ramos](https://github.com/RobsonRamos) · Found it useful? Leave a ⭐

</div>
