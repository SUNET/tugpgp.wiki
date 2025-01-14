

- Make sure we have all updated changelog file
- Update the version string in `main.qml` too, it is static value for now.
- Update the version string in `pyproject.toml` file in multiple places.

## Linux onefile

- Any new image file should be mentioned in the `pysidedeploy.spec` file.
- `qtside6-deploy app.py` from inside of the `src/tugpgp` directory to build the Linux binary file. Right now we are using `Ubuntu 22.04` system for building.


## For the pypi release

- `flit build --no-use-vcs` will give us the source tarball in `dist/` directory.
- Upload the source tarball to pypi via `twine`

## For Mac

```
briefcase create
briefcase build
briefcase package macOS --identity XXXXX
```

