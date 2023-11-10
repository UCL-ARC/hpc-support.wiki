⚠️ [This page is a work in progress](https://github.com/UCL-ARC/hpc-support/issues/4) ⚠️

***

RC maintains a catalog of research software modules that are centrally available to researchers working on the clusters.
Software is updated or installed at the request of researchers; these requests are documented as issues in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.

This article documents the workflow for manually updating, building, and installing new software, as well as registering it as a new module.

## Related Resources

- [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts)
- [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles)
- [UCL RC User Documentation/Installed Software](https://www.rc.ucl.ac.uk/docs/Installed_Software_Lists/module-packages/)

## Workflow

### Developing a Build Script

Software is installed on the clusters using bash scripts.
A new build script may be developed based on existing scripts in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository for different versions of the same software, or for different software with a similar installation process.

For development, reference the installation instructions provided by the software's documentation.
Links to the software's documentation should be provided from the corresponding issue in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.
The [user-facing advice for installing software on the clusters](https://www.rc.ucl.ac.uk/docs/Software_Guides/Installing_Software/) may also be useful for central installations.
When running and testing build scripts on the clusters, you may do so as `ccspapp` to access source code and licenses, or as your own user.

In practice, the development process may work like this:
1. Clone the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository onto the cluster
2. Develop and test a new script
3. Commit the new script
4. Push the committed changes back to the repository on Github
5. As `ccspapp`, `git pull` in `/shared/ucl/apps/build_scripts`

Several tools have been developed to streamline the installation process.
They are documented under [UCL-RITS/rcps-buildscripts/includes](https://github.com/UCL-RITS/rcps-buildscripts/tree/ccc38bed942d448fd13d3bc0e0a3cba7da143aa0/includes).
They can be made available in a script with the following incantation:

```
source includes/source_includes.sh
```

This makes them depend on being run in the build scripts directory -- the `source_includes.sh` script also depends on this, so if you need to remove this restriction for some reason, you'll likely need to source each include separately.

For example, in a script located in the top level of an instance of the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) directory,

```
for i in ${includes_dir:-$(dirname $0 2>/dev/null)/includes}/{module_maker,require,tools}_inc.sh; do . $i; done
```

The outline of a build script is generally:

1. **Environment setup:** load modules for software dependancies; create variables that will be used throughout the script, for example, the names of licenses, versions, and source code
2. **File setup:** create a directory to build the software in, obtain the source code, and store it in the build directory
3. **Pre-build:** unpack the source code and obtain files needed to compile the software, for example, Makefiles for the cluster architecture
4. **Build:** run the appropriate compilation tool, for example, `make` with appropriate command line options
5. **Post-build:** store the compiled application under `/shared/ucl/apps/<APP_NAME>/<APP_VERSION>`
6. **Clean up:** delete any temporary files created during the process

A [blank example script](https://github.com/UCL-RITS/rcps-buildscripts/blob/ccc38bed942d448fd13d3bc0e0a3cba7da143aa0/blank) is provided.
The build scripts have been developed over several years, so the style of the scripts has changed over time.
The [gromacs-2020.1_install](https://github.com/UCL-RITS/rcps-buildscripts/blob/master/gromacs-2020.1_install) and [emacs-24.5_install](https://github.com/UCL-RITS/rcps-buildscripts/blob/master/emacs-24.5_install) scripts provide two useful examples of different styles of scripts.

### Testing the Compiled Software

After the software is compiled it should be tested on the compute nodes.
Create a script to submit a job using the new software.
The software documentation may provide instructions for testing or benchmarking the software.
For new versions of old software, check the [Software Guides](https://www.rc.ucl.ac.uk/docs/Software_Guides/Other_Software/) in the user documentation for example scripts.

Make note of the required resources, the modules that must be loaded, environment variables that need to be set, and options that need to be set at the command line to run the software.
These may need to be incorporated into the modulefile or the user documentation.

### Releasing the Compiled Software

After the newly compiled software has been validated, it is ready to be packaged as a module and released centrally to researchers on the cluster.

Ensure that the executable is stored under the appropriate directory, usually `/shared/ucl/apps/<APP_NAME>/<APP_VERSION>`.
If one of the [`module_maker`](https://github.com/UCL-RITS/rcps-buildscripts/tree/ccc38bed942d448fd13d3bc0e0a3cba7da143aa0/includes) tools has been used in the build script, then a partially-filled modulefile will have been generated during the installation.
If not, write a new modulefile following prior examples.
Modulefile documentation is available at `/shared/ucl/apps/modules/3.2.6/Modules/3.2.6/man/man4/modulefile.4`.

To release the new software, register the modulefile.
Clone the [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles) repository, then add the new modulefile under the appropriate directory and commit the changes.
Push the repository back to Github.
Then use the [`/shared/ucl/apps/update_modules`](https://github.com/UCL-RITS/rcps-cluster-scripts/blob/master/update_modules) script as `ccspapp` to update the modules registry on the cluster.

After the software is released, update or close the corresponding issue from the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository.
Update or close any related support tickets.
Notify the cluster users mailing list if appropriate, for example if the new software breaks or alters previous functionality.
The [General Software List](https://www.rc.ucl.ac.uk/docs/Installed_Software_Lists/module-packages/) in the user documentation is updated automatically from the module registry.
However, other documentation such as example job submission scripts needs to be created manually.

## Definition of Done

- The build script is committed in the [UCL-RITS/rcps-buildscripts](https://github.com/UCL-RITS/rcps-buildscripts) repository
- The executable for the software is stored on the appropriate clusters
- A corresponding module file is committed in the [UCL-RITS/rcps-modulefiles](https://github.com/UCL-RITS/rcps-modulefiles) repository
- The module file is registered on the appropriate clusters
