## Test generation stages:
1. Test scenario creation (calling methods and creating arguments for them)
* Genetic algorithms, machine learning, …
2. Selection of argument values (fuzzing)
* Black box fuzzing - random
* White box fuzzing - code based
* Gray box fuzzing - feedback based

**Goal**: test and compare different combinations of tools/algorithms from the first and second stages

**Task**: find an Intellij plugin for convenient work with algorithms of fuzzing and test generation

## Selection metrics:
* Generates JUnit tests for the selected class
* 1000+ downloads on https://plugins.jetbrains.com

## Comparison metrics:
* Free 
* Open-source (ability to modify source code)
* Active support (ability to modify source code without long refactoring or bug-fixing)
* Generation options (ability to choose different fuzzers and scenario generation tools) 

## Сomparison table:
![Comparison](https://i.ibb.co/71JbsrL/Screenshot-2020-11-04-at-15-13-15.png)

## Conclusion: 
It turns out that none of the observed plugins fits our goal (they work with concrete tools). Also, it seems more reasonable to implement a plugin from scratch because all we can reuse is running action, the rest of the functionality is different. 

### Some additional information:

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