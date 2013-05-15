## Making a release
* Run tests on python2 and python3 (`python setup.py test`)
* Change version number
* Create a commit for the version
* Create a tag (`git tag -a v0.4 -m '0.4'`)
* Upload to pypi (`python setup.py sdist upload`)
* Push to github (`git push --tags`)