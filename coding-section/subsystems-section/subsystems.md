`Subsystem` is an interface in wpiLib

We normally model any hardware that the robot code is controlling as a "Subsystem".

Subsystems should be fairly self-contained and be responsible for one section of hardware.

Subsystems can be anything that run during the robot `periodic()` cycle.

* Drives - Swerve, Mecanum, differential
* Pneumatics
* Motors
* End Effectors
* Vision
* PathPlanner

# VISION
## [Requirements](Requirement-Document#Vision)
DO
* Point cameras towards relevent vision targets!
* Choose a well-defined mounting location
* Include multiple cameras for different situations
* Consider using a variety of camera types

DO NOT
* Focus on maximzing FOV
* Mount to a moving location (unless absolutely necessary)
* Desing an overly-rigid mount
* Make access for maintenance an afterthought

[Beyond the Coprocessor: Lessons in Vision & Localization](https://www.youtube.com/watch?v=jdWWU6gDu5U)

# LOGGING
## [Requirements](Requirements-Document#Logging)
## AdvantageKit
[FRC Log Replay and Simulation](https://www.youtube.com/watch?v=8FfwFQcvRmU)