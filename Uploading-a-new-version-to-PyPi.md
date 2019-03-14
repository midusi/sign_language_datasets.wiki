* Prepare the new version:
    * Choose a new version for the package.  Use [semantic versioning](https://semver.org/) as a guideline for the versioning scheme. Call this $VERSION.
    * Create a new release in github with name sldatasets-$VERSION.tar.gz
    * Change the `version` field in `setup.py` to $VERSION. 
    * Change the `download_url` field to `https://github.com/midusi/sign_language_datasets/archive/sldatasets-$version.tar.gz`
* Upload the package to the Testing PyPi repository and check that it installs correctly:
    * `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
    * create a new venv and activate it
    * `pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple sldatasets`
* Upload the package to the Main PyPi repository and check that it installs correctly:
    * `twine upload --repository-url https://test.pypi.org/legacy/ dist/*`
    * create a new venv and activate it
    * `pip install sldatasets`
    * `python -c 'import sldatasets as sld; sld.get("lsa64)'`