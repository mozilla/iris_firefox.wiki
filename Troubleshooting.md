This page is divided into two main sections - [system troubleshooting](https://github.com/mozilla/iris/wiki/Troubleshooting#system-troubleshooting) and [Iris troubleshooting](https://github.com/mozilla/iris/wiki/Troubleshooting#iris-troubleshooting). More details to be added soon.

<hr>

### System troubleshooting

1. Follow the [setup instructions](https://github.com/mozilla/iris/wiki/Setup) exactly. The bootstrap script must be run in order for all project dependencies to be installed. 
2. Run the bootstrap script again and reboot.
3. Run the bash help script located in the root of the project at `/tools/help_script.sh`.
4. Look for any errors in red that indicate a system misconfiguration and correct them.

### Iris troubleshooting

1. Close all instances of Firefox on your system before running Iris.
2. Make sure keys such as capslock, numlock, and scroll lock are not toggled on.
3. Review the [setup document](https://github.com/mozilla/iris/wiki/Setup) and make sure you've made any system-specific configurations required for your platform.
4. With a new terminal instance, follow the command-line instructions in the [setup document](https://github.com/mozilla/iris/wiki/Setup) to create your virtualenv and to run Iris. 
5. Coming soon: Python help script.
