## Unsupported Features

* There is (almost) no support for 'fixture' variants of the test registrations. This is because the extension cannot know where the fixture method is defined and what types it has.  
The only thing it will do is properly translate the parameters passed to the test method, buit they will obviously not compile.
* Although many matchers are supported, some have no easy translation to Hamcrest and are currently unsupported. Others were skipped for now, as they are probably not commonly used.  
* There is no support for `OptionValues`, `EitherValues` and `TryValues` because:
  * The extension currently cannot infer types of complex expressions and cannot know for certain when to translate the methods of these traits.
  * The translation itself requires an assertion which is complicated.
* There is no support for `inside`

## Limitations
* The ScalaTest `before()` and `after()` methods are unsupported (only `beforeEach()` and `afterEach()`). It is assumed that they should be sufficient for most cases.
* Some of the matchers, such as `size` / `length` are not always translated accurately - because Hamcrest has different versions for different types,  and the extension cannot currently infer type information.

