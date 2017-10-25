This document outlines the steps needed to properly release a new version of the VisPy python package.

# Preparation

1. Review github issues and pull requests. Avoid leaving any package breaking issues unresolved.
2. If it exists, review milestone's issues for the new version. Resolve all pre-release issues (code issues, etc).
3. Review documentation and verify accuracy against recent changes.
4. Verify most recent Travis-CI and Appveyor tests completed successfully.

# Update version number

1. Update `__version__` in `vispy/__init__.py` (X.Y.Z, comment out the dev portion)
2. Update README with any announcements or major changes
3. Update year range in `LICENSE.txt`
4. Update year range in `_website/conf.py` (see Update Documentation section below)
5. Update year range in `_website/_templates/layout.html`
6. Update release notes in `_website/releasenotes.rst`
7. Make a PR for any of the above changes.

# Update Documentation

VisPy documentation is currently stored in four total repositories.

1. API Documentation (inline source): http://github.com/vispy/vispy
2. Documentation website source: https://github.com/vispy/vispy-website
3. Example and Demo Images: https://github.com/vispy/images
4. Produced Documentation: https://github.com/vispy/vispy.github.com

These repositories are updated by following the instructions using the `python make` command from the http://github.com/vispy/vispy python repository.

1. Update and upload gallery images, if needed. This will create a `_images` directory.

```
# clean out old images
python make images clean
# recreate images from current state of vispy
python make images gallery
# add, commit, push images to the images repository
python make images upload
```

2. Update API documentation. Currently done manually by looking at the `vispy-website` repository and updating any `autoX` functions that may have changed. See https://github.com/vispy/vispy/issues/113

3. Update year range in `_website/conf.py` and release notes in `_website/releasenotes.rst` for the `vispy-website` repository. Make sure to make and merge a PR before generating the website in the next step.

4. Regenerate website. This will create a `_website` directory for the `vispy-website` repository and a `_gh-pages` directory for the `vispy.github.com` repository.

```
# generate the html
python make website html
# show the website locally
python make website show
# upload the changes to the pages repository (pages repository only)
python make website upload
```

# Generate PyPI release bundles

VisPy is currently only released as a source tarball (wheels are not available yet).

```
# clear the build and dist dir (if they exist)
rm -r build dist
# build source tarball (created in dist/)
python setup.py sdist
# register metadata for the package on test pypi (if needed)
twine register --repository-url https://test.pypi.org/legacy/ dist/*
# upload new tarball
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
# test that the package is installable in your local test environment
pip install -i https://testpypi.python.org/pypi vispy
```

Verify that everything on `https://test.pypi.org/project/vispy` looks correct. Then upload to the real PyPI:

```
# register metadata for the package (if needed)
twine register dist/*
# upload tarball
twine upload dist/*
```

# Prepare repository for next version

1. Pull origin/master
2. Make a git tag for version `vX.Y.Z`

```
git tag -a 'v0.5.0'
git push --tags origin
```

3. Update `__version__` in `vispy/__init__.py` for the next development release (X.Y.Zdev0)
4. Make a PR for this new version number.

# Create GitHub Release

1. See https://help.github.com/articles/creating-releases/
2. Follow existing releases for consistent naming.

# Update Zenodo tarball

1. See https://doi.org/10.5281/zenodo.592490
2. It *should* update automatically with the GitHub release.

# Update conda-forge package

TODO: Create VisPy conda-forge package
TODO: Describe conda-forge PR process

# Update Debian packages

TODO: Instructions, who is responsible?

# Notify various mailing list

TODO: Which mailing lists? Numpy, Scipy, matplotlib, reddit.com/r/python?
TODO: Email template?