## Enablement

When deployed, the extension will be automatically enabled for any source file which includes an import starting with **org.scalatest**.

## Class and File Names

ScalaTest has several different testing styles, each with its own hierarchy of framework classes that are extended by the test classes.  
Although there is no strict convention, many developers name their test classes using the same suffix as the chosen style.  
Therefore it is likely that a ScalaTest class will end in `Spec` or `Suite` instead of `Test` which is the JUnit convention.  
The extension attempts to recognize this, and automatically renames both the class and corresponding filename to end in `Test`.

## Before / After methods

ScalaTest supports several flavors of before / after methods, which have a similar function to the JUnit methods which are annotated accordingly.  
Below are the methods supported by the extension, and their JUnit equivalents (showing declarations only).  
Note that the 'All' methods should be `static` in JUnit, but currently the extension is not able to automatically add this:

| ScalaTest | JUnit |
| --------- | ----- |
| `protected def beforeEach(): Unit` | `@BeforeEach`<br>`protected void doBeforeEach()` |  
| `protected def afterEach(): Unit` | `@AfterEach`<br>`protected void doAfterEach()` |  
| `protected def beforeAll(): Unit` | `@BeforeAll`<br>`protected void doBeforeAll()` |  
| `protected def beforeEach(): Unit` | `@AfterAll`<br>`protected void doAfterAll()` |  

## Test Declarations

In ScalaTest, tests are declared by invoking so-called "registration" methods that run as part of the test class constructor.  
This extension will transform each such _invocation_ into a corresponding JUnit 5 test method _declaration_ or inner test class.  
There are several different styles supported for test registrations, each with its own hierarchy of traits/ base classes that should be extended by the test class. The supported styles (by trait name) are:  
* `FeatureSpec`
* `FunSpec`
* `FunSuite`
* `FlatSpec`
* `FreeSpec`
* `WordSpec`

Additional supported features:
* The name of the test will be translated into the JUnit `@DisplayName` annotation.
* The tags defined in ScalaTest will be translated into JUnit `@Tag` annoptations.
* Ignored tests in ScalaTest will be translated into JUnit `@Ignore` annotations.


For detailed examples, refer to the integration tests.

## Assertions

This extension will translate ScalaTest assertions into equivalent JUnit or Hamcrest assertions.  
The assertions can be broadly be separated into basic assertions, and more complex ones using matchers.

### Basic Assertions

Here are some examples of basic assertions and their JUnit/Hamcrest equivalents.  
(Note that Hamcrest is preferred over JUnit as a deliberate design choice, and is always used when a reasonable analog exists).

| ScalaTest | JUnit/Hamcrest |
| --------- | -------------- |
| `assert(x == 3)` | `assertThat(x == 3, is(true));` |
| `assertResult(3)(x + y)` | `assertThat(x + y, is(3));` |
| `assertResult(3, "should be 3")(x + y)` | `assertThat("should be 3", x + y, is(3));` |
| `assertThrows[IllegalStateException] { doSomethingWrong() }` | `assertThrows(IllegalStateException.class, () -> doSomethingWrong());` |

### Matcher Assertions

The ScalaTest matcher assertions are designed as English-like sentences.  
Their structure can be (simplistically) described as containing the following three parts:
* An 'actual' expression
* An assertion word which is one of: 
  * `should`
  * `shouldBe`
  * `shouldEqual`
  * `must`
  * `mustBe`
  * `mustEqual`
* A matcher expression which could be:
  * A matcher word followed by expected value/s
  * A matcher word followed by a nested matcher expression
  * A composite of matcher expressions 

The extension will translate each assertion into an (almost) equivalent call to Hamcrest `assertThat`, with the `actual` expression + a corresponding Hamcrest matcher.  
Nested and composite matchers are also translated into Hamcrest equivalents.  
The extension supports most of the commonly-used matchers, but there are quite a few exceptions.  

Examples:  

| ScalaTest | Hamcrest |
| --------- | -------- |
| `actual shouldBe 3` | `assertThat(actual, is(3));` |
| `actual should be > 3` | `assertThat(actual, greaterThan(3));` |
| `actual should startWith "abc"` | `assertThat(actual, startsWith("abc"));` |
| `actual should contain(3)` | `assertThat(actual, hasItem(3));` |
| `actual should contain allOf(3, 4)` | `assertThat(actual, hasItems(3, 4));` |
| `actual should not have size(3)` | `assertThat(actual, not(hasSize(3)));` |
| `actual should (contain("a") and have size 4)` | `assertThat(actual, allOf(hasItem("a"), hasSize(4)));` |
