## System requirements

* Supports Mac, Windows 7/10 and Ubuntu Linux 16.04. 
     - All others are untested, and while they may work, they are not currently supported.
* All instructions assume that Git is already installed.
* **Important:** when running Iris, make sure that no Firefox instances are open or visible, as these will interfere with Iris itself. Also, keep in mind that when Iris is running, it will be commanding all user input, so don't run it while you are actively working on something else.

<hr>

## Mac instructions:

1. Clone the Iris repo.
```
git clone https://github.com/mozilla/iris
cd iris
```
2. Run the Mac bootstrap script.
```
cd ~/iris
./bootstrap/bootstrap.sh
```
3. **Restart** your Mac in order for certain libraries to be recognized.
4. In Preferences, go to Mission Control and change the keyboard shortcut for "Application Windows" to "-", or none.
5. Launch Iris.
```
cd ~/iris
pipenv install
pipenv shell
iris
````
<hr>


## Windows 7 / Windows 10 instructions:

Note: Windows 7 users need to have [Powershell 3](https://www.microsoft.com/en-us/download/details.aspx?id=34595) installed, and not an older version. Install before continuing.

1. Make sure you have Firefox installed, with en-US locale.
2. Launch the terminal.
3. Run the following commands. Note: The script will prompt you to restart the terminal twice. 

```
git clone https://github.com/mozilla/iris
cd iris
bootstrap\bootstrap.sh
```

4. Install project requirements and activate the virtualenv.

```
pipenv install
pipenv shell
```

5. Run Iris.

```
iris
```

<hr>

## Ubuntu Linux instructions:
Note: on Ubuntu Linux, ensure Settings > Displays > "Scale for Menu and Title bars:" is set to 1

1. Launch the terminal and run the following commands.
```
cd ~
git clone https://github.com/mozilla/iris
cd iris
./bootstrap/bootstrap.sh
```
Note: This will take around 10 minutes to download, compile, and install dependencies.

2. Run the following commands to complete installation and launch Iris.
```
pipenv install
pipenv shell
iris
```
<hr>

## Optional: Install Sikuli

If you have never used Sikuli, it is highly encouraged to visit their [site](http://www.sikulix.com/), download their tools, and experiment, as the concepts that Sikuli uses have greatly inspired Iris and will help in learning.

<hr>

## Optional: PyCharm IDE

You can use any IDE that you are comfortable with, but we recommend [PyCharm](https://www.jetbrains.com/pycharm/). 