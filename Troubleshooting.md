If you have problems installing or running Iris, we have provided two help scripts that can assist you in examining your environment. It is assumed that you have followed the instructions in the [setup instructions](https://github.com/mozilla/iris/wiki/Setup) and have run the bootstrap script successfully. 

If you have been able to get that far, but still experience errors in Iris, start by running the script for [system troubleshooting](https://github.com/mozilla/iris/wiki/Troubleshooting#system-troubleshooting). If problems persist, continue with the script for [Iris troubleshooting](https://github.com/mozilla/iris/wiki/Troubleshooting#iris-troubleshooting). 

<hr>

### System troubleshooting

1. Follow the [setup instructions](https://github.com/mozilla/iris/wiki/Setup) exactly. The bootstrap script must be run in order for all project dependencies to be installed. 
2. Run the bootstrap script again and reboot.
3. Run the bash help script located in the root of the project:
```
cd ~
cd iris
cd tools
./platform_check.sh
```
4. Look for any errors in red that indicate a system misconfiguration and correct them.

### Iris troubleshooting

1. Close all instances of Firefox on your system before running Iris.
2. Make sure keys such as capslock, numlock, and scroll lock are not toggled on.
3. Review the [setup document](https://github.com/mozilla/iris/wiki/Setup) and make sure you've made any system-specific configurations required for your platform.
4. With a new terminal instance, follow the command-line instructions in the [setup document](https://github.com/mozilla/iris/wiki/Setup) to create your virtualenv. 
```
cd ~
cd iris
pipenv install
pipenv shell
```
5. Once you have successfully set up the virtualenv, run the project help script:<br>
```
cd tools
python project_check.py
```
6. Look for any errors in red that indicate a misconfiguration. 

**Some things you can do if you get errors in this script:**<br>
* Exit the virtualenv by typing `exit` and set up the virtualenv once again.
* Restart your terminal and/or computer.
* Update to the latest version of Iris via `git pull` and try the above steps again. 
* Delete the local clone of Iris and start over.
