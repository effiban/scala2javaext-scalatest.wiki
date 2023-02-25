## Enablement

When deployed, the extension will be automatically enabled for any source file which includes an import starting with **org.scalatest**.

## Test Declarations

In ScalaTest, tests are declared by so-called "registration" methods that run as part of the test class constructor.  
There are several different styles supported for test registrations.  
This extension will transform each supported style into a corresponding JUnit 5 test method or inner test class.  
The supported styles are:  
* `FeatureSpec`
* `FunSpec`
* `FunSuite`
* `FlatSpec`
* `FreeSpec`
* `WordSpec`

To see examples of the translated styles, refer to the integration tests.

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
