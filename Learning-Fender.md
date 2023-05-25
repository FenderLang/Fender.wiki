Fender is designed to be a very easy language to pick up, regardless of your level of experience. This guide will walk you through the fundamentals, assuming you know very little about programming.

# Getting Started

To begin with Fender, you will first need it installed. Since Fender is currently in beta, you will need to build it yourself in order to use it. First, clone the repository by either running `git clone https://github.com/FenderLang/Fender`, or by [downloading the code as a zip](https://github.com/FenderLang/Fender/archive/refs/heads/master.zip) and extracting it into a folder.

From there, make sure that you have Rust installed - it can be installed at https://rustup.rs. You can then open a terminal and navigate to the project folder, and run `cargo build --release` in order to build the Fender binary, which will then be located in `target/release`. Alternatively, you can run Fender directly from the terminal with `cargo run --release`, which will open it as a REPL. To run a specific Fender file, you can either build the binary and run `(/path/to/)fender file.fndr` or run it directly with `cargo run --release -- file.fndr`.

# Enter Fender (Beginners start here)

Now that you know how to run Fender, let's learn how to use it. The easiest way to learn Fender is in the REPL, which stands for Read-Eval-Print-Loop. It will read in individual lines of code, evaluate them, and display the resulting values, if any.

To start with, the simplest thing you can do in Fender, as with most programming languages, is simple math. You can type expressions such as `1`, `1.5`, or `1 + 1`, then hit enter in order to see their values - these will display `1`, `1.5`, and `2` respectively. These expressions follow order of operations, so you can perform `1 + 3 * 2` and receive `7` like you would expect. You can also use parentheses - `(1 + 3) * 2` will evaluate to `8`. Fender has all of the basic operations you would expect, and exponentiation can be performed with `^`.

## Basic Data Types

Every programming language in use today has a concept called data types. There are different kinds of data that we as people work with on a daily basis, and it's no different in programming.

Perhaps the most common data type is `Int`. This is short for integer, and represents a whole number value. You can see the type of any given value via the `type` function (we'll get to functions later, but for now just know that `type(1)` will show `Int`, and you can get the type for any other piece of data as well). Whenever you enter a number that doesn't have a decimal point, its type will be `Int`.

Another common data type is `Float`. This is short for floating-point number, which is how computers represent decimal numbers. This allows you to represent things other than just whole numbers, such as `1.5`. Whenever you type a number that has a decimal point, its type will be `Float`.

Next are booleans, called `Bool` in Fender. Booleans have only two states, true or false. They are used to represent yes/no values, among other things, and are one of the most common types you will encounter when coding. You can use logical operations such as `&&` and `||`, which are the logical AND and logical OR operations respectively. `true && true` is read as "true AND true", whose output is `true`. `true && false` would have an output of `false`.

After that are strings, which will be the final "basic" data type. They represent text data, like the (raw) contents of this article or a person's name. You can create a string in Fender by surrounding any text with quotes, like `"Hello, world!"`. That string will contain the literal text `Hello, world!`.

There are many more data types in Fender, but these are the most common and fundamental ones.

# Functions and Variables (Intermediates start here)

Functions are one of the most fundamental building blocks of any programming language, and you're likely already familiar with the mathematical concept: something which takes in some data, transforms it, and gives you something else. In programming, we call this "calling a function" - you "pass" arguments (the input data) to the function, and it "returns" some value back to you.

In Fender, there are several ways to create a function. First, though, we should take a look at variables. Similarly to the mathematical concept, variables allow us to give a name to a value so that we can refer to it later. Unlike in mathematics, the value of a variable can be changed, allowing them to serve as more than just constants. You can declare a variable by using a dollar sign, followed by the name of the variable, an equals sign, and its value:

```fndr
# Use the pound sign to write a comment instead of code for the rest of the line
$x = 4 # We have created a variable called x that is equal to 4
x + 1 # This will evaluate to 5
```

To reassign a variable to a new value, all you have to do is drop the dollar sign:

```fndr
x = 1.5 # This will change the value of x to be 1.5
# Note that this will fail if there is no variable called x
```

In Fender, functions are values, just like numbers and text. Numbers have the ability to be added together, and functions have the ability to be called, which allows them to perform some computation and generate some value. You can define a function by specifying what parameters it takes, followed by a code body:

```fndr
$f = (x) {
  return x * 2
}
```

Here, we have defined a function called `f` that takes one parameter `x`. Upon being called, this function will double the input value and return it. It is equivalent to the mathematical statement `f(x) = 2x`.

Functions are composed of statements. You can think of a statement as a line of code that does something. This function contains only a single statement, `return x * 2`. This is called a return statement, and it consists of the `return` keyword followed by an expression. An expression is similar to a statement, except it always creates a value. `x * 2` is an expression, since it will evaluate to twice the value of `x`. When the return statement is run, the function will end and the return value (the value generated by the expression following the `return` keyword) will be given back.

We can see this behavior by using our function:

```fndr
f(2) # This will evaluate to 4, much like how 1 + 1 evaluates to 2
```

This calls `f` and supplies the value `2` to fill in for the parameter `x`, which is then doubled and returned to us.

## A bit of sugar (as a treat)

However, there's a simpler way to write this function. In Fender, the last line of a function will be implicitly returned, even if the `return` keyword is not used. So we can define our function like this, and have it behave exactly the same:

```fndr
$f = (x) {x * 2}
```

A bit cleaner, since we don't have to type out `return`, and since the function is so short, removing the line breaks makes sense too.

We can make the function even shorter, though. If your function takes no parameters, or only takes one, then you can omit the parameter list in parentheses at the beginning, using `$` to refer to the input:

```fndr
$f = {$ * 2}
```

This will again be functionally identical to our previous function, just requiring a little less code. This is helpful when you need to define a function inline (as part of a larger expression, not being assigned to a variable), which happens fairly often in Fender.

Another quirk of Fender is that it allows you to call any function as a _tail call_. This is just an alternative way of writing the function that allows you to write the data first and then the function, which can read more naturally. We can use the tail call syntax with the function we defined above:

```
2.f() # This will be 4
2.f().f() # This will be 8
```

Note that `f(2)` and `2.f()` are exactly identical, the only difference is readability. `f(a)` will always be identical to `a.f()`, `f(a, b)` will always be identical to `a.f(b)`, and `f(f(a))` will always be identical to `a.f().f()`.

The usefulness of this is best demonstrated by introducing two simple standard library functions (those which are provided by default), `trim` and `lower`. When sanitizing text, it is common to want to remove leading and trailing spaces, line breaks and tabs, as well as converting everything to lower case. If you had a string stored in a variable called `str`, you could perform this operation like `lower(trim(str))`. `trim` is a standard library function which removes leading and trailing whitespace characters, and `lower` is a standard library function which converts every character in a string to lowercase.

Example input and output: ` Hello, my name is John    ` -> `hello, my name is john`

`lower(trim(str))` is perfectly readable, but something strange is happening here that feels unnatural - when reading this left-to-right, you end up reading the _last_ operation first, followed by the first operation, and then the data. This is not typically how we conceptualize or communicate processes. `str.trim().lower()` performs the same task, but it places the data first, followed by the first operation to be performed on it, and then the second. For longer chains of operations, this syntax can make it much easier to understand what is happening.