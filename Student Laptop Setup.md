
The FRC wpilib version of VSCode is installed in Users\Public.
This might be a good place to put robot code as well:
* it is not part of 'OneDrive'
* it isn't tied to a specific user (if laptop is shared)
* a well known folder and year keeps robot code grouped together

Proposed layout:
```
Users
    \
    Public
        \
        FRC


```pwsh
# Install Powershell
winget install --id Microsoft.Powershell --source winget
# close all terminals

# open Terminal, set PowerShell as default

# Install git
winget install --id Microsoft.PowerToys --source winget
```

# Setup git config
```pwsh
git config --global user.name "Student Name"
git config --global user.email "student.name@email.com"
git config --global alias.la "log --graph --oneline --decorate --all"
git config --global core.editor "code --wait"
```
