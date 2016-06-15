# Coding practices

## Testing

* We target at 100% code coverage.
* We use `pytest` for testing, to run test with coverage type

    $ py.test --cov=ect test

## Git

* Not push any code to `master` that isn't backed by one or more unit-tests. 
* Keep `master` unbroken, only push if all test are green. 
* Always create new branches for new experimental API or API revisions. Don't do that on `master`. Merge when branch is ready and reviewed and accepted by the team. Then delete your (remote) branch.

# Coding conventions

## Code Style

* Read an adhere to PEP8, https://www.python.org/dev/peps/pep-0008/

## TODO comments

Try to avoid TODO comments on master branch, feel free to use them on your personal branches. If you need one, use following format

    # todo (nf, 20160613) - bla bla bla

Ideally, TODO comments are backed by a GitHub issue providing more background info

    # todo (nf, 20160613) - bla bla bla, see https://github.com/CCI-Tools/ect-core/issues/39