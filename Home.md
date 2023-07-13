# Release Instructions

This repository private wiki is intended to detail for the MiningPy developers how to release a new version of the library for public use.

1. Check all [Azure Pipeline](https://dev.azure.com/Iain123/MiningPy/_build) tests are running successfully.
2. Update version number in code and push to repo:
    1. [README.md](https://bitbucket.org/incitron/miningpy/src/master/README.md)
    2. [miningpy/VERSION](https://bitbucket.org/incitron/miningpy/src/master/miningpy/VERSION)
    3. [conda.recipe/meta.yaml](https://bitbucket.org/incitron/miningpy/src/master/conda.recipe/meta.yaml)
    4. [conda.recipe.nightly/meta.yaml](https://bitbucket.org/incitron/miningpy/src/master/conda.recipe.nightly/meta.yaml)
3. Create a release branch for the new version as a record.
4. Deploy to [PyPi](https://pypi.org/project/miningpy/) (pip) using the Azure pipeline: [MiningPy Deploy PyPi](https://dev.azure.com/Iain123/MiningPy/_build?definitionId=11)
5. Deploy to [Anaconda Cloud](https://anaconda.org/miningpy/miningpy) (conda) using the Azure pipeline: [MiningPy Deploy Conda](https://dev.azure.com/Iain123/MiningPy/_build?definitionId=10)
6. Deploy to [Conda Forge](https://anaconda.org/conda-forge/miningpy):
    1. Fetch upstream commits to my personal version of [conda-forge feedstock](https://github.com/iainfullelove/miningpy-feedstock), and pull down to your local machine
    2. Update version number in [recipe/meta.yaml](https://github.com/iainfullelove/miningpy-feedstock/blob/master/recipe/meta.yaml)
    3. From PyPi, get the SHA256 hash of the correct version of MiningPy that was just [released](https://pypi.org/project/miningpy/#files). Paste the SHA256 into the [recipe/meta.yaml](https://github.com/iainfullelove/miningpy-feedstock/blob/master/recipe/meta.yaml)
    4. Make a pull request from my local repo of [miningpy feedstock](https://github.com/iainfullelove/miningpy-feedstock) to the conda-forge repo of [miningpy feedstock](https://github.com/conda-forge/miningpy-feedstock)
    5. After an hour, check the [conda-forge miningpy page](https://anaconda.org/conda-forge/miningpy) on Anaconda cloud has updated to the version that was just released