## Selection metrics:
* generates junit test classes
* 1000+ downloads on https://plugins.jetbrains.com

## Сomparison table:
![Comparison](https://i.postimg.cc/wTdW677c/Screenshot-2020-10-14-at-16-40-17.png)

### [JUnitGenerator V2.​0](https://plugins.jetbrains.com/plugin/3064-junitgenerator-v2-0 )
+ access to a large amount of metadata making the generated tests very dynamic 
+ ability to decide whether or not to generate tests for all overloads of a method and how to name them
- no active support
- no documentation

### [Generate Tests](https://plugins.jetbrains.com/plugin/8326-generate-tests)
+ light
- no active support
- no documentation
- needs Maven?

### [TestMe](https://plugins.jetbrains.com/plugin/9471-testme)
+ Java, Scala or Groovy test code with JUnit 4/5, TestNG, Spock or Specs2 frameworks
+ auto-generate Mockito mocks
+ generate test params and assertion statements
+ generate relevant mocked return statements
- hard to work with only java part
- doesn’t merge generated test files if tests already exist 

### [GenerateTestCases](https://plugins.jetbrains.com/plugin/5847-generatetestcases)
- not being maintained anymore
- needs annotations

### [Squaretest](https://plugins.jetbrains.com/plugin/10405-squaretest)
- not free
- not an open-source 

### [EvoSuite Plugin](https://plugins.jetbrains.com/plugin/7985-evosuite-plugin)
+ just used to call EvoSuite from inside IntelliJ IDEA
- hard to build only plugin sources

### [Diffblue](https://plugins.jetbrains.com/plugin/14946-diffblue-cover-community-edition--unit-test-generator )
+ configurable test naming convention
- not an open-source 

## Conclusion: 
EvoSuite Plugin and TestMe can be chosen to modify. But we need poor functionality to test our algorithm so it seems easier to implement plugin on our own and don't struggle with inner-projects dependencies we do not need.