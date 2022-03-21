# Govaluate

## Introduction

This project was found in Github Topics where several open source projects are hosted under various categories. 

### About Govaluate

The Govaluate is library is meant to cover all the normal C-like expressions so that a user does not have to reinvent a personalized evaluation language that fits individual needs alone, which is hard to modify.

## Code Smells

There were about 6 projects being considered for the milestone. These projects include GABS, Govaluate, Normalizr, TQDM, CLI, and more. SonarQube was used to analyse the code quality for all these projects. Ultimately, after assessing the issues, govaluate was selected as the project of focus.

code smells and how they were identified

## Testing Code

test coverage impact

## Refactoring

there were XX refactoring tasks:

### Refactoring 1: OperatorSymbol.go using declarative format

using a map instead of a big switch statement for precedence and operator symbol
takes down complexity significantly
no functional changes
 all tests passed
- add link to the PR

describe the planned refactoring
describe which steps where performed
how (e.g., using the IDE)

Use screen shots where appropriate

describe an assessment of the merit of the result

Demonstrate that the refactoring has not broken the software (run the unit tests)

### Refactoring 2: Refactor StagePlanner to eliminate cognitive complexity and bloaters

describe

### Refactoring 3: Refactor Parsing.go to reduce logical and cyclomatic complexity, and data clumps

describe

### Refactoring 4: Refactor evaluationstage.go to follow a declarative approach

describe

### Refactoring 5: Working on evaluate stage of evaluation stage.go to reduce bloaters

describe

## Team work log

| Date      | Work Log |
| :---        |    :----:   |
| March 15, 2022      | Jay and Rajath initiated a conversation regarding the initial meetings     |
| March 16, 2022   | Rajath set up a Meeting for Miletone 2: Rajath created an analysis setting up SonarQube and running it for all the shortlisted projects. The two initially decided on Normalizr, but soon moved to Govaluate based on ease of understanding      |
| March 17, 2022   | Rajath and Jay worked on finding possibles files to refactor, Rajath made the first commit      |
| March 19, 2022   | Rajath made 2 more refactoring commits to the project      |
| March 19, 2022   | Jay made first drafts towards the refactoring and set up a meeting for the following day      |
| March 20, 2022   | Jay and Rajath went over Jay's proposal, accepted one change and decided the other one would be invalid refactoring. Jay made commits to the refactoring and worked on the structure of the Wiki.      |
| March 20, 2022   | Rajath refactored evaluableexpression_sql.go to use Maps instead of nested switch and if statements, along with loops.     |
| March 20, 2022   | Two two reviewed and submitted the deliverable.    |

## References

1. https://github.com/Knetic/govaluate
2. https://gobyexample.com/
3. https://go.dev/play/
