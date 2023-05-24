Fender is designed to be a very easy language to pick up, regardless of your level of experience. This guide will walk you through the fundamentals, assuming you know very little about programming.

# Getting Started

To begin with Fender, you will first need it installed. Since Fender is currently in beta, you will need to build it yourself in order to use it. First, clone the repository by either running `git clone https://github.com/FenderLang/Fender`, or by [downloading the code as a zip](https://github.com/FenderLang/Fender/archive/refs/heads/master.zip) and extracting it into a repository.

From there, make sure that you have Rust installed - it can be installed at https://rustup.rs. You can then open a terminal and navigate to the project folder, and run `cargo build --release` in order to build the Fender binary, which will then be located in `target/release`. Alternatively, you can run Fender directly from the terminal with `cargo run --release`, which will open it as a REPL. To run a specific Fender file, you can either build the binary and run `(/path/to/)fender file.fndr` or run it directly with `cargo run --release -- file.fndr`.

# Enter Fender (Beginners start here)

Now that you know how to run Fender, let's learn how to use it. The easiest way to learn Fender is in the REPL, which stands for Read-Eval-Print-Loop. It will read in individual lines of code, evaluate them, and display the resulting values, if any.

To start with, the simplest thing you can do in Fender, as with most programming languages, is simple math. You can type expressions such as `1`, `1.5`, or `1 + 1`, then hit enter in order to see their values - these will display `1`, `1.5`, and `2` respectively. These expressions follow order of operations, so you can perform `1 + 3 * 2` and receive `7` like you would expect. You can also use parentheses - `(1 + 3) * 2` will evaluate to `8`. Fender has all of the basic operations you would expect, and exponentiation can be performed with `^`.

## Basic Data Types

Every programming language in use today has a concept called data types. There are different kinds of data that we as people work with on a daily basis, and it's no different in programming.

Perhaps the most common data type is `Int`. This is short for integer, and represents a whole number value. You can see the type of any given value via the `type` function (we'll get to functions later, but for now just know that `type(1)` will show `Int`, and you can get the type for any other piece of data as well). Whenever you enter a number that doesn't have a decimal point, its type will be `Int`.

Another common data type is `Float`. This is short for floating-point number, which is how computers represent decimal numbers. This allows you to represent things other than just whole numbers, such as `1.5`. Whenever you type a number that has a decimal point, its type will be `Float`.

Next are booleans, called `Bool` in Fender. Booleans have only two states, true or false. They are used to represent yes/no values, among other things, and are one of the most common types you will encounter when coding. You can use logical operations such as `&&` and `||`, which are the logical AND and logical OR operations respectively. `true && true` is read as "true AND true", whose output is `true`. `true && false` would have an output of `false`.

After that are strings, which will be the final "basic" data type. They represent text data, like the (raw) contents of article or a person's name. You can create a string in Fender by surrounding any text with quotes, like `"Hello, world!"`. That string will contain the literal text `Hello, world!`.

There are many more data types in Fender, but these are the most common and fundamental ones.

# Functions (Intermediates start here)