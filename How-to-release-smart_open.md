**Release guide**
--------------

1. Check than [latest commit](https://github.com/RaRe-Technologies/smart_open/commits/master) passed all CI
2. Update your smart_open local repo
   ```sh
   git checkout master
   git pull
   ```
3. Run tests with gensim (and smart_open `master` branch)
   ```sh
   mkvirtualenv so-test
   pip install -e .[test]  # for smart_open
   pip install .[test]  # for gensim
   python setup.py test  # for gensim
   ```
4. Run benchmark and compare with previous release (regression testing)  # FIXME
5. Make new branch
   ```
   export RELEASE=X.Y.Z
   git checkout -b release-${RELEASE} master
   ```
6. [Bump version](https://github.com/RaRe-Technologies/smart_open/commit/34f8c39e7c0fd9daeb569ca3139bb8650f712530) in `setup.py` 
   ```bash
   git add setup.py
   git commit -m "bump version to ${RELEASE}"
   ```
7. [Update](https://github.com/RaRe-Technologies/smart_open/commit/27557bc8c3de5bee72988861e3dee3b6087188d9) `CHANGELOG.md`
   ```bash
   git add CHANGELOG.md
   git commit -m "update changelog to ${RELEASE}"
   ```
8. Push all changes with tag
   ```bash
   git checkout master
   git merge --no-ff release-${RELEASE}
   git tag -a ${RELEASE} -m "${RELEASE}"
   git push --tags origin master
   ```
9. Update [release page](https://github.com/RaRe-Technologies/smart_open/releases/), publish it

10.Upload new version on PyPI
   ```bash
   mkvirtualenv pbl
   pip install twine
   python setup.py sdist
   twine upload dist/*
   ```