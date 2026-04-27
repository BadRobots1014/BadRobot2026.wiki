> [!IMPORTANT]
>
> 1. Nothing here is final, so make sure to check the [robotpy docs](https://robotpy.readthedocs.io/projects/pyfrc/en/stable/index.html) and [WPILib docs](https://docs.wpilib.org/en/stable/index.html) if this documentation hasn't been updated in a while.
> 2. Most of the code is Java ported to python (particularly 3rd party codebases), so keep that in mind.
> 3. I know the linter is annoying, but please use one. Thank you.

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

Most languages have a `main` file, including python, but FRC robots are built around a very specific technique called [Callbacks](<https://en.wikipedia.org/wiki/Callback_(computer_programming)>). Let's take a step back for a second.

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

Whenever the robot enters, leaves, or is actively in any of these states we often want an action to be performed (or stopped). Callbacks allow us to do that in a simple, legible way. You don't need to use [all of the callbacks](https://robotpy.readthedocs.io/projects/robotpy/en/stable/wpilib/IterativeRobotBase.html#iterativerobotbase) provided, but they are available if needed.

```python
import commands2
import wpilib

from kraken_container import KrakenRobotContainer
from neo_bot_container import NeoBotContainer

KRAKEN_SERIAL = "032B4B71"
NEO_BOT_SERIAL = "032B4B44"

TEST_MODE_ENABLED = False


class MyRobot(commands2.TimedCommandRobot):
    autonomous_command: commands2.Command | None = None

    def robotInit(self) -> None:
        """
        This function is run when the robot is first started up and should be used for any
        initialization code.
        """

        self.serial = wpilib.RobotController.getSerialNumber()
        if not wpilib.RobotBase.isReal():
            self.serial = KRAKEN_SERIAL

        if self.serial == KRAKEN_SERIAL:
            self.container = KrakenRobotContainer()
        elif self.serial == NEO_BOT_SERIAL:
            self.container = NeoBotContainer()
        else:
            print(f"Roborio Serial: {self.serial}")

    def robotPeriodic(self) -> None:
        """This function is called every 20 ms, no matter the mode. Use this for items like diagnostics
        that you want ran during disabled, autonomous, teleoperated and test.

        This runs after the mode specific periodic functions, but before LiveWindow and
        SmartDashboard integrated updating."""

        # Runs the Scheduler.  This is responsible for polling buttons, adding newly-scheduled
        # commands, running already-scheduled commands, removing finished or interrupted commands,
        # and running subsystem periodic() methods.  This must be called from the robot's periodic
        # block in order for anything in the Command-based framework to work.
        commands2.CommandScheduler.getInstance().run()

    def disabledInit(self) -> None:
        """This function is called once each time the robot enters Disabled mode."""
        pass

    def disabledPeriodic(self) -> None:
        """This function is called periodically when disabled"""
        pass

    def autonomousInit(self) -> None:
        """This function is called once each time the robot enters Autonomous mode."""
        self.autonomous_command = self.container.getAutonomousCommand()

        if self.autonomous_command:
            commands2.CommandScheduler.getInstance().schedule(self.autonomous_command)

    def autonomousPeriodic(self) -> None:
        """This function is called periodically during autonomous"""
        pass

    def autonomousExit(self) -> None:
        """This function is called once each time the robot exits Autonomous mode."""
        if self.autonomous_command:
            commands2.CommandScheduler.getInstance().cancel(self.autonomous_command)

    def teleopInit(self) -> None:
        """This function is called once each time the robot enters TeleOp mode."""
        pass

    def teleopPeriodic(self) -> None:
        """This function is called periodically during operator control"""
        pass

    def testInit(self) -> None:
        """This function is called once each time the robot enters Test mode."""
        # Cancels all running commands at the start of test mode
        commands2.CommandScheduler.getInstance().cancelAll()

        self.container.driveInit()
        global TEST_MODE_ENABLED
        TEST_MODE_ENABLED = True

    def testExit(self) -> None:
        """This function is called once each time the robot exits Test mode."""
        global TEST_MODE_ENABLED
        TEST_MODE_ENABLED = False
```
