# sgRNAble Contribution Guide

## Getting Started

### Cloning Code

To get a copy of the code, clone directly from this Github repository:

    git clone https://github.com/hallamlab/sgRNAble.git

### Installing Dependencies

We recommend using a [Conda](https://www.anaconda.com/) enviornment to manage dependencies and python version, these commands create an enviornment called sgrnable with python version 3.7:

    conda create --name sgrnable python=3.7
    conda activate sgrnable

To install dependencies, navigate to the repository root, and run the following command:

    pip install -r requirements.txt

### Directory Structure

The repository root directory contains the project info and setup files. The main source code is located under optimal_guide_finder directory, and tests are located in a separate tests directory.

The Azimuth_Model directory contains code from the [azimuth project](https://github.com/MicrosoftResearch/Azimuth). 

### Running Tests

To run the tests, navigate to the tests directory (to avoid running both sgrnable and azimuth tests), and run the tests using pytest

    pytest

This will automatically locate and run tests located in the directory

## Adding Changes

### Github Issues

To add a new change to the code, first open a new [github issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) for tracking. Add details describing the feature request or bug and add appropriate tags. Assign the issue to the appropriate user and clear up any assumptions in the discussion before contributing any new code.

### Branching

To start working on code changes, create a new branch off of the latest master branch:

    git checkout master
    git pull
    git checkout -b <new-branch-name>

Give your branch a descriptive name relating to the feature or bug. Preferably, feature branches should be prefixed with `feature-` and branches for bug fixes should be prefixed with `bugfix-`.

### Linting

The linter used for code styling and formatting in this project is [pylint](https://pypi.org/project/pylint/). We highly recommend installing and activating linting in your development enviornment:

* [Guide](https://code.visualstudio.com/docs/python/linting#:~:text=Linting%20highlights%20syntactical%20and%20stylistic,that%20can%20lead%20to%20errors.&text=You%20can%20easily%20enable%20and,the%20Python%3A%20Enable%20Linting%20command) for VSCode
* [Guide](https://stackoverflow.com/questions/38134086/how-to-run-pylint-with-pycharm)  for pycharm

Otherwise, you can run pylint as a [command line program](https://pylint.pycqa.org/en/latest/user_guide/run.html)

### Pull Requests

Once code changes are ready to be integrated into master, open a new [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) describing your code changes, and add repository owners as reviewers.

Once code changes are approved, merge changes into master using a [squash commit](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/managing-commits/squashing-commits)

## Release Process

sgRNAble is publicly available to install as a python package from [PyPi](https://pypi.org/project/sgRNAble/) repository through `pip install`.

To release a new version of sgRNAble:

1. Update the package version in setup.py file. Versioning scheme followed is [Major].[Minor].[patch] (ex. 1.0.1). Patch version is updated for fixes, minor version is updated for addition of minor features, and major version should only be updated for major changes in the package.
2. Install [twine](https://pypi.org/project/twine/): `pip install twine`.
3. Create source archive and wheel for package: `python setup.py sdist bdist_wheel`. This should create two new files under a new `dist` directory
4. Check archive was created successfully: `twine check dist/*`. This will check the two new files and should output `PASSED` for both if the command ran successfully.
5. Upload package to PyPi: `twine upload dist/*`. This will prompt for a username and password, check with sgRNAble owners for access if required.
6. Check package was uploaded correctly to [PyPi](https://pypi.org/project/sgRNAble/) by checking version update, and running `pip install sgrnable` to install the latest version.

## Documentation

Documentation is hosted on [Github Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis), and is maintained by repository owners. Ensure any changes to the project that require documentation changes are added to the wiki with the appropriate message.