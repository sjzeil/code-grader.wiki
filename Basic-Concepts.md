# Basic Concepts

## Inputs 

There are five critical file directories:


1. The _Gold_ directory (optional): Contains the instructor's code for the assignment. 

    At the very least, this includes files provided by the instructor that students might not be expected to change. 

    In many cases, this contains an entire working solution to the assignment.

2. The _Submissions_ directory, containing the submissions from all students, each in its own subdirectory. A student's individual submission directory contains all of a student's code, but may also contain copies of files from the _gold_ directory provided by the instructor. 

3. The _Tests_ directory: Contains files that define how the project is to be built and tested. 

4. The _Staging_ directory: where the student code is collected, compiled, and tested.

5. The _Reporting_ directory: where info about the performance of the students' submissions is placed.

In addition to these directories, the instructor supplies a _grading template_, a `.xslx` spreadsheet that computes the student's overall grade from the detailed information accumulated during testing.

## The Grading Model

1. Setup

    * The contents of the Gold directory, excluding selected files, are copied to the Staging directory.
    * The files that were omitted from the Gold copy are copied from the Submission directory to the Staging directory.

2. Build
    * If a Gold directory has been provided, the program in it is built.
    * The student's program in the Submission directory is built.

3. Test
    
    Each test case in the Test directory is run and scored.

    * By default, output from the student's submission is compared to output from the Gold program on the same test.
    * If no Gold program is available, output from the student's submission is compared to expected output provided in separate files.

    Student programs that run overly long are assumed to be incorrect and terminated.

    * By default, the time limit for the student's program is a multiple of the time taken by the Gold program on the same test case. 
    * If no Gold program is available, the time limit can be specified as part of the test case configuration.

4. Report

    Build and test results are assembled into a copy of the grading template, and the resulting spreadsheet
    is deposited in the Reporting directory

