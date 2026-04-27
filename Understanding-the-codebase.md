> [!IMPORTANT]
> 1) Nothing here is final, so make sure to check the [robotpy docs](https://robotpy.readthedocs.io/projects/pyfrc/en/stable/index.html) and [WPILib docs](https://docs.wpilib.org/en/stable/index.html) if this documentation hasn't been updated in a while.
> 2) Most of the code is Java ported to python (particularly 3rd party codebases), so keep that in mind.
> 3) I know the linter is annoying, but please use one. Thank you.

## Getting Started
If you are new to programming it is **Highly Recommended** to look through this [list of various guides to learn Python](http://docs.python-guide.org/en/latest/intro/learning/) before you read anything else in this page.

Let's start with a basic file structure, and then go file by file.
```
BadRobot[YEAR]
 | robot.py
 | container.py
 | subsystems/
 |  | shooter.py
 | commands/
 |  | run_shooter.py
 | routines/
 |  | face_target_and_shoot.py
```

### Robot.py
Most languages have a `main` file, including python, but FRC robots are built around a very specific technique called "Callbacks". Let's take a step back for a second.

In FRC, a robot can be in five different states.
- **Disconnected** (completely turned off)
  - Code doesn't running during this state.
- **Disabled** (Robot on, Functionality disabled)
  - Default state when robot is turned on.
  - The code is running, but no inputs should be processed and **no physical actions should happen** like running motors.
- **Auto** (Running completely autonomously)
  - Usually first X seconds, where robot runs without any human interaction.
- **TeleOp** (Human-Operated)
  - The majority of the game where human driver(s) control the robot.
- **Test** (Debugging; Never used in competition)
  - Another state for teams wanting special functionality to only be used for testing.

Whenever the robot enters, leaves, or is actively in any of these states we often want an action to be performed (or stopped).