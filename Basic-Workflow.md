Iris can be invoked in several ways, depending on your workflow. 

**One important note:**
<br>Running Iris on your primary machine can be very risky, as it takes over keyboard and mouse input while active. In addition, if Iris detects an open instance of Firefox on screen, this may interfere with core Iris logic and cause it to fail. If you develop or deploy Iris, be aware of this and close any active applications.

For all use cases below, follow the instructions in the [setup](https://github.com/mozilla/iris/wiki/Setup) document to enable the virtualenv, i.e.: 
```
pipenv install
pipenv shell
iris [args]
```

<hr>

### **Developing Iris**
   * You can use the [Control Center](https://github.com/mozilla/iris/wiki/Control-Center) to configure Iris in a visual manner. This is done by default when invoking `iris`. 
   * You can use [command-line arguments](https://github.com/mozilla/iris/wiki/Command-Line-Arguments:-Quick-Start) for more low-level control over Iris. This will cause Iris to skip the Control Center and immediately run tests.

<hr>

### **Deploying Iris**
   * If this is to be done via a script, cron job, or other mechanism, you will need to adjust the command line arguments to prevent the Control Center from launching. One simple way to do this is to specify the desired build you wish to test, e.g. `iris -f beta`. 
   * If you are invoking Iris in a cron job, special consideration will be needed so that the shell commands are properly executed in your script. In this case, replace use of `pipenv shell` with `pipenv run iris [args]`.

<hr>

### **Email and Test Rail reporting**
   * Iris can be made to [report results to an email address](https://github.com/mozilla/iris/wiki/Generating-email-reports).
   * Test cases in Iris are mapped to Test Rail IDs. To configure Iris to create and update a Test Rail run, edit the `config.ini` file in the root of the Iris repo and search for the section `[Test_rail]`. Enter in your own username, password, and URL. Please note that this is your personal, private information, and as such, this file is not intended to be put in a public repo. To use this feature, you must be comfortable storing your Test Rail credentials in plaintext on your computer. Lastly, it is enabled when the config file has been properly set up, and the `-r` flag has been added to your [command-line parameters](https://github.com/mozilla/iris/wiki/Command-Line-Arguments:-Quick-Start).

<hr>

### **Iris and virtualized environments**
   * Iris may be used in a desktop virtual machine, such as VMware or VirtualBox. However, due to various issues with screen resolution, video drivers, key handling, and font sizes, the behavior can be unpredictable. It is not recommended for this reason. However, we are exploring solutions, and when we establish a standard configuration, we will provide details.
   * Iris is not currently able to be used in other types of virtualized environments, such as Docker images or some CI systems, due to issues with virtual screens and keyboards. If you are able to make this work, please [get in touch](https://github.com/mozilla/iris/wiki/Contributions) and share your success story.