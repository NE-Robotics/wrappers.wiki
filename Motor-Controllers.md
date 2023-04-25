# General Wrappered CAN Motor Controllers
`WrapperedCANMotorCtrl` serves as the interface for all wrappered motors, it allows for easy swapping between TalonSRX/FX, Spark Max, & Venom controllers without the need to change more than one variable.

# Supported Devices
- Talon FX
- Talon SRX
- Spark Max
- Venom

# Features
### Simulation
- Fully simulateable with Wpilib DCMotor class
- All features below supported
### Control
- PID
- Arbitrary FF
- Reset distance
- Inversion
- Neutral Mode
- Override Default Native Units
- Set Speed
- Set Voltage
### Data
- Current draw
- Voltage draw
- Speed *radpersecond & rpm*
- Position *radians*

