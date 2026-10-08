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