This document outlines the steps needed to properly release a new version of the VisPy python package.

# Preparation

1. Review github issues and pull requests. Avoid leaving any package breaking issues unresolved.
2. If it exists, review milestone's issues for the new version. Resolve all pre-release issues (code issues, etc).
3. Review documentation and verify accuracy against recent changes.
4. Verify most recent Travis-CI and Appveyor tests completed successfully.

# Update version number

1. Update README with any announcements or major changes
2. Update year range in `LICENSE.txt`
3. Update release notes in `_website/releasenotes.rst` (see Documentation instructions below)
4. Make a PR for any of the above changes or push directly to origin depending on changes.
5. Push a new branch `maint/X.Y`:
  - Update `__version__` in `vispy/__init__.py` (X.Y.Z, comment out the dev portion)
  - Maintenance branches for every minor release (X.Y)
6. Wait for CI tests to pass on all CIs (travis, appveyor, etc).
7. Tag the release:

```
git tag -a "v0.5.2" -m "v0.5.2"
git push --follow-tags
```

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

3. Update release notes in `_website/releasenotes.rst` for the `vispy-website` repository. Make sure to make and merge a PR before generating the website in the next step.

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
```

Verify that all bundled data files are packaged in the tarball:

```
tar -tf dist/vispy*.tar.gz | grep vispy/static
```

Which should result in something like:

```
vispy-0.6.0.dev0/vispy/static/
vispy-0.6.0.dev0/vispy/static/extension.js
vispy-0.6.0.dev0/vispy/static/index.js
vispy-0.6.0.dev0/vispy/static/index.js.map
```

Finally upload and test the installation:

```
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
2. Update submodules:

```
cd doc
git pull origin master
cd ..
git add doc
git commit -m "Update doc submodule"
```

3. Make a release on GitHub for version `vX.Y.Z` via the GitHub interface (this triggers a Zenodo DOI update and tags automatically; follow existing releases for consistent naming)
4. Update `__version__` in `vispy/__init__.py` on `master` for the next development release (X.Y.Zdev0)
5. Commit and push to origin/master.

# Update Zenodo tarball

1. See https://doi.org/10.5281/zenodo.592490
2. It *should* update automatically with the GitHub release.

# Update conda-forge package

1. See https://github.com/conda-forge/vispy-feedstock
2. Create a new VisPy package in `conda-forge` with the following steps:
    - Fork the [vispy-feedstock repo](https://github.com/conda-forge/vispy-feedstock).
    - Locate [recipe/meta.yaml](https://github.com/conda-forge/vispy-feedstock/blob/master/recipe/meta.yaml).
    - Update [version](https://github.com/conda-forge/vispy-feedstock/blob/master/recipe/meta.yaml#L1).
    - Update [sha256](https://github.com/conda-forge/vispy-feedstock/blob/master/recipe/meta.yaml#L10) eg. by copying the SHA256 hash from the respective version on [pypi.io](https://pypi.org/project/vispy/0.5.0/#files).
    - Reset the [build number](https://github.com/conda-forge/vispy-feedstock/blob/master/recipe/meta.yaml#L15) to `0`.
    - Initiate a pull request to the [vispy-feedstock repo](https://github.com/conda-forge/vispy-feedstock).
    - The recipe maintainers will merge this pull request, if all tests have completed.
3. After merge the packages are finally build and uploaded to the anaconda [conda-forge channel](https://anaconda.org/conda-forge/vispy). The whole process can be time consuming (1 to 2 days) depending on the load of the CI services.
4. VisPy conda packages are build for linux-64, osx-64, win-64 and win-32 for python versions 2.7, 3.5 and 3.6.

# Update Debian packages

TODO: Instructions, who is responsible?

# Notify various mailing list

General email template:

To: Scipy-Users and python-announce-list and post on vispy mailing list

Subject: ANN: VisPy X.Y released

```
Hi all,

<basic notes and updates>

<small list of changes if it makes sense>

What is VisPy?
--------------

VisPy is a Python library for interactive scientific visualization that is designed to be fast, scalable, and easy to use. VisPy leverages the computational power of modern Graphics Processing Units (GPUs) through the OpenGL library to display very large datasets. Applications of VisPy include:

High-quality interactive scientific plots with millions of points.
Direct visualization of real-time data.
Fast interactive visualization of 3D models (meshes, volume rendering).
OpenGL visualization demos.
Scientific GUIs with fast, scalable visualization widgets (Qt or IPython notebook with WebGL).

See the Gallery and many other example scripts on the VisPy website (http://vispy.org/).

Upgrading
---------

VisPy supports Python 2.7 and 3.x on Linux, Mac OSX, and Windows. VisPy's heavy use of the GPU means that users will need to have modern and up-to-date video drivers for their system. VisPy can use one of many backends, see the documentation for details. Due to the large refactor of VisPy, users of the previous 0.4 release will likely have to change their code.

Links
-----

GitHub: https://github.com/vispy/vispy
Website: http://vispy.org/
Gitter (for chat): https://gitter.im/vispy/vispy
Mailing list: https://groups.google.com/forum/#!forum/vispy

Contributing
------------

Help is always welcome. Feel free to talk to us on Gitter or send in a pull request.

Thanks,
X
```