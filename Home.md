# Welcome to Iris!

_**Note:** This project is scheduled to be released to the public in November, 2018. As such, the code and documentation is incomplete and in places, incorrect. Please have patience while we improve this wiki. For any questions, feel free to contact us via [IRC](https://kiwiirc.com/client/irc.mozilla.org:6697/iris)._

<hr>

Iris is a new test suite for Firefox that hopes to solve some common problems related to automated testing. What makes it different from other Firefox test suites is that it uses on-screen bitmap detection as its central logic, with the ability to drive mouse and keyboard to simulate a Firefox user. 

Some basic principles of Iris:

* **Fast.**
  * Rapid test case development.
  * Automates most things in Firefox quickly.
* **Simple.** 
  * Minimal amounts of code needed to get started. 
  * No knowledge of underlying Firefox code required.
* **Flexible.** 
  * Handles complex user interactions.
  * Adapts as Firefox grows. 

This project - built in Python - was inspired by [Sikuli](http://sikulix.com/) and its API. If you've never heard of Sikuli before, it is highly recommended that you view their demos, download their tools, and experiment with it. The concepts learned from Sikuli - and even large parts of their core API - are applicable to Iris.

Like Sikuli, Iris aims to appeal to novice Python programmers, as well as anyone else who wishes to make it better. 

If you are interested in helping with Iris, great! There are three areas of contributions that would help us.

1. **Test cases.** We have a large list of previously manual test cases that we'd like to rewrite as Iris test cases. This is the best way for a new contributor to get an introduction to Iris.

2. **Helper functions.** These are APIs that encapsulate more complex Firefox tasks into simple commands. They can be used by test cases so that they can focus on more specific tasks. This requires a knowledge of Iris test case writing as well as some work on Iris' core Python features.

3. **Core.** This is the base API, test runner, and other code that forms the underlying functionality of Iris. This requires knowledge of the above two items and Python itself.

Contact us via [IRC](https://kiwiirc.com/client/irc.mozilla.org:6697/iris) if you'd like to get involved.   👀