Some notes for developers

## Making a release

The version number needs to be changed at 3 different places: ```setup.py, lightning/__init__.py``` and ```build_tools/conda-recipe/meta.yml ```

## Binary packages

The appveyor system creates windows binary packages (conda, .exe and wheel). Linux packages are created in travis. OSX packages are created in my (Fabian) local machine.

