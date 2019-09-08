 **Basics Git Operation:**

Use the following command to install git on Linux:

**`sudo apt install git`**

Then you can use **`git init`** to make a directory into a repository in git(it also can be done on github by “New Repository” button) or **`git clone “URL”`** to clone a repository to the current path. 

After creating a repository, one can start editing a file or code, and then type **`git add .`** , **`git commit -m “description”`** , **`git push`** to push it to the master branch. (Here, if it’s your first using git on the system, it requires your information to login the github account by **`git config —-global user.email “you@example.com”`** and **`git config —-global user.name “Your Name”`**)

**Note!** Once you made any change on the file and have pushed it to the master branch on any computer, you have to use **`git pull`** when you want to edit it based on the last pushed version on the other computer. When changes are made by different people, “pull” will merge several version automatically. One should be careful about that.
