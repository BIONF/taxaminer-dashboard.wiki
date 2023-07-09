# Overview
We introduced the option to bundle the react-frontend into an electron application after switching to yarn. The backend, currently written in python is bundled using `pyinstaller`. We currently only officially support the Linux build target but other platforms are being tested. Please note that `pyinstaller` defaults to the target you are currently running on.
# Prequisites
Ensure that the conda environment is set up, you can use the automatic installers for this.
# The build script
The build script is available for the default target of `.deb` files. To start the build, run the `build_electron.sh` script. The final build output will be located in `react-frontend/dist/`.
