**THIS PAGE IS OUTDATED.**

New version coming soon.

Leaving old information for posterity.


***


For Iris, we are using what we call a "revision" model, which means we encourage people to pair up and jointly work on code together. The goal is faster learning and iteration, and hopefully more test cases.


### Getting set up in Git:

1. Go to the Iris [git repo](https://github.com/mozilla/iris).

2. Click **Fork** to make your own copy.

3. In your local terminal, get your forked code:
```
git clone https://github.com/YOUR_GIT_NAME_HERE/iris
```
4. Then, let's set up a variable to help us work with this repo in the future
```
cd iris
git remote add upstream git://github.com/mozilla/iris.git
```


### Working on the Iris project


First, get into the habit of syncing your local fork to the remote Iris repository before you begin. If you are reading this for the first time and have just forked your code, no need to do these steps right now, because your code is current.
```
git fetch upstream
git checkout master
git merge upstream/master
git push -f origin master
```


1. When you have decided on something to do - such as create a test case - you will be working in a local branch. If it's a test case, maybe name the branch the same as the test case. 

Example: Maybe you are working on a test cased called "dropdown_menus".
```
git checkout -b dropdown_menus
```
2. Create all of your work in this branch.

3. When you are finished, add and commit your changes to your local branch:

4. Push this commit to your remote repo.
```
git push origin dropdown_menus
```
5. Find a review partner (official process TBD) and tell them that you would like them to review your code. Let them know the name of the branch you created, such as `dropdown_menus`.

6. They need to create a branch on their fork of Iris and name it `dropdown_menus`. This is easiest to do from the Github web page for your fork, under **Branch** -> **Find or create branch**.

7. Once they have created this branch, they should respond to you to say that their branch is ready for your code.

8. Go to the Github web page for your forked repo:
```
https://github.com/YOUR_GIT_NAME_HERE/iris
```
9. Look carefully for a link named **Pull Request** and click on it.

10. You will see a page called **Comparing changes** and text indicating "There isn't anything to compare."

11. Look for a link labeled **compare across forks** and click on it.

12. On the left, there is a pull-down menu. Search for your reviewer's fork.

* **base fork: YOUR_REVIEWER_NAME_HERE/iris**

13. On the adjacent pull-down menu, find the branch that they created for you.

* **base: dropdown_menus**

14. Now, in the next pull down menu, find your fork:

* **head fork: YOUR_GIT_NAME_HERE/iris**

15. And finally, find the branch in the last drop-down list:

* **compare: dropdown_menus**

16. You should see a list of code and file changes below. If not, something from the above must be corrected.

17. You should see a green button to create the pull request. 

18. Click it and wait for your reviser to respond.

Your reviser will get a message indicating there is an incoming pull request. They will go to Github, look at the pull request, and should just merge it into their branch `dropdown_menus`. Now, they can download the code locally and work on it. 
```
git pull origin dropdown_menus
```
Once they are done, they will add/commit/push their work back up to their remote repo, and they will repeat steps 8-18. You will get a message indicating that you have a pull request waiting for you.

19. Go to your repo:
```
https://github.com/YOUR_GIT_NAME_HERE/iris
```
20. Click on **Pull requests**. You should see one.

21. Click on this pull request.

22. Click **Merge Pull request** if you want to automatically take these changes. Or, use the Github web interface and examine all of the files and changes that are part of this PR before doing so. 

* If you have any serious problems, and can't accept this PR, this would be a good time to stop and contact the reviser.
* If everything is perfect, then click the green **Merge Pull request** button.
* If you would like to make changes,  then click the green **Merge Pull request** button. 

23. You can continue working on the code by pulling the latest changes:
```
git pull origin dropdown_menus
```
And repeat steps 8-18 until both sides are happy.


### Next steps: Landing your code in the master Iris repo

TBD

