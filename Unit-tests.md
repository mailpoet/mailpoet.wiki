In order to write a unit test.

Tests are located in `tests/unit/`.

Each test file needs to follow these rules:
- file name should end in `Test.php`.
```
ExampleTest.php
```
- class needs to extend the `MailPoetTest` class
```
class ExampleTest extends MailPoetTest {
}
```
- all test methods need to be prefixed with `test`.
```
function _before() {
}

function testItReturnsValue() {
}

function _after() {
}
```