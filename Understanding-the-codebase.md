> [!IMPORTANT]
> 1) Nothing here is final, so make sure to check the [robotpy docs](https://robotpy.readthedocs.io/projects/pyfrc/en/stable/index.html) if this documentation hasn't been updated in a while.
> 2) Most of the code is Java devs porting things to python (particularly 3rd party codebases), so keep that in mind.
> 3) I know the linter is annoying, but please use one. Thank you.

## Getting Started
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