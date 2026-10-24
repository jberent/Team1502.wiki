
# COMPETITION REQUIREMENTS
1. REQUIREMENT: Our base robot code for [base chassis design](https://docs.google.com/document/d/1gZPpHDMHjRWXw2l_y973VmvqZLkjPgzW_KkoN48-Sy4/edit?usp=sharing) will be complete before kickoff in compliance with rule **R303** as prescribed in latest [Game Manual](https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf)
    * ***R303 Create new designs and software, unless they’re public.** ROBOT software and designs created before Kickoff are only permitted if the source files (complete information sufficient to produce the design) are available publicly prior to Kickoff.

    Compliance shall be achieved in the following manner:
    * Our robot source files shall be public and available via GitHub
    * Our robot source files shall be advertised
    * Our robot source files shall be used on testing/prototyping bots only



# SOURCE CONTROL
1. REQUIREMEMT: Maintain a source repository with revision history
1. REQUIREMEMT: ['git'](Source-Control#git) shall be our source control system
1. REQUIREMEMT: ['GitHub'](Source-Control#github-integration) shall host our source control repository
1. REQUIREMEMT: The current branch and commit shall be recorded on the robot and in the data when being deployed

# ROBOT CODE
1. REQUIREMENT: WPI's version of [Visual Studio Code](wpilib#wpilib-vscode) ("vscode") shall be our code editor 
1. REQUIREMENT: WPI's version of [Visual Studio Code](coding#getting-started-with-vscode) ("vscode") shall be our code editor 
1. REQUIREMEMT: Robot code shall contain a [Robot Configuration](configuration)
1. REQUIREMEMT: Robot code shall be tested
1. REQUIREMEMT: Robot code shall run the 'periodic' in less than 20ms
1. REQUIREMEMT: Robot code shall keep heap allocations small during 'periodic'
1. REQUIREMEMT: Robot code shall avoid anti-patterns (speghetti-code, tight-coupling)
1. REQUIREMEMT: Robot code subsystems and classes should focus on one responsibility
1. REQUIREMEMT: Robot code subsystems shall provide `Commands` to execute the behavior the subsytems is reposible for
```
\src
    \main\java\frc
        \swervedrive
            \chassis
            \gyro
        \vision
            \cameras
            \cameras
        \arm1
        \arm2
        

        \commands
        \subsytems
            \subsytem1
            \subsytem2
    \test\java\frc
        \subsytem1 - tests
```

## Java
1. REQUIREMEMT: [Java](java) shall be our robot programming language
1. REQUIREMEMT: Robot code shall follow Java programming conventions
1. REQUIREMEMT: Robot code shall be formatted properly to enhance readability and ease code inspection
1. REQUIREMEMT: Robot code shall have useful comments to help programaers know what is important about the code they are using

# ROBOT CONFIGURATION
1. REQUIREMEMT: A current [Robot Configuration](configuration) will be maintained at all times
1. REQUIREMEMT: The *Robot Configuration* will be portabled and adaptable for deployment on all of our available competition/testing/programming robot platforms


## ELECTRONICS
1. REQUIREMENT: An [Inventory](configuration#information-in-the-model) of robot parts will be maintained from which our *Robot Configuration* will be built.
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
    * Compressor, PCM
    * Limelight smart camera
    * RaspberryPi - cameras
    * LEDs
## MECHANISM
1. REQUIREMENT: An inventory of common mechanisms will be available to add to the configuration

# DRIVER STATION
1. REQUIREMEMT: Driver Station shall have Systems Check capability
1. REQUIREMEMT: Driver Station shall have offline diagnostic instructions
1. REQUIREMEMT: Driver Station shall have offline robot coding reference material 
1. REQUIREMEMT: Driver Station shall have offline robot coding procedures and examples

# [PathPlanner](Path-Planning#PathPlanner)
1. REQUIREMEMT: Name a path with a Startpos., Defining Factor, Path Number
1. REQUIREMEMT: Name a link with a End, PathName or Location of Pos.
1. REQUIREMEMT: Do make plans for the nameing convenes at the beging of the season
1. REQUIREMEMT: Do put everthing in folder. Each auto has a folder.
1. REQUIREMEMT: Don't duplicate path
1. REQUIREMEMT: Don't put version number on anything. Example Week1CompAuto
1. REQUIREMEMT: Don't put auto in robot container until it is ready to test.

# [Vision](subsystems#vision)
1. REQUIREMEMT: DO Point cameras towards relevent vision targets!
1. REQUIREMEMT: DO Choose a well-defined mounting location
1. REQUIREMEMT: DO Include multiple cameras for different situations
1. REQUIREMEMT: DO Consider using a variety of camera types
1. REQUIREMEMT: DON'T Focus on maximzing FOV
1. REQUIREMEMT: DON'T Mount to a moving location (unless absolutely necessary)
1. REQUIREMEMT: DON'T Design an overly-rigid mount
1. REQUIREMEMT: DON'T Make access for maintenance an afterthought

# [Logging](subsytems#logging)
1. REQUIREMEMT: All inputs will be logged for replay and investigations

# TODO
Elastic
AdvantageScope

Composition of the team
responsibilities

Best practices
Coding
git
Java
accelerated lifecycle
code hygiene
source control, branch, PRs

main

FRC
wpilib - examples, howtos, code library

tdlib
structure of robot program
parts of robot program

Documents v wiki
wiki should live on DS and help with code and electronics issues, e.g., led blink codes

