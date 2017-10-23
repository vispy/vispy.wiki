This document outlines the steps needed to properly release a new version of the VisPy python package.

# Preparation

1. Review github issues and pull requests. Avoid leaving any package breaking issues unresolved.
2. If it exists, review milestone's issues for the new version. Resolve all pre-release issues (code issues, etc).
3. Review documentation and verify accuracy against recent changes.
4. Verify most recent Travis-CI and Appveyor tests completed successfully.
5. Update version info in package:
- Update `__version__` in `vispy/__init__.py`
- Update README with any announcements or major changes
- Update year range in `LICENSE.txt`
- Update year range in `_website/conf.py` (see Update Documentation section below)
- Update release notes in `_website/releasenotes.rst`
- Make a git tag for version `vX.Y.Z` and a PR to merge the above changes.

```
git tag -a v0.5.0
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

3. Update year range in `_website/conf.py` for the `vispy-website` repository. Make sure to make and merge a PR before generating the website in the next step.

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

TODO

# Update Zenodo tarball

TODO: https://zenodo.org/record/17869
TODO: Can we just upload a zip/tarball from our own account and say it is a new version or do we need permission for it to be linked?

# Update conda-forge package

TODO: Create VisPy conda-forge package
TODO: Describe conda-forge PR process

# Update Debian packages

TODO: Instructions, who is responsible?

# Notify various mailing list

TODO: Which mailing lists? Numpy, Scipy, matplotlib, reddit.com/r/python?
TODO: Email template?