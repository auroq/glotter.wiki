Glotter uses [pytest] behind the scenes for running tests.
If you are not familiar with [pytest], it may be helpful to learn the basics from their [documentation][pytest].

## Creating a Project Fixture.

A project fixture follows the same basic idea as a fixture in [pytest].
It is used to "provide a fixed baseline upon which tests can... execute." (from [pytest fixture documentation][pytest-fixture])
Fixtures in [pytest] can also be parametrized (see [Parametrizing fixtures](pytest-fixture-parametrize]).
In the case of a project fixture, the "fixed baseline" of the tests is a set of sources that implement a project specified by a ]project key][project-key].

All of this is handled automatically using the `project_fixture` decorator provided by Glotter.

Start by importing the decorator: `from glotter import project_test`.
Then create a fixture function and decorate it with the decorator.
The decorator takes a [project key][project-key] as a parameter. See [below][project-key] for more information.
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

## Writing a Project Test


## Project Keys<a name="project-key">

[pytest]:https://docs.pytest.org/en/latest/
[pytest-fixture]:https://docs.pytest.org/en/latest/fixture.html
[pytest-fixture-parametrize]:https://docs.pytest.org/en/latest/fixture.html#parametrizing-fixtures

[project-key]:#project-key

[directory-config-build]:Directory-Level-Configuration#build