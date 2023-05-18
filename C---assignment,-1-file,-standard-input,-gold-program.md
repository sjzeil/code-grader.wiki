# The Assignment

We look at a very basic C++ programming assignment: 

> Write a program (in a single `.cpp` file) that reads a number X from standard input (`cin`) and prints a single line of output: 
>
> `The square root of` _X_ `is` _Y_ 
>
> replacing _X_ and _Y_ by the appropriate numbers, printed to 2 and 4 decimal places, respectively.

For this assignment, the instructor has provided a solution in `Gold/instructorSqrt.cpp`.

The instructor wants to test all submissions on the inputs: 0.01, 2, and 100. Accordingly, the instructor 

1. Creates a directory `Tests`.
2. Inside that directory, creates test case directories `Tests/test01`, `Tests/test2`, and `Tests/test100`.
3. Inside each of those directories, creates a file with a `.in` extension containing a single line with each of those numbers in turn.  For example, `Tests/test01/test01.in` contains `0.01`.
    * The names of the `.in` files are arbitrary. They do not need to match the name of the directory. They just need to end in ".in".

Student code has been gathered into a `submissions` directory. Each student has a separate subdirectory, each containing a .cpp file.  The aptly named students are:

* _broken_: has submitted code that does not compile
* _buggy_: has submitted code that only works for integer inputs
* _imperfect_: has submitted code that computes the correct numeric answer, but the text part of the output has an upper/lower case error.
* _looped_: has submitted code that gets caught in an infinite loop for all non-zero inputs.
* _perfect_: has submitted a completely correct program.

The entire set of directories and files for this example can be found [here](../tree/main/src/systest/data/tutorials/simpleCppStdIn).

