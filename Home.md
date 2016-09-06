# MonadiK #

A [Kotlin](https://kotlinlang.org/) library which provides some common functional monads.

## Overview ##
This library is a simple set of tools that allow a developer to apply functional
monads to their code.

## Motivation ##
Functional programming (FP) is by no means a "silver bullet". That said, often times
when we apply functional concepts to our code, we end up with code that is easier to
reason about, and easier to test. This library draws from existing concepts in other
languages like Scala.

## Monads ##
Monads are a concept used in functional programming to produce code that is predictable,
clean, and robust. Monads often scare people because the theories surrounding them have their
roots in mathematics, but in reality they are fairly simple. You can think of a monad as a
kind of wrapper around another value. All monads share a base set of properties. For more
information, see [the Wikipedia page on the subject](https://en.wikipedia.org/wiki/Monad_(functional_programming)).

This library is aimed at bringing a few common monadic patterns to Kotlin. The following monadic concepts are provided:
* The "Option" monad
* The `Either` monad
* The `Try` monad

### "Option" monad ###
The option type is something found in many languages. In Java (8+), there's the `Optional` type. In Scala, there's `Option`. In Kotlin, the concept of an option type is built right into [the type system](https://kotlinlang.org/docs/reference/null-safety.html)!

This library adds some additional extension functions to all nullable (`?`) types simply to aid in a more FP-style of programming:
#### `flatMap`
Maps any nullable type to another using the given transformer (`T? => [(T) -> U?] => U?`)
```kotlin    
val word: String? = ...
val theWord: String? = x.flatMap { dictionary["another"] }
```
But wait?! Can't you just use Kotlin's built-in elvis operator?
```kotlin
val word: String? = ...
val theWord: String? = x ?: dictionary["another"]
```
Indeed this is the same thing. The reason for the `flatMap` extension function is to allow this kind of operation when chaining method calls (as is often done in FP):
```kotlin
val definition: String? = input
        .flatMap(parseWord)
        .flatMap { dictionary[it] }
        .map { it.definition }
```

#### `map`
Roughly the same as `flatMap`, but takes a lambda which returns a non-nullable type (`T? => [(T) -> U] => U?`).

#### `filter`
Filters any nullable type by apply a predicate, returning a non-null value on if the predicate passes.
```kotlin
val noun: String? = dictionary[input]
        .filter { it.isNoun }
```