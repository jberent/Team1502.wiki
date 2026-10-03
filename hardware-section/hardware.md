
# HARDWARE
* [Motors](motors) - Information about motors and motor-controllers used in FRC
* [Chains](chains) - Information about the use of chains
* [Pneumatics](pneumatics) - Information about the use of pneumatic systems
* [Control System](roboRIO) - Information about the robot control system

# DIAGNOSTICS
* [SparkMAX](spark-max-indicators) - Spark MAX motor controller indicators

# radio
[Radio -- WPILib](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html)

The Radio Configuration Utility programs a number of configuration settings into the radio when run. These settings apply to the radio in all modes (including at events). These include:

Set a static IP of 10.TE.AM.1

Set an alternate IP on the wired side of 192.168.1.1 for future programming

Bridge the wired ports so they may be used interchangeably

The LED configuration noted in the graphic above.

4Mb/s bandwidth limit on the outbound side of the wireless interface (may be disabled for home use)

QoS rules for internal packet prioritization (affects internal buffer and which packets to discard if bandwidth limit is reached). These rules are:

Robot Control and Status (UDP 1110, 1115, 1150)

Robot TCP & NetworkTables (TCP 1735, 1740)

Bulk (All other traffic). (disabled if BW limit is disabled)

DHCP server enabled. Serves out:

10.TE.AM.11 - 10.TE.AM.111 on the wired side

10.TE.AM.138 - 10.TE.AM.237 on the wireless side

Subnet mask of 255.255.255.0

Broadcast address 10.TE.AM.255

DNS server enabled. DNS server IP and domain suffix (.lan) are served as part of the DHCP.

At home only:

SSID may have a “Robot Name” appended to the team number to distinguish multiple networks.

Firewall option may be enabled to mimic the field firewall rules (open ports may be found in the Game Manual)