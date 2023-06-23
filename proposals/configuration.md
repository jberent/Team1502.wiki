# PROGRAMMING DEPARTMENT
**AREA:** Robot Configuration

**RESPONSIBILITY:** Configuration Specialist

**COORDINATION PARTNERS:** ELECTRONICS DEPARTMENT

# DRAFT PROPOSAL - Hardware Configuration Management

## SUMMARY
Provide aid to programmers for maintaining an accurate model of the robot hardware on the various robotic platforms including, but not limited to:
* The competition bot
* test bot(s)
* test board(s)
* training assemblies (that use a roboRIO)

in order to develop in parallel and/or in isolation in such a way as the code is easy to migrate from platform to platform, as desired.

## Justification

### Importance of Synchronous Configuration Control for Code and Hardware
Keeping robot code in sync with actual hardware configuration is crucial for proper operation and is worthy to be a responsibility assigned to an individual or team to communicate with the Electronics team and keep the codebase up-to-date.

### Importance of Portable Code
A robot program needs to know things like CAN IDs in order to communicate
with the devices and perhaps other things like PDP channel for monitoring power usage. It is advantageous to be able to work on a new feature/subsystem in isolation on a test robot or board that may have IDs, ports, and channels assigned differently than the (future) competition bot. Once completed, it would be safest to merge it into the main codebase in its entirety without being concerned with configuration specifics.

Using coding conventions or other methods, it could be possible to make 1502 libraries that evolve over time (and accumulated knowledge of the hardware) in such a way that the code can be "constructed" in a plug-n-play manner to support each year's specific challenges.

# CONTENT
The intent is to maintain Robot Configuration Model(s) within our codebase, such that competition-code, test-code, etc., is portable between the different hardware platforms when possible to reduce friction when developing, testing, and merging the code. In other words, the code is platform agnostic and when a programmer deploys code it should run without modification and won't need to be modified in order to be incorporated into the current *official* code release.

## INFORMATION IN THE MODEL
The information in the model in intended to support:
* communicating with a device
* initializing objects with the proper type and operating parameters
* initializing code with accurate physical parameters such as physical dimensions, weight, orientation and location or other physical properties that could be used improve code performance
* testing a device and gathering information
* testing and simulating code with a device before deploying it to the platform
* monitoring and adjusting power usage

The Robot Configuration Model will contain information including, but not limited to:
* the Device Category (e.g., MotorController, Accelerometer, Gyro, etc.)
* the Device Manufacturer (e.g., REVRobotics, CTRElectronics, etc.)
* the Device (e.g., MotorCANSparkMax, CANcoder, Pigeon2, etc.)
* a Device Power Profile (e.g., power, peak-power)
* the Device CAN ID
* the PDP channel, if applicable
* the PDP Fuze Amp rating
* applicable ports and IP addresses
* the Radio name

The main purpose of the model is to provide information to the Robot Program, but it is also likely to be able to provide "reports" such as a tables or diagrams that can printed out be verified by Electronics to be accurate and included in the pit or elsewhere to identify, communicate, and fix problems as they occur.

## Useful Conventions
Taking into account what kind conventions would be useful to the Electronics and other teams involved in planning and construction, the Robot Model would potentially benefit from standard conventions for:
* CAN ID numbering system
* Radio naming
* Device (nick-)naming based on location, functionality, sub-group, etc.

### CAN ID
The objective is to reduce the need to assign IDs when the default is available and to have a consistent method when an ID must be assigned. This is intended to reduce bookkeeping tasks and simplify programming.

The part of the ID that we assign is just 6-bits of the entire ID and is only needed to number non-unique devices.

SIMPLIFIED CAN
* CAN ID = 0 for any single unique device (type+manufacturer)
* CAN ID = even for main device in device-pairs
* CAN ID = odd for auxillary device in device-pairs

Establish conventions for typical configurations (e.g., tank drives, swerve drives, etc) of multiple devices based on location or use.

Using a swerve-drive as an example, treat each combination of motors and encoders as a "module" and decide on a name and numbering scheme, for instance:
* Module 1,2,3,4 clockwise around the robot perimeter
* Module-Front-Left, Module-Front-Right, Module-Rear-Left, Module-Rear-Right

It is fairly arbitrary (start at 0 or 1, call it rear, back or south, ad infinitum), so that is why a convention helps. Programmers often start at 0 instead of 1 so in the sample below uses the following convention:
```
SWERVE-MODULE-0-DRIVE
SWERVE-MODULE-0-TURN
SWERVE-MODULE-0-ENCODER
```

### Radio Names

### Device Names

# PROGRAMMING CONFIGURATION

## Configuration Programming Template

### Sample from "2023 - CHARGED UP"
NOTE: The best way to program this and present it to programmers in a reusable and understandable manner is an open area of research.

The sample divides the model into three parts:
* Structure -- logical/physical/electrical arrangement of the structure in code 
* CAN -- assignments (where the defaults are not used?)
* PDP -- channels and fuzes

STRUCTURE
```java
return Robot
.Create("1502", robot -> robot
.Devices(hw -> hw
    .RoboRIO("RIO", "2.0", rio -> rio
        .PWM(pwm -> pwm
            .Spark(0, "LED-L", "LED-5V") // left_blinkin 5V addressable LEDs
            .Spark(1, "LED-R", "LED-5V") // right_blinkin
        )
    )
    .Include(() -> SwerveDrive(hw)) // include reusable SWERVE module
    .Subsystem("ARM", s -> s    // the robot arm and gripper
        .Motor("ARM-LEAD", "NEO-550")
        .Motor("ARM-FOLLOW", "NEO-550")
        .Motor("ARM-GRIPPER", "NEO-550")
    )
    .PH("PCM", ph -> ph // 
        .Compressor("COMPRESSOR")
        .Solenoid(15, 0, "SOL") // REVPH
    )
    .DC("DC-DC", dc -> dc
        .Pi("PhotonVisionone", "10.15.02.11")
        .Pi("PhotonVisiontwo", "10.15.02.12")
    )
    .MPM("MPM-RIGHT", mpm -> mpm // REV Mini Power Module
        .Ch(0, 10, "ENCODER-REAR-RIGHT") // right-side encoders, rear
        .Ch(1, 10, "ENCODER-FRONT-RIGHT") // front encoder               
    )
    .MPM("MPM-LEFT", mpm -> mpm
        .Ch(0, 10, ch -> ch.Gyro("GYRO", "Pigeon2") )
        .Ch(3, 10, "ENCODER-FRONT-LEFT")
        .Ch(4, 10, ch -> ch
            .EthernetSwitch("ETH") // also provides POE
                .Radio("RADIO")
                    .RadioPowerModule("RADIO-POWER-MODULE")
                    .RadioBarrelJack("RADIO-BARREL-JACK")
            )
        .Ch(5, 10, "ENCODER-REAR-LEFT")               
    )
)
```

CAN
```java
.CAN(can -> can
    .Id(id: 1, "TURN-REAR-RIGHT")  // SWERVE TURN MOTORs
    .Id(id: 2, "DRIVE-REAR-RIGHT") // and DRIVE MOTOR
    .Id(id: 3, "TURN-REAR-LEFT")
    .Id(id: 4, "DRIVE-REAR-LEFT")
    .Id(id: 5, "TURN-FRONT-LEFT")
    .Id(id: 6, "DRIVE-FRONT-LEFT")
    .Id(id: 7, "TURN-FRONT-RIGHT")
    .Id(id: 8, "DRIVE-FRONT-RIGHT")
    .Id(id: 9, "PDH")
    .Id(id:10, "ENCODER-REAR-RIGHT") // SWERVE ABSOLUTE ENCODERS
    .Id(id:11, "ENCODER-REAR-LEFT")
    .Id(id:12, "ENCODER-FRONT-LEFT")
    .Id(id:13, "ENCODER-FRONT-RIGHT")
    .Id(id:14, "GYRO")
    .Id(id:16, "ARM-LEAD") // ARM MOTORS
    .Id(id:17, "ARM-FOLLOW")
    .Id(id:18, "ARM-GRIPPER")
)
```

POWER DISTRIBUTION HUB
```java
.PDP("PDH", pdp -> pdp
    // LEFT SIDE                                RIGHT SIDE
    //================================          ======================================
    .Ch(channel:10, fuze:30, "DC-DC")           .Ch(channel:9, fuze:10, "PCM")
    .Ch(channel:11)                             .Ch(channel:8)
    .Ch(channel:12, fuze:30, "MPM-RIGHT")       .Ch(channel:7)
    .Ch(channel:13, fuze:30, "MPM-LEFT")        .Ch(channel:6)
    .Ch(channel:14, fuze:40, "ARM-GRIPPER")     .Ch(channel:5)
    .Ch(channel:15, fuze:40, "ARM-FOLLOW")      .Ch(channel:4, fuze:40, "ARM-LEAD")
    .Ch(channel:16, fuze:40, "DRIVE-REAR-LEFT") .Ch(channel:3, fuze:40, "DRIVE-FRONT-RIGHT")
    .Ch(channel:17, fuze:40, "TURN-REAR-LEFT")  .Ch(channel:2, fuze:40, "TURN-FRONT-RIGHT")
    .Ch(channel:18, fuze:40, "DRIVE-REAR-RIGHT").Ch(channel:1, fuze:40, "DRIVE-FRONT-LEFT")
    .Ch(channel:19, fuze:40, "TURN-REAR-RIGHT") .Ch(channel:0, fuze:40, "TURN-FRONT-LEFT")

    .Ch(channel:20, fuze:10, "RIO") // + LEDs?
    .Ch(channel:21, fuze:10, "RADIO-POWER-MODULE") // these two are
    .Ch(channel:22, fuze:10, "RADIO-BARREL-JACK") // redundant power sources
    .Ch(channel:22) // switchable
)
```

SIMPLIFIED CAN
* CAN ID = 0 for any single unique device (type+manufacturer)
* CAN ID = even for main device in device-pairs
* CAN ID = odd for auxillary device in device-pairs

```java
.CAN(can -> can
    .Id(id: 0, "SWERVE-MODULE-0-DRIVE") // id:0, RELATIVE ENCODER (if needed)
    .Id(id: 1, "SWERVE-MODULE-0-TURN")  // id:1, RELATIVE ENCODER (if needed)
    .Id(id: 1, "SWERVE-MODULE-0-ENCODER") // ABSOLUTE ENCODER

    .Id(id: 2, "SWERVE-MODULE-1-DRIVE")
    .Id(id: 3, "SWERVE-MODULE-1-TURN")
    .Id(id: 3, "SWERVE-MODULE-1-ENCODER")

    .Id(id: 4, "SWERVE-MODULE-2-DRIVE")
    .Id(id: 5, "SWERVE-MODULE-2-TURN")
    .Id(id: 5, "SWERVE-MODULE-2-ENCODER")

    .Id(id: 6, "SWERVE-MODULE-3-DRIVE")
    .Id(id: 7, "SWERVE-MODULE-3-TURN")
    .Id(id: 7, "SWERVE-MODULE-3-ENCODER")

    .Id(id:16, "ARM-LEAD") // ARM MOTORS - main(even)
    .Id(id:17, "ARM-FOLLOW") // aux(odd)
    .Id(id:18, "ARM-GRIPPER") // 

    // DO NOT NEED TO BE DECLARED
    .Id(id: 0, "GYRO")
    // DECLARE IF NON-DEFAULT
    .Id(id: 1, "PDH") // set as RECOMMENDED in WpiLib, for example
)
```
