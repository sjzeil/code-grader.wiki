# Simple Java code, reading from command line parameters, with partial credit

The entire set of directories and files for this example can be found [here](../tree/main/src/systest/data/tutorials/partialCredit).


## The Assignment

We look at a very basic Java programming assignment: 

> Write a program (in a single `computeSqrt.java` file) that reads a number X from the first command line parameter and prints a single line of output: 
>
> `The square root of` _X_ `is` _Y_ 
>
> replacing _X_ and _Y_ by the appropriate numbers, printed to 2 and 4 decimal places, respectively.

For this assignment, the instructor has provided a solution in `Gold/computeSqrt.java`.

## Setting Up the Tests

The instructor wants to test all submissions on the inputs: 0.01, 2, and 100. 

Unlike the earlier Java example, this instructor wants to allow partial credit:

* 100% credit if the only mistakes are extra whitespace.
* 90% credit if the only mistakes are upper/lower-case changes.
* 90% credit if the only mistakes are missing or added punctuation.
* 75% credit if the numbers in the student's output are correct, even if the surrounding text is completely mangled.

As noted in the [[earlier Java example|Java assignment, 1 file, command line parameter input, gold program]], many attributes of individual test cases can be supplied in a `.yaml` file.  

This includes instructions to the _oracle_, the process that examines the student's output to see if it is correct.  There are [[multiple oracles available|Oracles]], and instructors can provide their own. But the default is the "Smart Oracle", which compares the student's output to a "gold" text according to the basic rules:

1. If the next word/token is a number, compare the two numerically, taking a cue from the gold text as to the desired precision:
    * If the gold text contains an integer, the student's text must match that integer exactly.
    * If the gold text contains a decimal point, then the number of digits after the decimal point is the desired precision (+/- one) in the student answer. For example, of the gold text contains "0.25", then student numbers from 0.24 to 0.26 will be accepted.
2. If the next word/token is not a number, compare the two as strings.

There are, however, a number of [[customizations|Test Case Properties]] that can affect the processing of the Smart Oracle.

### Brute Force Setup

1. Create a directory `Tests`.
2. Inside that directory, create test case directories `Tests/test01`, `Tests/test2`, and `Tests/test100`.
3. Inside each of those directories, create a file with a `.yaml` extension. Each of these files will supply the `params` value for the command line parameter input for that test case, and will supply a "grading" section describing a series of oracles used to evaluate the student's output. 

For example, `Tests/test01/test01.yaml` contains:

    ```
      params: 0.01
      grading:
        - oracle: smart
          cap: 100
          ws: false
          emptyLines: false
        - oracle: smart
          cap: 90
          ws: false
          emptyLines: false
          case: false
        - oracle: smart
          cap: 90
          ws: false
          emptyLines: false
          punctuation: false
        - oracle: smart
          cap: 75
          numbersOnly: true
    ```

Here we have specified four variations on the "smart" oracle.

1. The first will assign up to 100% of the test value. Whitespace differences between the student's output and the gold output will be ignored. Extra or missing empty lines will be ignored.
2. The second will assign up to 90% of the test value. In addition to forgiving whitespace and empty line differences, case (upper/lower) differences are ignored.
3. The third will assign up to 90% of the test value. In addition to forgiving whitespace and empty line differences, punctuation differences are ignored.
4. The fourth will assign up to 75% of the test value. Only the numbers will be examined -- differences in the surrounding text are ignored.

    

### Smarter Setup: Test Suite Properties

1. Create a directory `Tests`.
2. Inside that directory, create test case directories `Tests/test01`, `Tests/test2`, and `Tests/test100`.
3. Inside each of those directories, create a file with a `.params` extension containing a single line with each of those numbers in turn.  For example, `Tests/test01/test01.params` contains `0.01`.
4. Create a test suite properties file, `Tests/tests.yaml`, and specify the Oracle info a single time for each test:

    ```
    test:
      grading:
        - oracle: smart
          cap: 100
          ws: false
          emptyLines: false
        - oracle: smart
          cap: 90
          ws: false
          emptyLines: false
          case: false
        - oracle: smart
          cap: 90
          ws: false
          emptyLines: false
          punctuation: false
        - oracle: smart
          cap: 75
          numbersOnly: true
    ```

The `test:` section supplies attributes that are common to all test cases.   (Individual test cases can override these values in their own `.yaml` files.)  In this case, the attributes we supply are `grading:` instructions, which supply a series of oracle descriptions that are applied, one after the other, awarding the highest score to the student.



Student code has been gathered into a `submissions` directory. Each student has a separate subdirectory, each containing a `computeSqrt.java` file.  The aptly named students are:

* _broken_: has submitted code that does not compile
* _buggy_: has submitted code that only works for integer inputs
* _imperfect_: has submitted code that computes the correct numeric answer, but the text part of the output has an upper/lower case error.
    - In previous examples, this student received credit only for turning in code that compiled. Now this student receives 90% of the value of each test case.
* _looped_: has submitted code that gets caught in an infinite loop for all non-zero inputs.
* _perfect_: has submitted a completely correct program.

