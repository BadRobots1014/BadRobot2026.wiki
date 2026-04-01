> [!IMPORTANT]
> 1) Nothing here is final, so make sure to check the [robotpy docs](https://robotpy.readthedocs.io/projects/pyfrc/en/stable/index.html) and [WPILib docs](https://docs.wpilib.org/en/stable/index.html) if this documentation hasn't been updated in a while.
> 2) Most of the code is Java devs porting things to python (particularly 3rd party codebases), so keep that in mind.
> 3) I know the linter is annoying, but please use one. Thank you.

## Getting Started
If you are new to programming, before you read anything else in this page, it is **Highly Recommended** to look through this [list of various guides to learn Python](http://docs.python-guide.org/en/latest/intro/learning/).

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
Most languages have a `main` file, including python, but 