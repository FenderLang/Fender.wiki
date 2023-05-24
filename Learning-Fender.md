Fender is designed to be a very easy language to pick up, regardless of your level of experience. This guide will walk you through the fundamentals, assuming you know very little about programming.

# Getting Started

To begin with Fender, you will first need it installed. Since Fender is currently in beta, you will need to build it yourself in order to use it. First, clone the repository by either running `git clone https://github.com/FenderLang/Fender`, or by [downloading the code as a zip](https://github.com/FenderLang/Fender/archive/refs/heads/master.zip) and extracting it into a repository.

From there, make sure that you have Rust installed - it can be installed at https://rustup.rs. You can then open a terminal and navigate to the project folder, and run `cargo build --release` in order to build the Fender binary, which will then be located in `target/release`. Alternatively, you can run Fender directly from the terminal with `cargo run --release`, which will open it as a REPL. To run a specific Fender file, you can either build the binary and run `(/path/to/)fender file.fndr` or run it directly with `cargo run --release -- file.fndr`.

# Enter Fender (Beginners start here)

Now that you know how to run Fender, let's learn how to use it. The easiest way to learn Fender is in the REPL, which stands for Read-Eval-Print-Loop. It will read in individual lines of code, evaluate them, and display the resulting values, if any.

To start with, the simplest thing you can do in Fender, as with most programming languages, is simple math. You can type expressions such as `1 + 1` to 