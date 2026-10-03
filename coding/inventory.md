
# Motors

Simplified sample of some REV motors
```java
public static void Motors(PartFactory inventory) { inventory
    .Motor(Motor.Types.NEO, m -> m
        .MotorType(MotorType.kBrushless)
        .FreeSpeed(RPM.of(5_820.0)) // from MK4i docs, see data sheet for empirical values
    )
    .Motor(Motor.Types.VORTEX, m -> m
        .MotorType(MotorType.kBrushless)
        .FreeSpeed(RPM.of(6_784.0)) // from REV
    )
    .Motor(Motor.Types.NEO550, m -> m
        .MotorType(MotorType.kBrushless)
        .FreeSpeed(RPM.of(11_000.0)) // from REV
    );
}

```

Example of using a NEO
```java
.MotorController(ArmSubsystem.ArmMotorName, Manufacturer.REVRobotics, c->c
    .Motor(Motor.Types.NEO, m->m)
    .IdleMode(IdleMode.kBrake)
    .SmartCurrentLimit(40)
    .GearBox(g-> g
        .Gear("Cartridge #1 5:1", 1, 5)
        .Gear("Cartridge #2 7:1", 1, 7)
        .Chain("Chain 4:1", 1, 4))
)

```
Example of using a NEO
```java
.SwerveModule(sw->sw
    .MotorController(ArmSubsystem.ArmMotorName, Manufacturer.REVRobotics, mc->mc
        .Motor(Motor.Types.NEO, m -> m
            .MotorType(MotorType.kBrushless)
            .FreeSpeed(RPM.of(5_820.0)) // from MK4i docs, see data sheet for empirical values
        )
        .IdleMode(IdleMode.kBrake)
        .SmartCurrentLimit(40)
        .GearBox(g-> g
            .Gear("Cartridge #1 5:1", 1, 5)
            .Gear("Cartridge #2 7:1", 1, 7)
            .Chain("Chain 4:1", 1, 4))
    )
)

```