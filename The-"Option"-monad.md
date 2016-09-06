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