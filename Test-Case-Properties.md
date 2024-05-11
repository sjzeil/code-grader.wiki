Test case properties are specified by a combination of 

1. A YAML (`*.yaml`) file in the test case directory, and
2. Files in the test case directory with extensions matching a property name.

Test case properties can also be assigned default values in the [[Test Suite Properties]].

Most properties have reasonable defaults, so only  a handful often need to be specified to indicate what differs from one test case to the next.

A complete set of test case properties in the YAML file would look like:

## Examples

```yaml
params: foo bar      
weight: 1            
multiplier: false    
launch: ./myProgram  
expected: Should print this.
timelimit: 10        
stderr: false        
status: true         
grading:
  - oracle: edu.odu.cs.cs400.CustomOracle  
    cap: 100                               
    ws: false                              
    case: true                             
    scoring:                               
    precision: .01                         
    emptyLines: false                      
    punctuation: true                      
    numbersOnly: false                     
    command: /home/instructor/bin/compareOutputs  
    pattern: (?<pts>[0-9]+) */ *(?<poss>[0-9]+) 
    files: ["foo.o", "src/bar.class"]      
  - cap: 80                                
    numbersOnly: true                      

kind: test
onFail: []
onSuccess: []
failIf: buildFailed
```

## Explanations

Default values are shown in [ ]

### Test Case Properties

* `expected`
: Expected value for the output. Usually supplied in a `something.expected` file.

* `grading`
: Collects a list of _oracles_ that describe grading criteria, in downward descending value of partial credit. (Defaults to a single `smart` oracle for full credit.)
    * `oracle` [smart]: what oracle to use.  Possible values are `external`, `smart`, `junit5`, `self`, `status`, `tap`, or a Java class name. See also: [[Oracles]]

* `launch`
: command line to run the test.

* `multiplier` [false]
: indicates whether this case's score is multiplied by the other scores instead 
  of adding to them. If true, the `weight` is ignored.

* `params` [""]: command line parameters to be supplied to the program.

* `stderr` [false]
: Should output to the standard error stream be examined?

* `status` [false]
: Should a non-zero status code from the program cause a test case failure.

* `timelimit` [2]
: Number of seconds before we assume that the program is hung up or caught in a loop.

* `weight` [1]: weight of this test case for computing overall grade





The remaining properties allow test cases to depend upon earlier test case success or failure.

* `failIf` []
:  If this tag is active, then this case should fail, unrun, with a score of zero.

* `kind` [test]
: A tag name used to determine when (if ever) a test case should be performed. A test case 
  is performed only if its "kind" tag has been activated.   A test suite always begins by activating
  the tag "build". 

    The default build task will activate the tag "test" and either "buildOK" or "buildFailed"

* `onFail` [_[]_]
: a list of tags to activate if this test case fails

* onSuccess [_[]_]
: a list of tags to activate if this test case succeeds



 
### Oracle Properties

#### General

* `cap` [100]
: How many points (out of 100) this option is worth.  Values less than 100 can be used to assign partial credit.

#### `smart` Oracle Properties

* `ws` [false]
: Is whitespace significant?

* `case` [true]
: Is upper/lower case significant? 

* `scoring` [All]
:Scoring scheme (All, ByLine, ByToken)
   
* `precision`
: Precision used when comparing numbers in the output.  By default, mimics precision in expected/gold output. E.g., if the instructor's output says "1.23", student answers can vary by plus or minus 0.01

* `emptyLines` [false]
: Are empty lines significant?
    
* `punctuation` [true]
: Are errors in punctuation characters significant?
    
* `numbersOnly` [false]
: Should test evaluation ignore everything that is not a number?
    
#### `external` Oracle Properties

* `command`
: a command line to run

#### `selfscored` Oracles
    
* `pattern`
: A regular expression pattern used to identify the number of points scored and, optionally, the number of points possible.  E.g., an output containing "3 / 4" would receive a score of 75.

#### "files" Oracle
    
* `files`: What files must be present to pass the test.

See also: [[Oracles]]
