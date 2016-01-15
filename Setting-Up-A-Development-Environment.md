Below is a set of instructions for setting up a development environment on your desired platform. 

## Drivers
Please refer to our wiki page on [installing drivers](https://github.com/Roastero/Openroast/wiki/Installing-Drivers) to ensure you have the appropriate drivers installed.

### General
Currently, the [freshroastsr700 module](https://github.com/Roastero/freshroastsr700) is not in pypi, and therefore cannot be installed with pip. The module is waiting for [Pyserial 3.0](https://github.com/pyserial/pyserial) to be released. This section is currently a work around and will not be necessary once the newest version of pyserial is released. Please install pyserial and the freshroastsr700 module by running the following (use pip instead of pip3 for Windows) before the ```pip3 install -r requirements.txt``` step:
```
git clone https://github.com/pyserial/pyserial.git
cd pyserial
pip3 install --upgrade .
cd ..
git clone https://github.com/Roastero/freshroastsr700.git
cd freshroastsr700
pip3 install --upgrade .
```

### Mac
```
brew install python3 PyQt5 qt5
pip3 install virtualenv
git clone https://github.com/Roastero/Openroast.git
cd Openroast
virtualenv venv -p python3
source venv/bin/activate
pip3 install -r requirements.txt
cp -r /usr/local/Cellar/pyqt5/5.5_1/lib/python3.4/site-packages/PyQt5 venv/lib/python3.4/site-packages/
cp /usr/local/lib/python3.4/site-packages/sip* venv/lib/python3.4/site-packages/
python3 Openroast.py
```

### Windows
Please install the following binaries if they are not already on your system:
- [Python3.4](https://www.python.org/downloads/release/python-343/)
- [PyQt5](http://www.riverbankcomputing.com/software/pyqt/download5)
- [Git](http://git-scm.com/)

Simply pip installing numpy and matplotlib may not work due to specific compiler and visual studio requirements. In order to bypass these requirements, download a pre-compiled version of [numpy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy) and [matplotlib](http://sourceforge.net/projects/matplotlib/files/matplotlib/matplotlib-1.4.3/). Then, navigate to your downloads folder and run ```pip install PackageName.whl```.

Once the above requirements are satisfied, run the following from Powershell.
```
git clone https://github.com/Roastero/Openroast.git
cd Openroast
pip install -r requirements.txt
python Openroast.py
```

### Ubuntu Linux
```
sudo apt-get install git python3-pyqt5 python3-pip libfreetype6 libfreetype6-dev
git clone https://github.com/Roastero/Openroast.git
cd Openroast
pip3 install -r requirements.txt
```

## Fedora Linux
```
sudo yum install python3-devel freetype-devel gcc gcc-c++
sudo pip3 install python-qt5
git clone https://github.com/Roastero/Openroast.git
cd Openroast
pip3 install -r requirements.txt
```