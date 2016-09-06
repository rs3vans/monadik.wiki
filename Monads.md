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