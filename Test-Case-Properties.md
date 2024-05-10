Test case properties are specified by a combination of 

1. A YAML (`*.yaml`) file in the test case directory, and
2. Files in the test case directory with extensions matching a property name.

Test case properties can also be assigned default values in the [[Test Suite Properties]].

Most properties have reasonable defaults, so only  a handful often need to be specified to indicate what differs from one test case to the next.

A complete set of test case properties in the YAML file would look like:

```yaml
params: foo bar      # command line parameters to be supplied to the program.
weight: 1            # weight of this test case for computing overall grade
multiplier: false    # indicates whether this case's score is multiplied by the other scores instead 
                     #   of adding to them
launch: ./myProgram  # command line to run the test.
expected: Should print this. # Usually supplied in a `something.expected` file.
timelimit: 10        # Number of seconds before we assume that the program is hung up or caught in a loop.
stderr: false        # Should output to the standard error stream be examined?
status: true         # Should a non-zero status code from the program cause a test case faulure.
grading:             # A list of grading criteria, in downward descending value of partial credit
  - oracle: edu.odu.cs.cs400.CustomOracle  # What oracle to use
    cap: 100                               # How many points (out of 100) this option is worth.
    ws: false                              # Is whitespace significant?
    case: true                             # Is upper/lower case significant?
    scoring:                               # Scoring scheme (All, ByLine, ByToken)
    precision: .01                         # Precision used when comparing numbers in the output.
    emptyLines: false                      # Are empty lines significant?
    punctuation: true                      # Are errors in punctuation characters significant?
    numbersOnly: false                     # Should test evaluation ignore everything that is not a number?
    command: /home/instructor/bin/compareOutputs  # For External oracles, a command line to run
    pattern: (?<pts>[0-9]+) */ *(?<poss>[0-9]+) # For SelfScored oracles, a patterns used t identify the
                                                # number of points scored and, optionally, the number of
                                                # points possible.  E.g., an output containing "3 / 4" would
                                                # receive a score of 75.
    files: ["foo.o", "src/bar.class"]      # Used with "files" oracle only, scores based on presence of files
  - cap: 80                                # e.g., partial credit worth up to 80%
    numbersOnly: true                      # look at only the numbers, ignoring everything else
# The remaining properties allow test cases to depend upon earlier test case success or failure.
kind: test                                 # A tag name used to determine when (if ever) a test case should be performed. A test case 
                                           # is performed only if it's "kind" tag is activated.   A test suite always begins by activating
                                           # the tag "build". The default build task will activate the tag "test" and either 
                                           # "buildOK" or "buildFailed"
onFail: []                                 # a list of tags to activate if this test case fails
onSuccess: []                              # a list of tags to activate if this test case succeeds
failIf: buildFailed                        # If this tag is active, then this case should fail, unrun, with a score of zero.
```

See also: [[Oracles]]
