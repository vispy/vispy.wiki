This document outlines the steps needed to properly release a new version of the VisPy python package.

# Preparation

1. Review github issues and pull requests. Avoid leaving any package breaking issues unresolved.
2. If it exists, review milestone's issues for the new version. Resolve all pre-release issues (code issues, etc).
3. Review documentation and verify accuracy against recent changes.
4. Verify most recent Travis-CI and Appveyor tests completed successfully.

# Update Documentation

VisPy documentation is currently stored in three total repositories.

1. API Documentation (inline source): http://github.com/vispy/vispy
2. Documentation website source: https://github.com/vispy/vispy-website
3. Produced Documentation: https://github.com/vispy/vispy.github.com

These repositories are updated by following the instructions in the http://github.com/vispy/vispy python repository with the command `python -m make website html`.

# Generate PyPI release bundles

VisPy is currently only released as a source tarball (wheels are not available yet).

TODO

# Update conda-forge package

TODO: Create VisPy conda-forge package
TODO: Describe conda-forge PR process

# Update Debian packages

TODO: Instructions, who is responsible?

# Notify various mailing list

TODO: Which mailing lists? Numpy, Scipy, matplotlib, reddit.com/r/python?
TODO: Email template?