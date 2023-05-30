# Simple Java code, reading from command line parameters

The entire set of directories and files for this example can be found [here](../tree/main/src/systest/data/tutorials/simpleJavaParams).


## The Assignment

We look at a very basic Java programming assignment: 

> Write a program (in a single `computeSqrt.java` file) that reads a number X from the first command line parameter and prints a single line of output: 
>
> `The square root of` _X_ `is` _Y_ 
>
> replacing _X_ and _Y_ by the appropriate numbers, printed to 2 and 4 decimal places, respectively.

For this assignment, the instructor has provided a solution in `Gold/computeSqrt.java`.

## Setting Up the Tests

The instructor wants to test all submissions on the inputs: 0.01, 2, and 100. Accordingly, the instructor 

1. Creates a directory `Tests`.
2. Inside that directory, creates test case directories `Tests/test01`, `Tests/test2`, and `Tests/test100`.
3. Inside each of those directories, creates a file with a `.params` extension containing a single line with each of those numbers in turn.  For example, `Tests/test01/test01.params` contains `0.01`.
    * The names of the `.params` files are arbitrary. They do not need to match the name of the directory. They just need to end in ".param".

Student code has been gathered into a `submissions` directory. Each student has a separate subdirectory, each containing a `computeSqrt.java` file.  The aptly named students are:

* _broken_: has submitted code that does not compile
* _buggy_: has submitted code that only works for integer inputs
* _imperfect_: has submitted code that computes the correct numeric answer, but the text part of the output has an upper/lower case error.
* _looped_: has submitted code that gets caught in an infinite loop for all non-zero inputs.
* _perfect_: has submitted a completely correct program.

## Running the Tests

    java -cp ../../build/libs/code-grader*.jar edu.odu.cs.zeil.codegrader.run.CLI \
        -suite Tests \
        -submissions submissions \
        -gold Gold \
        -isrc - \
        -recording graded

The command parameters indicate that test suite is in `Tests`, the student
submissions are in `submissions/`, the instructor's solution is in `Gold/`,
no instructor code will be combined with student's code before grading,
and the grading information will be recorded in `graded/`.

Because a gold version of the code has been supplied, the instructor did not
need to explicitly provide correct outputs. Instead, for each test case,

1. The gold version will be run on the test case input. The output will be
   captured and the time required to run the program recorded.
2. The student's code will be run on the same test case input, with a time
   limit of 4 times the time taken by the instructor's code.

With so little information provided, the grader falls back on default behaviors for compiling and executing.

* In the absence of a makefile or other build file, and lacking other instructions, the grader notices the presence of `.java` files and compiles all of them.
* Lacking other instructions, the grader looks, after compilation, for any Java class containing a `main(...)` function and, if exactly one is found, assumes that to be the compiled program that needs to be tested. 

---

After the tests have been run, each student will have a grade report, e.g., `graded/perfect/perfect.html`, `graded/broken/broken.html`.  A summary of all student grades will be in `graded/classSummary.csv`.

## Alternative Method for Supplying Parameters

As tests grow more elaborate, it may be that we will have more than one piece of information required to define a new test.

Each test can have a `.yaml` file that contains multiple test attributes. These attributes carry the same name as the extensions of the files that can be used to supply them. For example, for `test01`, we can place `0.01` inside a file `test.params`, _or_ we could create a file `test.yaml` that supplies that same info in a `params` field:

```
params: 0.01
```

