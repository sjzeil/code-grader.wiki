Many properties can make sue of shortcuts that allow easy (and portable) reference to important directories and other test properties.

Each shortcut appears as the `@` character followed by a single character.

* `@A` a file containing the actual/observed output from running a test case
* `@E` a file containing the expected output for a a test case
* `@I` the submission directory for the student being graded
* `@i` a file within the submission directory whose last modification date-time is taken as the date-time of the student' submission.
* `@P` the command line parameters for running a test case (from the `params` test case property). 
    * This shortcut is the only one that may contain other shortcuts.
* `@R` the reporting directory
* `@S` the staging directory
* `@T` the test suite directory
* `@t` the test case name

