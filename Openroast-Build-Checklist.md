This is a build checklist to facilitate smooth releases of Openroast.

1. Change version number in modules > gui > AboutWindow.py
2. Update version number in setup.py
4. Build on Windows Roastero Build x64 virtual machine and Roastero Build x86 virtual machine. Start by removing any existing dist and build directories located in openroast > openroast and ```git pull```. Then run the following commands in the Openroast > openroast directory. ```python setup.py bdist_msi```
5. Next, copy the package from Openroast > openroast > dist to the test machine and do both a clean install and an install that overwrites the previous install.
6. Update the release with release notes on the GitHub Repo.
