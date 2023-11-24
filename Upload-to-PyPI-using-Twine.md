Follow these steps to do the upload eodal to pypi using Twine

1. Step: Install `build`
```bash
pip install build
```
2. Execute `build` in the root of the EOdal repository
```bash
python3 -m build --wheel .
```
3. Upload to pypi (assuming you have configured `pypi` in `~.pypirc`):
```bash
twine upload --repository pypi dist/* --verbose
```

