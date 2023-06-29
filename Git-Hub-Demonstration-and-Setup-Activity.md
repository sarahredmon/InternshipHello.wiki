# GitHub Demonstration
> Note: Where the instructions say "Terminal," you can use the terminal window within Visual Studio Code.
## Create a github account
> Note: This portion of the activity is already completed
1. Visit [github.com](https://github.com/join) and follow the instructions there to create an account on github. (You may use your linkblue@uky.edu email address if you will only use it for school related things, or)
2. Send your username to Darren via Microsoft Teams
## Create a repository on GitHub
> Note: This portion of the activity is already completed
> Note: Repositories can be made locally and then put on github, but for our purposes, this way will be easier.
1. Click "New" to create a new repository
2. Make sure your account is set to "Owner," and type "InternshipHello" as the Repository Name
3. (Optional) Add a description to the repository.
4. If you have the option, choose "Public" for the repository
5. Check the box for "Add a README File"
6. Select "None" from the "Add .gitignore" dropdown (We will add a .gitignore later)
7. Select "None" from the "Choose a license"
8. Double-check all of the values in the form and click "Create Repository"
## Add Darren as a collaborator to your repository
> Note: this portion of the activity is completed
1. Go to the settings tab on the repository
2. Click on "Collaborators" from the Access section of the left-hand menu
3. Click "Add people" from the Manage Access section
4. Type "Darren-Powers" in the search bar, select me, and then click "Add as Collaborator"
## Check git version on your computer
1. Open Terminal
2. Type `git --version`
    - If git is already installed on your machine, you are ready to start the activity
    - If it is not, you will get an error message.  You will need to install git.
## Install git on your computer
> Note: Some Mac computers ship with the latest version of git pre-installed.  X-Code (the IDE used to create iOS apps) includes git as part of its installation bundle. Please check to see if git is installed (see above) before re-installing git.
1. Visit [github's installation guide](https://github.com/git-guides/install-git) or [git-scm's installation guide](https://git-scm.com/download/mac)
2. Install git using the most appropriate method for your situation
## Add your GitHub account to git on your mac
1. Add your username to the global configuration for your mac's git installation. Type `git config --global user.name "Your GitHub Account Name"`
2. Add your account email address to the global configuration as well. Type `git config --global user.email "Your GitHub Account's Email Address"`
3. To prevent having to type your password each time to commit, you can use mac's keychain to help.  I don't have a lot of experience with this (I usually just typed my github password each time I needed to commit.) but it appears you can set up your osxkeychain by typing `git config --global credential.helper osxkeychain` [Note that if that doesn't work, I recommend that you do some googling to find a better solution]
## "Clone" your "InternshipHello" repository to you local computer
1. in Terminal, navigate to the folder where you would like your repository to be saved
2. On GitHub's web interface, click on the "<>Code" button and copy the https url value. (There is a "copy url" button to the side to make this easier)
3. in Terminal type `git clone ` followed by the URL you copied from Github, and then press enter. (example: `git clone https://github.com/Darren-Powers/NonworkingExample.git`)
4. After a few moments, the repository will be copied down from GitHub to your local computer, so that you can work with the code.
## Create a .gitignore file
1. in Terminal, make sure you are in the root of your repository (the directory/folder with README.md and your project's .sln file)
2. Type `dotnet new gitignore` to automatically generate a .gitignore file
## Make your first commit (and push)
> Note: Please make sure you have successfully created your .gitignore before proceeding.
1. In Terminal, in your repository's root, type `git status` to see what has changed in the repository since the last commit (you should see a list of files including .gitignore)
2. Type `git add .gitignore` to add the gitignore file to your commit
3. Type `git commit -a -m "first commit; add gitignore"`
    - `commit` is the process of "checking in" saved changes in your work, creating a checkpoint that you can roll back to if need be
    - the `-a` flag means to go ahead an add all changed, tracked files into the commit without manually choosing which changes to commit (it's very helpful)
    - the `-m` flag means to include the "commit message" within the commit command (so you don't have to create your commit message in terminal's text editor)
    - the message must be included within double quotes following the `-m` flag
4. Type `git push origin main` to "push" your current branch (i.e., main) from your local computer to GitHub.

## Helpful Links
- [Install git on mac](https://github.com/git-guides/install-git)
- [GitHub Documentation](https://docs.github.com/en)
- [General git documentation](https://git-scm.com/docs)