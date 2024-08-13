# Creating a dev branch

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