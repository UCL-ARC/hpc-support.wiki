⚠️ This page is a work in progress ⚠️

TO-DO:
- ~write an outline~
- ~flesh out the "development" section~
- flesh out the "testing" section
- flesh out the "releasing" section
- iterate with team for clarity/accuracy/completeness
- remove this to-do list


***


RC maintains a catalog of research software modules that are centrally available to researchers working on the clusters.
Build scripts are updated or written from scratch at the request of researchers; these requests are documented as issues in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.

This article documents the workflow for manually updating, building, installing, and registering new software modules. 

## Related Resources

- [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts)
- [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles)
- [UCL RC User Documentation/Installed Software](https://www.rc.ucl.ac.uk/docs/Installed_Software_Lists/module-packages/)

## Workflow

### Developing a Build Script

Software is installed on the clusters using bash scripts.
A new build script may be developed based on existing scripts in the repository for different versions of the same software, or for different software with a similar installation process.
For development, reference the installation instructions provided by the software documentation.
Links to the documentation should be provided from the corresponding issue in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.
When running and testing build scripts on the clusters, do so as `ccspapp` to access source code and licenses.

Several tools have been developed to generate modulefiles semi-automatically during the installation.
They are documented under [UCL-RITS/rcps-buildscripts/includes](https://github.com/UCL-RITS/rcps-buildscripts/tree/ccc38bed942d448fd13d3bc0e0a3cba7da143aa0/includes).
They can be made available in a script with the following incantation:
```
for i in ${includes_dir:-$(dirname $0 2>/dev/null)/includes}/{module_maker,require,tools}_inc.sh; do . $i; done
```

The outline of a build script is generally:

1. Environment setup: load modules for software dependancies; create variables that will be used throughout the script, for example, the names of licenses, versions, and source code.
2. File setup: create a directory to build the software in, obtain the source code, and store it in the build directory
3. Pre-build: unpack the source code and obtain files needed to compile the software, for example, Makefiles for the cluster architecture
4. Build: run the appropriate compilation tool, for example, `make` with appropriate command line options
5. Post-build: store the compiled application under `/shared/ucl/apps/<APP_NAME>/<APP_VERSION>`
6. Clean up: delete any temporary files created during the process

In practice, the development process may work like this:

1. Clone the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository
2. Develop a new script
3. Commit the new script
4. Push the committed changes back to the repository on Github

### Testing the Compiled Software

- create the executable by running the build script
- create a job script to test the executable
    - reference the documentation
    - the developer may provide useful tests
    - submit a job and make note of any gotchas
        - environment variables
        - options that need to be set at the command line
        - these need to be explained in the description section of the modulefile

### Releasing the Compiled Software

- move the executable into `/shared/ucl/apps/<app name>/<version>`
- create or edit the generated modulefile
- add it to the modulefiles repo
- pull the modulefiles repo to the cluster
    - Use the `/shared/ucl/apps/update_modules` script
- When appropriate, notify the user mailing list(s) and close the related issues in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository and in RemedyForce.

## Definition of Done

- The build script is committed in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository
- The executable for the software is stored on the appropriate clusters
- A corresponding module file is committed in the [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles) repository
- The module file is registered on the appropriate clusters