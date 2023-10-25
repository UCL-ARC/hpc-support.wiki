⚠️ This page is a work in progress ⚠️

RC maintains a catalog of research software modules that are centrally avalable to researchers working on the clusters. This article documents the workflow for manually updating, building, installing, and registering new software modules. Build scripts are updated or written from scratch at the request of researchers on the clusters; these requests are documented as issues in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.

## Related Resources

- [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts)
- [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles)
- [UCL RC User Documentation](https://www.rc.ucl.ac.uk/docs/Installed_Software_Lists/module-packages/)

## Workflow

### Developing a build script

- Reference application documentation
- reference existing UCL-ARC/RC build scripts
- build as `ccspapp`, which has access to source code and licenses
- development
    - pull the buildscripts repo
    - develop a new script based on previous versions or software with similar installation process
    - commit the new script
    - push to the buildscripts repo

### Testing the compiled software

- create the executable by running the build script
- create a job script to test the executable
    - reference the documentation
    - the developer may provide useful tests
    - submit a job and make note of any gotchas
        - environment variables
        - options that need to be set at the command line
        - these need to be explained in the description section of the modulefile

### Releasing the new executable

- move the executable into `/shared/ucl/apps/<app name>/<version>`
- create or edit the generated modulefile
- add it to the modulefiles repo
- pull the modulefiles repo to the cluster
    - Use the `/shared/ucl/apps/update_modules` script

## Definition of Done

- The build script is committed in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository
- The executable for the software is stored on the appropriate clusters
- A corresponding module file is committed in the [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles) repository
- The module file is registered on the appropriate clusters