To tag a new version, make sure your local repository is up to date by pulling from the latest `master` branch.

```
git checkout master
git pull
```

Then update the version string in `setup.py` to the new version and commit your changes.

```
# edit setup.py: emacs setup.py, etc
git add setup.py
git commit -m "Increment version to v<major>.<minor>.<bugfix>"
```

Create a new tag for that commit and push.

```
git tag v<major>.<minor>.<bugfix>
git push
```

Then verify that the launched action runs without error (`Upload to PyPI`) and your new version appears here: https://pypi.org/project/larpix-geometry/#history