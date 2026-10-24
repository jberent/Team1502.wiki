
# Path Planning libraries

[FIRST Robotics: Path Planning](https://docs.wpilib.org/en/stable/docs/software/pathplanning/index.html) based on WPILib trajectory APIs
* Trajectory support
* Path Weaver
* Choreo

[PathPlanner](https://github.com/mjansen4857/pathplanner)


# PathPlanner

## Installation

## Implementation

## Requirements
NAMING
* Name a path with a Startpos., Defining Factor, Path Number
    * Example: LeftTwoPass1 or CenterGround4
* Name a link with a End, PathName or Location of Pos.
    * Example: EndLeftTwoPass1 or RightClimbPos 

DO
* Make plans for the nameing convenes at the beging of the season
* Put everthing in folder. Each auto has a folder.

DO NOT
* Don't duplicate path
* Don't put version number on anything. Example Week1CompAuto
* Don't put auto in robot container until it is ready to test.

## Robot Code

PathPlanner autos are sent to the robot via the 'deploy' folder:
* src\main\deploy\pathplanner\autos
* src\main\deploy\pathplanner\paths
* src\main\deploy\pathplanner\navgrid.json
* src\main\deploy\pathplanner\settings.json

Named Commands are registered in RobotContainer.java  
e.g. `NamedCommands.registerCommand("climberExtend", new InstantCommand(climber::setClimberOut));`

"Registering" the commands is how PathPlanner can execute the subsystem commands in the script.
Note the dependency on a "magic-string", could cause problems with updates/deletions as well as mis-typing.

Autos are registerd in PathPlanner via  
e.g., `new PathPlannerAuto("LeftOnePassGrab");`


```java
  private final SendableChooser<Command> autoChooser; 
    
  autoChooser = AutoBuilder.buildAutoChooser();

  public Command getAutonomousCommand() {
    return autoChooser.getSelected();
  }
```

control the autonomous behavior with your own command while still leveraging PathPlanner’s integration and triggers.
```java
PathPlannerAuto auto = new PathPlannerAuto(myCustomAuto, new Pose2d());
auto.addTrigger(new PathPlannerAuto.TriggerActivePath("myPathName"));

```