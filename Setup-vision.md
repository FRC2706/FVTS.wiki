# Setting up vision

To download vision run a git clone using `git clone https://github.com/FRC2706/Vision2019`, then run `cd Vision2019`, then finally run `./buildScripts/(OS).(sh/bat)`.

Then after all of that is run open up your favorite IDE and use the folder that you cloned the git repo to and create a new project named `Vision2019`, then add the file `build/libs/Vision2019-CameraVision-lib.jar` to the build path and set the native library location of `Vision2019-CameraVision-lib.jar` to be `output/`.

Note: In order to get graphical output from Vision2019 it needs to be in development mode, this can be done by passing the `--development` flag