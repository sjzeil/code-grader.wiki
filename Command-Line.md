Launching code-grader from the command line:

`java -cp code-grader.jar edu.odu.cs.zeil.codegrader.run.CLI` _[options]_

Options are

* `-suite` _path_

    The path to the test suite.  (required)

* `-submissions` _path_  

    Path to the directory containing student submission (required)

* `-recording` _path_

    Path to the directory where student results will be recorded (required)

* `-isrc` _path_

    Path to the directory containing instructor-supplied source code (optional, defaults to gold directory)

    * If the _path_ is "-", no instructor-supplied source code is copied into the stage.

* `-gold` _path_

    Path to the directory containing a complete instructor solution.   (optional)

    * If neither `-isrc` nor `-gold` are given, then no instructor-supplied code is copied into the stage.
    * If `-gold` is given and `-isrc` is given as "-", then no instructor-supplied code is copied into the stage.


* `-stage` _path_

    Path to directory where code will be staged for testing (optional, defaults to a location withing the recording directory)

* `-manual` _path_ 

    Path for directory containing scores for "tests" that are manually graded  (optional)

* `-student` _studentID_ 

    Restricts grading to the single student whose identifier (optional, defaults to grading all students)

* `-test` _testCaseName_

    Restricts grading to a single test case.  (optional, defaults to grading all test cases)

