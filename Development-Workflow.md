# Creating a personal dev branch

### Steps

1. Go to the project-alnus project, in the kanban view. https://github.com/users/JerryJuniorPacalso/projects/4/views/4
2. Click on the task you're going to develop
3. On the right hand side under the development section
![image](https://github.com/user-attachments/assets/bd0f7b64-b4fd-473d-914a-492b190527b7)
4. Click the Create a branch
5. Update the branch name to a simpler one without removing the issue number, e.g. 15-sign-up-screen.
6. Make sure that the selected Repository destination is set to project-alnus
7. Click Create branch
8. Switch your local git repository to the newly created branch with the given command

`git fetch origin`
`git checkout 15-sign-up-screen`

# Checking out project using git

### Pre-requisite

 - Make sure you have git installed

### Steps
1. Open your favorite terminal (powershell, cmd, git-bash)
2. Navigate to your C drive
    - For cmd/powershell `cd \`
    - For git-bash `cd /c/`
3. Create a dev folder
    - `mkdir dev`
4. Checkout the project-alnus repository
    - `git clone https://github.com/JerryJuniorPacalso/project-alnus.git`

# Switching branch in Android Studio

1. Open Android studio
2. Open the project-alnus folder located in C:\dev\project-alnus
3. At the bottom of the screen click on the terminal tab
4. Git checkout the branch you want to use
    - `git fetch origin`
    - `git checkout 15-sign-up-screen`
5. Done, you can now play around your branch without affecting the main branches. Commit to your hearts content.

# Pushing changes to your dev branch using Android Studio

1. After making some changes in your local copy of your dev branch
2. Add the files to your list of changes to be committed. In the terminal tab in android studio. Enter the following command.
    - `git add <specific file>` OR
    - `git add .` -> This will add all files on the current directory
3. You can add files whenever you want before you are ready to commit, when you're ready to commit execute the following commands.
    - `git commit -m "<branch name> - <Enter commit message here>"
    - Some commit message good practice, short and sweet, should be past tense, and refers to the changes on the files
4. Push your changes to the remote branch
    - `git push`

# Merging your changes to the dev branch

After making your changes create a pull request to merge the change in the dev branch

1. Go to the github project of project-alnus https://github.com/JerryJuniorPacalso/project-alnus
2. Navigate to the Pull Requests tab https://github.com/JerryJuniorPacalso/project-alnus/pulls
3. Click on 'New pull request'
4. Select the base branch as dev and the compare branch to your personal branch
5. Click on Create pull request
6. People should review the pull requests being made to the dev branch to address issues or approaches to the user story
7. After reviewing the change can now be tested
8. After testing the change can now be merged to the dev branch

