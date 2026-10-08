
# FRC Programming

Proposal for the "Programming Department" made up of Mentors and Students.

Develop FRC specific DevOps led by Student Lead(s) and facilitated by Mentors.

The velocity of work needed to be ready for competition does mean structure and communication, the style or which will probably change in the various phases of the season.

Decisions that may have adverse side-effects (as determined by Students, Mentors, or any other participants of the team) for the Robot team as a whole should attempt to find agreement with interested parties before changes are made.

# Off-Season and Pre-Season

## Off-Season
After the previous season finishes it is time 
* update 1502 lib
* prep laptops
* prep driver-stations

## Pre-Season
This is the time to prepare the programming team for FRC Robot Programming

### Onboarding
New and returning members need to be introduced to the materials, methods, and tools that we will be using for this season
* VSCode
    * WpiLib extensions
    * git/GitHub integration
    * 1502 extensions (personalization, long form commits) ??
* GitHub
    * codespaces ??
    * our `remote` for git
* git
    * git is local
    * .gitignore
    * fetch, merge, add, (stage), commit, push
* java
    * java
    * javac
    * WPILib
    * 1502 lib

### Robot Bootcamp

#### Informational Series
Introduction to existing/available technology/subsystems, including demonstrations if possible
* Swerve Drive
* Limelight
* pneumatics
* sensors
* path-planner


#### Instructional Series
Exploration of pertinent parts of a robot program and the hardware that supports it.
Include coding where appropriate and demonstration when possible
* Anatomy of a Robot
    * roboRIO
    * Radio
    * CAN
    * PDA / PDH
    * 10.15.02.xx network
* Anatomy of a Robot Program
    * Official FRC programming languages
    * Robot.java (Mode: (None), Disabled, Autonomous, TeleOp, Test) (*Simulated)
    * RobotContainer.java
    * CommandScheduler
    * SmartDashboard
    * CameraServer
    * PID tuning
* DevOps
    * Version control (git, branches, local)
    * Team collaboration
    * subsystem isolation (worktrees)
    * best practices
    * test
    * simulation
* Best Practices, Paradigms, and Conventions
    * Java syntax
    * Coding style
        * naming conventions
        * formatting

# Programmer engagement
find out why they are in this department, what do they like, interests
pair program vs. pair test
give responsibilities to individuals, pairs, groups
* team lead(s) - reports to Mentor (Facilitator, Coordinator)
* configuration lead (robot platform configuration(s)) - works with Controls
* status lead - 
* test lead - reports to lead
* merge manager

# FRC Programming
This is like industrial programming, but because of the time frame for completion PLUS the scattered work hours, shared laptops, unpredictable availability, and (lack of) professional attitude and abilities
* there are short but distinct stages where one way of (e.g., version control) do not seem to have a one-size-fit-all solution.

git does not fit the initial phases very well, since there isn't a main line and students will prefer to work on parts in isolation and there isn't any easy way to do proper merging.

FRC programming is like industrial programming because reliability, reproducibility, and precision is very important. How do we get that:
* unit test
* simulated test
* live testing
* data logs, log analysis
* performance analysis
    * use lights/LEDs (or other visuals that can be recorded) to indicate what the program is doing on the robot while doing autonomous or making decisions, etc.

## rough plan
<details><summary>Use worktrees to make branches visible</summary>
 students new to git tend to think of branches as similar to google drive folders
</details>

### worktrees
make git worktrees so there are actually folders for different branches
* robot/base -- a basic base of all robot
* robot/main (or robot/1502 or whatever) -- at some point our competition bot
* robot/dev -- a combination all robot subsystems
* subsystem/base -- a base for working on a subsystem in isolation
* subsystem/*name* -- an isolated subsystem under development/testing
* subsystem/*user/*name* -- an isolated subsystem under personal development/testing
* configuration/hardware -- the configuration of all robot + test-beds

## Coding
The 2 (+1) supported languages:
* Java
* c++
* LabView

## Areas of Focus
* Game Strategy

# Devops
Automate with scripts, extensions, ??
* Add commit, tags, etc., to `DEPLOY`


when config changes:
`frc update-configuration`
* `configuration/hardware> git merge robot/base` 
* `robot/base> git merge configuration/hardware`
* `subsystem/base> git merge configuration/hardware`
* or `subsystem/base> git merge robot/base` 

Subsystems
`frc create-subsystem name`
`frc test-subsystem name`

Acceptance Test
`frc merge-subsystem name`
Add subsystem to dev
* `subsystem/name> git checkout -b subsystem/dev/name/` 
* `subsystem/dev/name> git merge robot/dev` 
* `robot/dev> git merge subsystem/dev/name`

Controllers
`frc create-controller name`
`frc test-controller name`
