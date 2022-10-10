An _oracle_ is a process for determining whether a test case has been passed or failed.

In `code-grader`, an oracle evaluates the products produced by running a test and returns a score in the range 0..100 denoting a percentage of correctness of the test outcome.

Available oracles are:

* `smart` [default]: The smart oracle compares the _actual output_ of the submitted program against the _expected output _ obtained by running the gold program or from the contents of a `.expected` file.

    The comparison distinguishes between text and number embedded within the text.  The text is expected to match character-by-character, but numbers are compared with an allowed absolute error of (by default) plus or minus one in the final digit of the expected output.

* `external`: An external program or script is run that is expected to write a number in the range 0..100 into a `.score` file.

* `junit5`: The JUnit5 oracle expects the observed output to be a Junit5 test report and returns the percentage of unit test cases that passed.

* `tap`: The TAP oracle expects the observed output to be a TAP ([Test Anything Protocol](https://testanything.org/)) test report and returns the percentage of unit test cases that passed.

* `self`: The Self-scored oracle expects the output of the tested program to contain one or two numbers. These are identified within the output via a regular expression. If one number is matched, that number is taken as the percetnage score. If two numbers are matched, the score is the ratio of the two numbers.

* Additional oracles can be added as any class extending the abstract class `edu.odu.cs.zeil.codegrader.oracle.Oracle` and are identified simply by their fully-qualified class name.