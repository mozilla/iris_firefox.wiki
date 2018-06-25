## System requirements

* Supports Mac, Windows and Ubuntu Linux.
* Note: on Ubuntu Linux, ensure Settings > Displays > "Scale for Menu and Title bars:" is set to 1
* All instructions assume that Git is already installed.

## Mac instructions:

1. Clone the Iris repo.
```
git clone https://github.com/mozilla/iris
cd iris
```
2. Run the Mac bootstrap script.
```
cd ~/iris
./bootstrap/osx_bootstrap.sh
```
3. **Restart** your Mac in order for certain libraries to be recognized.
4. In Preferences, go to Mission Control and change the keyboard shortcut for "Application Windows" to "-", or none.
5. Run the test suite.
```
virtualenv .
source bin/activate
pip install -e .
iris
````


## Windows instructions:

1. Install Python 2.7
2. Download and install [Tesseract](https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-setup-3.05.01.exe).
3. Download and install [7Zip](http://www.7-zip.org/download.html). 
4. Add the following paths to your system environment variable for PATH:
```
C:\Python27;C:\Python27\Scripts;C:\Program Files (x86)\Tesseract-OCR;C:\Program Files\7-Zip
```
5. You will likely need to restart your computer for the changes to take effect.
6. Lastly, launch the terminal and run the following commands:
```
pip install virtualenv
git clone https://github.com/mozilla/iris
cd iris
virtualenv .
Scripts\activate
pip install -e .
iris
```

## Ubuntu Linux instructions:

1. Launch the terminal and run the following commands:
```
cd ~
git clone https://github.com/mozilla/iris
cd iris
cd bootstrap
./linux_bootstrap.sh
```
Note: This will take around 10 minutes to download, compile, and install dependencies.

2. Run the following commands:
```
cd ~/iris
virtualenv .
source bin/activate
pip install xlib
pip install -e .
iris
```
