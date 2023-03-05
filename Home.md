# Define Requirements 
  ## Game Decomposition 
* scoring points, ranking points, and how Team Ronin want to play the game
  ## Use Cases 
 * (Verbs: What will the Robot, Human Players, and Operators do? autonomous and teleop)
 * Prioritize Use Cases by difficulty to do during game, complexity to implement, points and ranking points earned
# Alternative Designs (Include drivetrain type and game elements in rough top and side views)
  ## First : 
   ![image](https://user-images.githubusercontent.com/99619520/220207974-af03fa7e-1f68-4b3b-ac5a-d9d0ec56b328.png)

  ## Second : 
   ![image](https://user-images.githubusercontent.com/99619520/220212008-0289e915-33c5-472e-9b4a-ba03b578afb0.png)

  ## Third : 
   ![image](https://user-images.githubusercontent.com/99619520/220212298-79776660-29bf-44fe-bc54-ba32c729bd07.png)

# Final Design
  ## Description of Design (Drivetrain, Game Elements, Motors, Pneumatics, Operator Interface)
  ## Scale Drawing Side View
  ## Scale Drawing Top View
  ## Sensors and Controls and Motors 
  * camera
  * limelight 
  * gyro
  * double solenoids
  * pistons
  * compressor
  * air tanks 
  * victor spx motor controllers
  * spark max motor controllers
  * brushed motors  
  * international enterprises Roborio
  * extreme 3d pro joystick
  * button board
  * Lenovo idea pad laptop
  ## Schedule/Rough BOM/Estimated Weight 
  * create subsystems with Robot builder
  * Add the elements to the subsystems : 
    controllers, actuators, sensors, etcetera
  * Add commands to robot builder using those
  * Write code for the commands
  * Write code for lime-light
  * Create the auto command sequences 
  * Integrate software with hardware
  * Integrate software components together
  * ass/m operator interfaces to commands
  * Teams : 
    1, drivetrain and gyro
    2, arm, claw, and vacuum
    3, auto
    4, lime-light
  * Note : 
    arm, claw, and drivetrain require total of 4 motor controllers [in two groups]
# [Build Implementation](https://github.com/FrcTeam4919/GettingStarted/wiki/3.-Build-(Mechanical)-Team-Processes)
  ## Scale drawings of drivetrain and each Game element
  ## Prototype drivetrain and game elements
  ## Updated materials to BOM
# [Control System Implementation](https://github.com/FrcTeam4919/GettingStarted/wiki/4.-Controls-Team-Process)
  ## Power, signal, and pneumatic Schematics
### Control Components by Subsystem 
|  Subsystem | Controller Type   | Motor Type 1 & Amount |Motor Type 2 & Amount| Mechanically Connected | Direction  | Motor Names |
|------------|-----------------|----------------------|---------------------|------------------------|------------|-------------|
| Drive Train |   victorspx     | 6 motors / Encoder|4 CIM |          |          | DFR, DFL, DBR, DBL, SFR, SFL, SBR, SBL |
|     arm       |    sparkmax   | Andy Mark Red Line/encoder |         N/A      |Yes, Dual 775 Sport Gearbox 13:1 | FWD  | TL1, TL2, TR1, TR2 |
|    claw       |double solinoid|           N/A              |         N/A      |    no,it is pneumatically connected      |      |       N/A          |     

 ### Motor connections
| WPI/CAN       | Names (Functions)| Motor controller type | Motor type             |  PDP Port |   DIO  |  Software ID  |
|---------------|----------------------|-----------------------|------------------------|-----------|--------|----------|
| CAN           | extend/retract arm |         Sparkmax      | Andy Mark Red Line   |   12 | 5 channel A, 6 channel B| armMotor |
| WPI |   drive forward/backward |  VictorSPX | CIM | 0 |0A, 1B | Left1 | 
| WPI |   drive forward/backward |  VictorSPX | CIM | 1 |0A, 1B | Left2 | 
| WPI |   drive forward/backward |  VictorSPX | CIM | 2 |0A, 1B | Left3 | 
| WPI |   drive forward/backward |  VictorSPX | CIM | 15 |2A, 3B | right1 | 
| WPI |   drive forward/backward |  VictorSPX | CIM | 14 |2A, 3B | right2 | 
| WPI |   drive forward/backward |  VictorSPX | CIM | 13 |2A, 3B | right3 | 

### Encoder Connections
| function | dio ports | Software ID |
|----------|-----------|-------------|
| measure arm distance out/in| 4channalA, 5channelB | armEncoder |
| measure drive train distance left | 0channalA, 1channalB |quadratureEncoderleft |
| measure drive train distance right | 2channalA, 3channalB | quadratureEncoderRight |

 ### Pneumatic Connections
| single/double solenoid | Function(s) | Pneumatic hub Port(s) | Software ID | 
|------------------------|-----------|----------|-------------|
| double solenoid | Raise/lower front arm 1| n/a | front1 |
| double solenoid | Raise/Lower front arm 2| n/a | front2 |
| double solenoid | Raise/Lower back arm 1 | 8forward,9backward | back1 |
| double solenoid | raise/Lower back arm 2 | 12forward,13backward | back2 |
| double solenoid | shift right side drive train | 3forward,2backward | rightShift |
| double solenoid | shift left side drive train | 1forward,0backward | leftShift |
| double solenoid | open/close claw | 4forward,5reverse | openAndClose |

  ## Physical layout drawing

 ###  Controls layout Table
| Action | Button ID| command name | 
|--------|----------|--------------|
|  shift  | joystick 1      |   shifter    |
| open claw | buttonBoard 4 | open |
| close claw | buttonBoard 1 | close |
| Retract arm | buttonBoard 6 | in |
| extend arm | buttonBoard 15 | out |
| Extend front pistons | buttonBoard 5 | tiltupfront |
|retract front pistons | buttonBoard 2 | tiltdownfront |
| Extend back pistons | buttonBoard 14 | tiltupback |
| Retract back pistons | buttonBoard 3 | tiltdownback|

  ## Updated Electronic Components to BOM 
| Component       | Weight | Length   | Width    | Height           | Bolt Size        | Drill Size |Cost | KOP?|
|-----------------|--------|----------|----------|------------------|---------------------|------------|---|---|
| Robo Rio        | N/A    | 6 5/8 in | 6 1/8 in | 2 in w/ plate    | #6 3/4 in           | 5/32       |  |  |
| PDP             | N/A    | 8 in     | 5 in     | 2 in w/ breakers | #6 3/4 in           | 5/32       |  |  |
| Radio           | N/A    | 2 3/4 in | 3 3/4 in | 1 1/4 in         | #6 1/2 in wide head | 5/32       |  |  |
| VRM             | N/A    | 2 in     | 2 1/2 in | 1 in             | #6 3/4 in           | 5/32       |  |  |
| PCM             | N/A    | 2 1/4 in | 2 3/4 in | 1 in             | #6 3/4 in           | 5/32       |  |  |
| RSL (light)     | N/A    | 1 1/2 in | 1 in     | 3 1/4 in         | #8 3/4 in           | 3/16       |  |  |
| Circuit Breaker | N/A    | 2 in     | 3 in     | 2 in             | #10 1 in            |            |  |  |
| Battery         | N/A    | 7 in     | 2 7/8 in | 6 1/2 in         | N/A                 |            |  |  |
| Compressor      | N/A    | 6 in     | 2 in     | 6 7/8 in         | #10 ?in             | 3/16       |  |  |
| Color Sensor    | N/A    | 1 3/4 in | 5/8 in   | 5/8 in           | #6                  | 5/32       |  |  |
| Solenoids       | N/A    | N/A      | N/A      | N/A              | #4                  | 1/8        |  |  |
| Victor SP       |        |          |          |                  | #8 1 in             | 3/16       |  |  |
| Vicotr SPX      |        |          |          |                  | #6 1/2 in           | 5/32       |  |  |
| Talon           |        |          |          |                  | #6 1 in             | 5/32       |  |  |



# [Software Implementation](https://github.com/FrcTeam4919/GettingStarted/wiki/Software-Team-Processes)
  * Create Repository: Robot_YEAR e.g. Robot_2020
  * Update software: Development computers, driver stations, control components: RoboRio, Radio, PCM, etc.
  ## Define subsystems
  * drive train : 
     forward
     turning
     back
  * Telescoping arm : 
    up, down
    out, in
    extend 1-2
  * Claw :
    open, close x 2
    cone or cube choose
  * Limelight : 
    find location
    find pieces
    find grids 
    move to grid
    line up to target
    place game piece
    locate the charging station
    drive on/to the charging station
  * Gyro : 
    level the charging station 
    course correction
  * Auto : 
    middle spawn station A , score move forward dock and engage
    side spawn , score leave community get new game piece score
  * vacuum : 
    create vacuum
    destroy vacuum
  ## Define Commands
  * out : 
    extend arm
  * in : 
    retract arm
  * tiltUpFront : 
    extend front pistons
  * tiltDownFront : 
    retract front pistons
  * tiltUpBack : 
    extend back pistons
  * tiltDownBack : 
    retract back pistons
  * close : 
    close claw 
  * open : 
    open claw
  * default drive : 
    rotate drive train motors 
  * aim cone : 
    aim robot at peg using limelight
  * autonomousCommand : 
    autonomus commands
  ## Sensors and Control Signals Map
# [Final BOM, Name, Pictures](https://github.com/FrcTeam4919/GettingStarted/wiki/9.-Business-and-Presentation-Team-Processes)
## Name
## BOM
[2023 BOM](https://github.com/FrcTeam4919/frcteam4919.github.io/blob/master/2019BillofMaterial-Template.xlsx)
## Pictures

