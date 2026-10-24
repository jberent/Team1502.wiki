# Install Tools
## CTRE

[Tuner App](https://apps.microsoft.com/detail/9NVV4PWDW27Z?hl=en-us&gl=US)

## NI

[frc game tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html#show-offline-installers)
  1. Apps & Features - Unistall all NI (2024 trying "products-only")
  2. Update package manager
  3. Trying offline installer

frcteam1502@gmail.com
Team1502dac


## REV
[]
REV Hardware Client Overview - [REV Hardware Client](https://rhc2.revrobotics.com/download/download.html)
Releases · [REVrobotics/REV-Software-Binaries](https://github.com/REVrobotics/REV-Software-Binaries)
  1. Uninstall previous (required?)
  

## FRC

FRC Radio Configuration Utility
AdvantageScope
Data Log Tool
Glass
OutlineViewer
PathWeaver
robotRIO Team Number Setter
RobotBuilder
Shuffleboard
SmartDashboard
SysId


# FRC WIKI

## TODO
* Have wiki installed on driver station
  * How to show it as web page, e.g., so lights flash etc.?
  

# National Instruments
## RoboRIO
winget install balena.etcher

# PathPlanner

https://github.com/mjansen4857/pathplanner/releases

winget install PathPlanner

# Limelight
[limelightvision.io](https://limelightvision.io/)

# PhotonVision

http://photonvision.local:5800/
winget install RaspberryPiFoundation.RaspberryPiImager
$ wget https://git.io/JJrEP -O install.sh
$ sudo chmod +x install.sh
$ sudo ./install.sh
$ sudo reboot now

## Update
s/user/orangepi for orange-pi, just "pi" otherwise

$ scp [jar name].jar [user]@photonvision.local:~/
$ ssh [user]@photonvision.local
$ sudo mv [jar name].jar /opt/photonvision/photonvision.jar
$ sudo systemctl restart photonvision.service

find img, e.g. "C:\Program Files (x86)\National Instruments\LabVIEW 2025\project\roboRIO Tool\FRC Images\SD Images"
use etcher to make SD, put in rio, then *just* use RoboRIO Imaging tool to update the Team Number.
