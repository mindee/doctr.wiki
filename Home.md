Welcome to the doctr wiki!

## Maintainer notes
### Release process
- Check that the versions in setup.py & .conda/meta.yaml are correct
- Create a release on Github where the name and especially the tag matches the version specified in setup.py (e.g.: v0.11.0)
- After releasing apply post-release modifications ref.: https://github.com/mindee/doctr/commit/251aa22bdcac263767c6957c8f18c18bb2d20ffe

Then build the conda package and upload to anaconda:
```
conda build purge
conda build purge-all
rm -rf conda-dist/
BUILD_VERSION='X.Y.Z' python setup.py sdist
mkdir conda-dist
conda-build ./conda/ -c pytorch --output-folder conda-dist
ls -l conda-dist/noarch/*conda

## Training process
### Classification & Orientation

- default config (`batch_size` adjusted to machine capacity)

### Recognition

- default config (`batch_size` adjusted to machine capacity)

### Detection




anaconda upload conda-dist/noarch/*conda -u mindee
```