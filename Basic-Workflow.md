Iris can be invoked in several ways, depending on your workflow. 

For all use cases, follow the instructions in the setup document to enable the virtualenv.

One important note: 
Running Iris on your primary machine can be very risky, as it takes over keyboard and mouse input while active. In addition, if Iris detects an open instance of Firefox on screen, this may interfere with core Iris logic and cause it to fail. If you do develop or deploy Iris, be aware of this and close any active applications.

Developing Iris
   * You can use the Control Center to launch and run Iris in a visual manner. This is done by default when invoking iris. 
   * You can use command-line arguments for more low-level control over Iris. This will cause Iris to skip the Control Center and immediately run tests.

Deploying Iris 
   * If this is to be done via a script, cron job, or other mechanism, you will need to adjust the command line arguments to prevent the Control Center from launching. One simple way to do this is to specify the desired build you wish to test, e.g. iris -f beta. 
   * If you are invoking Iris in a cron job, special consideration will be needed so that the shell commands are properly executed in your script. In this case, replace use of pipenv shell with pipenv run iris [args].


Email and Test Rail reporting
   * Iris can be made to report results to an email address, as well as update a Test Rail run. Details of how to set up reporting are TBD.

Iris and virtualized environments
   * Iris may be used in a desktop virtual machine, such as VMware or VirtualBox. However, due to various issues with screen resolution, video drivers, key handling, and font sizes, the behavior can be unpredictable. It is not recommended for this reason.
   * Iris is not currently able to be used in other types of virtualized environments, such as Docker images or some CI systems, due to issues with virtual screens and keyboards. If you are able to make this work, please get in touch and share your success story.