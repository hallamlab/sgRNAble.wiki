# sgRNAble Contribution Guide

## Getting Started

### Cloning Code

### Installing Dependencies

### Directory Structure

### Running Tests

## Adding Changes

### Github Issues

### Branching

### Linting

### Pull Requests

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