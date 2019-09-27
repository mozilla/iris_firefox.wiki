NOTE:
<br>
This document is now outdated. You should not need new instructions to run the project when we land the changes. You should be able to use the original setup document and it should work exactly the same. 

Keeping this document here for the meantime in case we need to change our mind.

<hr>





These are the setup instructions for the Iris core package work, as tracked in #3875. Eventually these will replace the existing instructions.

**Mac/Linux:**

1. You should delete any previous virtualenv and cache.
```
$ pipenv --rm
$ pipenv lock --clear
```
* Install the virtualenv.  
```
$ pipenv install
$ pipenv shell
```
* Set environment variables.
```
$ export PYTHONPATH=$PWD
$ export IRIS_CODE_ROOT=$PWD
```
2. Run a basic test that only accesses the Iris API and nothing else. (optional)
```
$ api-test
# Watch your mouse move in a square formation
```
3. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
4. Open the Control Center.
```
$ iris -k
```

**Windows:**

1. You should delete any previous virtualenv and cache.
```
$ pipenv --rm
$ pipenv lock --clear
```
* Set environment variables
```
$ setx PYTHONPATH %CD%
$ setx IRIS_CODE_ROOT %CD%
```
2. Close and reopen terminal for the above to take effect.

3. Create the virtualenv.
```
$ pipenv install
$ pipenv shell
```
4. Run a basic test that only accesses the Iris API and nothing else. (optional)
```
$ api-test
# Watch your mouse move in a square formation
```
5. Run a Firefox test
```
$ iris firefox -t basic_mouse_functions
```
6. Open the Control Center.
```
$ iris -k
```
