# Kotlin Basics
Best resource to get your head around Kotlin programming language is here:
[Kotlin Basic Syntax](https://kotlinlang.org/docs/basic-syntax.html)


## Variables
**Val** stands for value, read-only value
**var** stands for variable, mutable variable

*Use val variables by default and when the need comes, change it to var.*

You can also use **const** + **val** to declare a compile-time constant.It is advised that you define this kind of values using screaming_snake_case naming convention. They can only be used for primitive types such as strings and numbers. remember, const variables need to be declared on top level, outside of any functions.

variables can store different types of values: strings, numbers, characters, and other data types

Integers can have underscores to make them more readable.
E.g. 120_000_000 is the same as 120000000 in Kotlin.


When reassigning their values, you can only use new values of the same type as the initial one.

    val ten = 10_000  //ten thousand
    val greeting = "Hello"
    val firstLetter = 'A'

    var mutableTen = 10
    mutableTen = 20
    mutableTen = "error" // mutable types variables can only be reassigned to a new value of the same type


    val immutableInt : Int // Creates the immutable variable immutableInt of type Int
    println(immutableInt) // Compiler error as you haven't initialised immutableInt
    immutableInt = 10 // initialises immutableInt with the value 10

**Remember variable type restriction in Kotlin!**

Remember val does not mean immutable. best to exaplain this with an example.




A program is a sequence of instructions (called statements), which are executed one after another in a predictable manner. Sequential flow is the most common and straightforward situation when statements are executed in the order they are written, i.e., from top to bottom, one after another;

A statement (or a programming statement) is a single command to be executed (like printing a text);

An expression is a piece of code that produces a single value (for example, 2*2 is an expression);

A block is a group of zero or more statements enclosed in a pair of curly braces {...}; our program consists of a single block;

A keyword is a word that has a special meaning in the programming language. Names of keywords can't be changed;

An identifier (or a name) is a word written by the programmer to identify something;

A comment is a piece of text that is ignored when executing the program – it just explains a part of the code. Comments start with //;

Whitespace is a blank area, a tab, or a newline; it is used to separate words in the program and to improve readability.
