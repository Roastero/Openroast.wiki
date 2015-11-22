Packaging python applications in general is rather flaky, and Openroast is no exception. The steps below are known to work at the time of writing. Run the following commands from the base Openroast directory.

## Mac
```
pip3 install cx-freeze
python3 setup.py bdist_mac --qt-menu-nib=/usr/local/Cellar/qt5/5.5.1_1/plugins/platforms/
cp -r build/Openroast-X.X.X.app/Contents/MacOS/lib/* build/Openroast-X.X.X.app/Contents/MacOS/
python3 setup.py bdist_dmg
```

## Windows
```
pip install cx-freeze
python setup.py bdist_msi
```