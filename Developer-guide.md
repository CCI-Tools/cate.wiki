# Coding practices

## Environment

We use Python 3.5+ and exploit its features. Developers are encouraged to use the [Miniconda](http://conda.pydata.org/miniconda.html) 64-bit environment. You can create a new development environment by using the `environment.yml` file located in the project root, type `conda create --file environment.yml`. This is also used by RDT to generate our docs, see [Docs on ReadTheDocs](https://github.com/CCI-Tools/ect-core/wiki/Docs-on-ReadTheDocs). 

Don't use any platform-specific features of Python!

## Testing

* We target at 100% code coverage.
* We use `pytest` for testing, to run test with coverage type `py.test --cov=ect test`

## Git

* Not push any code to `master` that isn't backed by one or more unit-tests. 
* Keep `master` unbroken, only push if all test are green. 
* Always create new branches for new experimental API or API revisions. Don't do that on `master`. Merge when branch is ready and reviewed and accepted by the team. Then delete your (remote) branch.


# Coding conventions

## Code style

Read, accept, and adhere to [PEP-8](https://www.python.org/dev/peps/pep-0008/). No discussion needed.

## Type annotations

Use type annotations when it makes sense. It makes sense, when it helps the IDE to point you to coding errors. It makes sense to help other people understand our code. When it makes sense, use type types from the new Python 3.5 `typing` module. However, if you allow a certain function argument to be of multiple types, don't try to construct wild type annotation expressions, because this will reduce the readability of the code again. In this case it is better to provide a reasonable docstring.

## TODO comments

Feel free to use TODO comments in the code on your personal branches, but avoid them on `master`. If you need one, use following format

    # todo (forman, 20160613) - bla bla bla

Ideally, TODO comments are backed by a GitHub issue providing more background info

    # todo (forman, 20160613) - bla bla bla, see https://github.com/CCI-Tools/ect-core/issues/39