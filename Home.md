# Define Requirements 
  ## Game Decomposition 
* scoring points, ranking points, and how Team Ronin want to play the game
  ## Use Cases 
 * (Verbs: What will the Robot, Human Players, and Operators do? autonomous and teleop)
 * Prioritize Use Cases by difficulty to do during game, complexity to implement, points and ranking points earned
# Alternative Designs (Include drivetrain type and game elements in rough top and side views)
  ## First 
  ## Second 
  ## Third
  ## Alternative Designs
# Final Design
  ## Description of Design (Drivetrain, Game Elements, Motors, Pneumatics, Operator Interface)
  ## Scale Drawing Side View
  ## Scale Drawing Top View
  ## Sensors and Controls and Motors 
  * (Operator Console and/or S/W->RoboRio I/O->Motors/Pneumatics/Sensors)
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
  ## Physical layout drawing
  ## Updated materials to BOM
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
  ## Sensors and Control Signals Map
# [Final BOM, Name, Pictures](https://github.com/FrcTeam4919/GettingStarted/wiki/9.-Business-and-Presentation-Team-Processes)
