Test suite properties are specified by a YAML (*.yaml) file in the test suite directory.

Most properties have reasonable defaults, so only a handful often need to be specified. 

A complete set of test suite properties would look like:

```yaml
assignment: assignment name 
dueDate: 2022-04-01
latePenalties: [10, 20, 100]  # late penalties as a % per day late.  Default is [100] - 100% penalty when late
build:    # properties describing how to compile/build the submitted programs
  command: make -k      # command to run
  weight: 1             # Weight of build success/failure in the grading calculations
  timelimit: 120        # how many seconds to wait before concluding that build is hung up
  studentFiles: # What files should be copied from the student's submission directory
    include:
      - *.cpp
      - *.h
    exclude:
      - testDriver.cpp
      - makefile
  instructorFiles: # What files are copied from the instructor's directory
    include:
      - makefile
      - testDriver.cpp
    exclude:
      - *.o
   javaSrcDir:  # for Java code, what are the source directory roots.
     - src/main/java
     - src/test/java

test: # defaults common to each test case. 
   ...
```
The `test:` area can contain any of the properties described under [[Test Case Properties]].