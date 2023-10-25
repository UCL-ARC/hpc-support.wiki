⚠️ This page is a work in progress ⚠️

## Developing and testing a build script

- reference application documentation
- reference existing UCL-ARC/RC build scripts
- build as ccspapp, which has access to source code and licenses
- development
    - pull the buildscripts repo
    - develop a new script based on previous versions or software with similar installation process
    - commit the new script
    - push to the buildscripts repo

## Releasing the new executable

- create the executable by running the build script
- create a job script to test the executable
    - reference the documentation
    - the developer may provide useful tests
    - submit a job and make note of any gotchas
        - environment variables
        - options that need to be set at the command line
- move the executable into /shared/ucl/apps/<app name>/<version>
- create or edit the generated modulefile
- add it to the modulefiles repo
- pull the modulefiles repo to the cluster
    - Use the /shared/ucl/apps/update_modules script

## Related UCL-ARC repositories

-[rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts)
-[rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles)