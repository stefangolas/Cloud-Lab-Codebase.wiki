First, install Git [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

After making sure it works, run `git clone https://github.com/stefangolas/Cloud-Lab-Codebase.git` from the terminal to clone the package into your current directory.

You should now have the Cloud Lab example code on your machine, and are free to view it in a text editor or make changes locally. Make sure to run `cd Cloud-Lab-Codebase` to enter the repo for future steps.

### To get updates:
The repo will hopefully update as users upload their code. To update your local repo, run `git pull origin main`. You should always update your local repo with fresh updates from the main branch before making changes.

### To add your code to the repo:
If you want to add a script you've written to the repo, add the file to your local repo directory and run the following commands:

`git add <script.wl>`
This will add your script to your local staging area. You can run this command multiple times to stage multiple files, or you can run `git add <dir>` to add an entire directory. 

`git commit -m "<Descriptive note>"`
This will commit the changes from your staging area to your local repo. Your changes will now be tracked by Git.

`git push origin main`
This will push the changes you've committed locally to [the main repository, the one hosted at this link.](https://github.com/stefangolas/Cloud-Lab-Codebase). Please be mindful of the rules for interacting with the repo when you run this command.

### Recommended Usage
This is just a fraction of the total functionality provided by Git. It will be very worthwhile to also learn more advanced commands such as `fetch`, `checkout`, `branch`, and many many others.