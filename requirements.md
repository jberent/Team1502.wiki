
# COMPETITION REQUIREMENTS
1. REQUIREMENT: Our base robot code for [base chassis design](https://docs.google.com/document/d/1gZPpHDMHjRWXw2l_y973VmvqZLkjPgzW_KkoN48-Sy4/edit?usp=sharing) will be complete before kickoff in compliance with rule **R303** as prescribed in latest [Game Manual](https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf)
    * ***R303 Create new designs and software, unless they’re public.** ROBOT software and designs created before Kickoff are only permitted if the source files (complete information sufficient to produce the design) are available publicly prior to Kickoff.

    Compliance shall be achieved in the following manner:
    * Our robot source files shall be public and available via GitHub
    * Our robot source files shall be advertised
    * Our robot source files shall be used on testing/prototyping bots only



# SOURCE CONTROL
1. REQUIREMEMT: Maintain a source repository with revision history
1. REQUIREMEMT: ['git'](coding/Source-Control.md#git) shall be our source control system
1. REQUIREMEMT: ['GitHub'](coding/Source-Control.md#github-integration) shall host our source control repository
1. REQUIREMEMT: Tthe current branch and commit shall be recorded on the robot and in the data when being deployed

# ROBOT CODE
1. REQUIREMENT: WPI's version of [Visual Studio Code](coding/wpilib/wpilib.md#wpilib-vscode) ("vscode") shall be our code editor 
1. REQUIREMENT: WPI's version of [Visual Studio Code](coding/coding.md#getting-started-with-vscode) ("vscode") shall be our code editor 
1. REQUIREMEMT: Robot code shall contain a [Robot Configuration](proposals/configuration.md)
1. REQUIREMEMT: Robot code shall be tested
1. REQUIREMEMT: Robot code shall run the 'periodic' in less than 20ms
1. REQUIREMEMT: Robot code shall keep heap allocations small during 'periodic'
1. REQUIREMEMT: Robot code shall avoid anti-patterns (speghetti-code, tight-coupling)
1. REQUIREMEMT: Robot code subsystems and classes should focus on one responsibility
1. REQUIREMEMT: Robot code subsystems shall provide `Commands` to execute the behavior the subsytems is reposible for

## Java
1. REQUIREMEMT: [Java](coding/java.md) shall be our robot programming language
1. REQUIREMEMT: Robot code shall follow Java programming conventions
1. REQUIREMEMT: Robot code shall be formatted properly to enhance readability and ease code inspection
1. REQUIREMEMT: Robot code shall have useful comments to help programaers know what is important about the code they are using

# ROBOT CONFIGURATION
1. REQUIREMEMT: A current [Robot Configuration](proposals/configuration.md) will be maintained at all times
1. REQUIREMEMT: The *Robot Configuration* will be portabled and adaptable for deployment on all of our available competition/testing/programming robot platforms


## ELECTRONICS
1. REQUIREMENT: An [Inventory](proposals/configuration.md#information-in-the-model) of robot parts will be maintained from which our *Robot Configuration* will be built.
1. REQUIREMEMT: The Inventory shall contain, but not limited to the following parts:
    * Part (a custom named part)
    * Motor
    * MotorController
    * GyroSensor
    * SwerveDrive
    * SwerveModule
    * RoboRIO
    * PowerDistributionHub (PDH, PDP, MPM)
    * PowerDistributionPanel
    * Pigeon2
    * DC-DC
    * Radio
    * RadioPowerModule
    * RadioBarrelJack
    * RadioSignalLight
    * EthernetSwitch
    * TimeOfFlight
    * Compressor
    * LimeLight
    * RaspberryPi
    * LEDs

# DRIVER STATION

Composition of the team
responsibilities

Best practices
Coding
git
Java
accelerated lifecycle
code hygiene
source control, branch, PRs

FRC
wpilib - examples, howtos, code library

tdlib
structure of robot program
parts of robot program

Documents v wiki
wiki should live on DS and help with code and electronics issues, e.g., led blink codes
