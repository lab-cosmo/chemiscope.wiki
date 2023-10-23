# Making a release

1. Update version number in `package.json` and `python/chemisope/version.py`
2. Commit the new version number & tag `git tag vX.Y.Z`
3. Push the commit & tags `git push && git push --tags`

# Putting the release on PyPI

1. Clean all temporary artifacts `./utils/clean-python.sh`
2. Build the Python sdist and wheel

```bash
pip install build
python -m build . --outdir dist/python/
```

3. Upload sdist and wheel to pypi

```bash
pip install twine
twine upload dist/python/chemiscope*
```

# Putting the release on npm

```bash
npm publish
```