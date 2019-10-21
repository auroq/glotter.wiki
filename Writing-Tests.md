Glotter uses [pytest] behind the scenes for running tests.
If you are not familiar with [pytest], it may be helpful to learn the basics from their [documentation][pytest].

## Creating a Project Fixture.<a name="project-fixture">

A project fixture follows the same basic idea as a [fixture in pytest][pytest-fixture].
It is used to "provide a fixed baseline upon which tests can... execute." (from [pytest fixture documentation][pytest-fixture])
Fixtures in [pytest] can also be parametrized (see [Parametrizing fixtures](pytest-fixture-parametrize]).
In the case of a project fixture, the "fixed baseline" of the tests is a set of sources that implement a project specified by a ]project key][project-key].

All of this is handled automatically using the `project_fixture` decorator provided by Glotter.

Start by importing the decorator: `from glotter import project_test`.
Then create a fixture function and decorate it with the decorator.
The decorator takes a [project key][project-key] as a parameter. See [Project Keys below][project-key] for more information.
The function can be named whatever you like, but I recommend naming it something related to the [project key][project-key].
The function must also take a parameter called `request`.
This is due to the way [pytest] works with parametrizing fixtures. (See [pytest documentation][pytest-fixture-parametrize] for more information.)

The body of the function should be three commands:
- `request.param.build()` - Build the source file. (See [Directory Level Configuration][directory-config-build])
- `yield request.param` - Provide the source to the test.
- `request.param.cleanup()` - Cleanup after all tests have run.

Altogether, this should look like the following:
```python
@project_fixture('my_project_key')
def my_project_key(request):
    request.param.build()
    yield request.param
    request.param.cleanup()
```

> Note, while you may have multiple tests for a given project key, only one fixture is required per project key.

## Writing a Project Test

As per [pytest] standards, any functions named starting with `test_` will considered tests.
Start by creating such a function.
The function must take a parameter with the same name as the `project_fixture` function you defined for the test (see [Creating a Project Fixture][project-fixture] above).

Next decorate the function with the `project_test` decorator provided by Glotter.
Don't forget to import it from Glotter. `from glotter import project_test`
This decorator also takes [project key][project-key] as a parameter.
This project key should must match the project key for the project fixture. See [Project Keys below][project-key] for more information.

Any other decorators—from pytest or otherwise—can be added as needed after the `project_test` decorator.

How to implement the body of the function is up to you.
The parameter of the test function named after the project fixture will be of type `source`.
It has the following methods available.
- `build(params='')` - build the source with optional parameters
- `run(params=None)` - run the source with optional parameters
- `exec(command)` - run a command inside of the container where the source exists
- `cleanup()` - cleanup the container where the source exists

In most cases only `run()` should be used in the test. `build` and `cleanup are called by the project fixture as described [above][project-fixture]. However, I can imagine a corner case where `exec` could be useful.

Both `run` and `exec` return the standard output response from the container.
In other words `exec` will return the response of the command as a string.
`run` will return as a string the output of the source when run with the provided parameters (if necessary).
This can be saved off and used for assertions. (See [pytest assertion documentation][pytest-assertions] for more information.)

Putting this all together a sample test might looks something like the following:
```python
@project_test('my_project_key')
def test_my_script(my_project_key):
    actual = my_project_key.run()
    assert actual.strip() == 'script was run'
```

## Project Keys<a name="project-key">


## Example


[pytest]:https://docs.pytest.org/en/latest/
[pytest-fixture]:https://docs.pytest.org/en/latest/fixture.html
[pytest-fixture-parametrize]:https://docs.pytest.org/en/latest/fixture.html#parametrizing-fixtures
[pytest-assertions]:http://doc.pytest.org/en/latest/assert.html

[project-key]:#project-key
[project-fixture]:#project-fixture

[directory-config-build]:Directory-Level-Configuration#build