This document outlines the steps needed to properly release a new version of the VisPy python package.

# Preparation

1. Review github issues and pull requests. Avoid leaving any package breaking issues unresolved.
2. If it exists, review milestone's issues for the new version. Resolve all pre-release issues (code issues, etc).
3. Review documentation and verify accuracy against recent changes.
4. Verify most recent Travis-CI and Appveyor tests completed successfully.

# Update release notes

Releases notes are auto-generated from GitHub pull requests based on labels and the settings in the `.github_changelog_generator` configuration file in the root of the vispy repository. To update the release notes (CHANGELOG):

0. Install [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator) and follow installation instructions for creating a GitHub token for authorized access to GitHub.
1. Run `github_changelog_generator` on the command line substituting the previous version tag and the new version tag name (git tag not created yet):

   ```bash
   github_changelog_generator --user vispy --project vispy --since-tag v0.6.1 --future-release v0.6.2 -o ""
   ```

   Note: If you installed the tool in your user directory the binary `github_changelog_generator` may be located in a directory like `~/.gem/ruby/2.5.0/bin/` (instead of being on your PATH).

2. Copy the text that is output from the above command (except the last line about `github_changelog_generator` generating this output) and paste it to the top of the `CHANGELOG.md` file just below the `# Release Notes` title.
3. Update README with any announcements or major changes
4. Update year range in `LICENSE.txt`
5. Commit these changes.

# Update Documentation

VisPy documentation is currently stored in four total repositories.

1. API Documentation (inline source): http://github.com/vispy/vispy
2. Documentation website source: https://github.com/vispy/vispy-website
3. Example and Demo Images: https://github.com/vispy/images
4. Produced Documentation: https://github.com/vispy/vispy.github.com

These repositories are updated by following the instructions using the `python make` command from the http://github.com/vispy/vispy python repository.

1. Update and upload gallery images, if needed. This will create an `_images` directory.

```
# clean out old images
python make images clean
# recreate images from current state of vispy
python make images gallery
# add, commit, push images to the images repository
python make images upload
```

2. Update API documentation. Currently done manually by looking at the `vispy-website` repository and updating any `autoX` functions that may have changed. See https://github.com/vispy/vispy/issues/113

3. Update `news.rst` with current release, making sure it includes a link to point to the CHANGELOG.md file on GitHub. Only the newest release should need to include a link to the release notes. Example:

   :2019/11/04: **Release!** Version 0.6.2 (`Release Notes <https://github.com/vispy/vispy/blob/master/CHANGELOG.md>`_)

4. Commit and push these changes in the `docs/` directory to the `vispy-website` repository. Merge them to the master branch of the `vispy-website` repository.

5. Update the doc git submodule for the main vispy repository:

   ```
   cd doc
   git pull origin master
   cd ..
   git add doc
   git commit -m "Update doc submodule"
   ```

# Update vispy.js jupyter widget

Skip if no updates have been made to the vispy.js repository.

1. For any vispy.js changes make sure to update version number in `package.json` accordingly.
2. Run `npm install` (if not done previously) and `npm update` to update `package.json` with newest JS dependencies. Verify with `git diff` that this did not remove backwards compatibility by removing support for older packages (ex. `some_dep: "^1 || ^2` -> `some_dep: "^3.0.0"`).
3. Run `yarn install` (if not done previously) and `yarn upgrade` to update the `yarn.lock` file with newest JS dependencies.
4. Commit `yarn.lock` and `package.json` with most recent changes and `git tag` it.
5. Follow the above instructions for updating the `doc` submodule but performed on the `js` submodule.
6. Update the `_view_module_version` and `_model_module_version` in `vispy/app/backends/ipython/_widget.py` to reflect the version changes of the vispy.js module.
7. Upload the new vispy.js package with npm. From the `js` directory run:

   ```
   npm publish
   ```

8. Verify the new package on https://www.npmjs.com/package/vispy.
9. Commit the updated `js` submodule and `_widget.py` changes to the master branch.

# Update version number

1. Commit and push any changes to the master branch. Wait for tests to pass on all CIs (travis, appveyor, azure, etc).
2. Tag the release and push the tag to GitHub:

   ```
   git tag -a "v0.5.2" -m "Version 0.5.2"
   git push --follow-tags
   ```

   The Azure builds should automatically detect the version number, build wheels and an sdist package, and upload them to PyPI.
3. Verify completed Azure builds and new release on PyPI: https://pypi.org/project/vispy/
4. From your local master branch, create a new maintenance branch for new major or minor versions:

   ```
   git checkout -b maint/X.Y
   ```

   Or switch to the existing maintenance branch for bug fix releases:

   ```
   git checkout maint/X.Y
   ```

5. Merge master in to the branch, if needed (`git merge master`) and push this branch to GitHub:

   ```
   git push -u origin maint/X.Y
   ```

6. Switch back to the master branch: `git checkout master`

# Upload Documentation

1. Regenerate website. This will create a `_website` directory for the `vispy-website` repository and a `_gh-pages` directory for the `vispy.github.com` repository.

```
# reinstall vispy to rebuild vispy/version.py with setuptools_scm
# if you don't do this the version number will be wrong in the docs
pip install -e .
# generate the html
python make website html
# show the website locally
python make website show
# upload the changes to the pages repository (pages repository only)
python make website upload
```

# Create a GitHub Release

Make a release on GitHub for version `vX.Y.Z` via the GitHub interface (this triggers a Zenodo DOI update and tags automatically; follow existing releases for consistent naming)

# Update Zenodo tarball

1. See https://doi.org/10.5281/zenodo.592490
2. It *should* update automatically with the GitHub release.

# Update conda-forge package

1. See https://github.com/conda-forge/vispy-feedstock
2. The conda-forge bots should automatically create a new pull request when a release is detected on PyPI. This may take an hour or so to get discovered. The recipe maintainers (which should include Vispy core developers) will merge this pull request, if all tests have completed.
3. After merge the packages will get built from the master branch of the feedstock and uploaded to the anaconda [conda-forge channel](https://anaconda.org/conda-forge/vispy). Depending on the time to build the package (not very long), it can take an addition 60-120 minutes for all package indexes to be updated for users to see the vispy package available with their local conda package managers.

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

VisPy supports Python 3.x on Linux, Mac OSX, and Windows. VisPy's heavy use of the GPU means that users will need to have modern and up-to-date video drivers for their system. VisPy can use one of many backends, see the documentation for details. Due to the large refactor of VisPy, users of the previous 0.4 release will likely have to change their code.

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