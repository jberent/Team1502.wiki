# Getting Started with VSCode

1. Install VSCode from WPIlib
2. Start VSCode
3. Click on the REPO icon or the "Clone Git Repository" link on the "Get Started" page
  a. Click `Clone Repository` button if needed
  ![VSCode clone](coding-section/vscode-images/howtoclone.png "VSCode start clone")
4. Paste the url `https://github.com/frcteam1502/GAME.git` into the input field, press enter
   ![VSCode url go](coding-section/vscode-images/howtoclonego.png "VSCode paste url and go")
5. Select the root folder that the new git repository will go into, e.g. select "repos" and the clone will go into "repos\GAME"

# Start a New Project with WPILib
* Find and click on <W> logo, or press `ctrl+shift+P` and type "wpi" to filter on WPILib commands
* Select "WPILib: Create a new project"
* Fill in the information, e.g., ![WPILib: Create a new project of type Command Skeleton](coding-section/vscode-images/new-project.png)

# git init
If using git, 
* open the terminal window (WPILib probably already opened it) with quake-mode hot key of `ctrl+backtick` (backtick is on the key next to "1")
* type `git init`
* type `git add .` to add all the files in your robot project (technically, the files are "staged" in git, you can pick and choose what files you want to commit by staging or unstaging them)
* may want to address any warnings before commiting, e.g., "LF will be replaced with CRLF" means we have unix-style line-endings in our code. You can open each file in the editor and click on the `LF` lower status bar and change it to windows-style `CRLF`
* type `git commit -a -m "first commit"` to commit all the staged files with a commit message for all posterity.
