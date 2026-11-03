This article will cover how to create a local environment for developing and testing your SEE federates. It is assumed that you have followed the instructions to set up one or more [SEE baseplate](https://github.com/SMASH-Lab/SEE-Baseplate) project(s) on your machine. You must have access to the [SEE Simulation Smackdown](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown) repository as this article references the content contained in it.

> [!WARNING]
> You are expected to be familiar with general HLA concepts. If not, please refer to the excellent resource *The HLA Tutorial* by Björn Möller for a gentle introduction, which can be obtained by request using this [form](https://www2.pitch.se/free/download.asp).

## Background

First, it's important to establish what makes up the SEE federation execution - it is essentially a SpaceFOM-compliant federation execution.

![Example of a SpaceFOM federation execution](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/blob/wiki-resources/environment_setup/environment_setup_0.png)

As pictured above, it broadly consists of the following:

1. **Space Master**: The master federate bears the responsibility of managing the entire federation execution. It coordinates the execution of all federates which includes processes such as transitions between defined SpaceFOM executive modes (run, freeze, and shutdown, for example). The Space Master also manages the advancement of logical time i.e., simulation time during the course of the federation execution.

2. **Space Reference Frame Publisher (SRFP)**: A simulated space mission will include several "reference frames", put simply, locations in space for precise identification of where physical objects are situated. The SRFP federate will publish a number of reference frames relevant to the SEE mission environment that can be leveraged by federates for modeling their entities [1].

3. **SEE federates**: Every SEE federate is considered as a *late-joiner* federate i.e., a federate that joins after the federation execution has already been initiated by the Space Master. This is in contrast to the Space Master and SRFP federates which are *early-joiners* because they join *prior* to the federation execution having started. These can be developed with any number of tools such as Trick, JEOD etc. but we obviously presume you're using the SEE HLA Starter Kit Framework!

## Installing Space Master

The Space Master federate is provided as a freely-downloadable program by BAE Systems OneArc. Follow the link specified in this [text file](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown/blob/master/Federates/PitchSpaceMaster.txt) to get it. Although the download comes with another federate called `EarthEnvironment`, we're only interested in SpaceMaster. **You need to make the following changes to** the `master.conf` file inside the `SpaceMaster/conf` directory:

```properties
# The address and port number may vary, check your CRC address in Pitch pRTI to ensure it's set to the correct interfaces.
master.federation.ipaddress = localhost
master.federation.port = 8989
# The name you would like assigned to the federation execution that will be created by SpaceMaster.
master.federation.federationname = "SEE 2027"
# ...
# IMPORTANT: This HAS to be set to SpaceReferenceFramePublisher because SpaceMaster will wait for it to join the federation before starting execution.
master.federation.rootreferenceframepublisher = "SpaceReferenceFramePublisher"
#...
```

SpaceMaster can be run by executing the `start.bat` script if you're on Windows and `start.sh` if you're on macOS/Linux.

### Known Issues

At the time of writing (v.1.4.15), SpaceMaster still uses the HLA Evolved standard (predecessor to HLA 4) and was shipped for Pitch pRTI 5. As a consequence, SpaceMaster won't run out-of-the-box because the variables in the execution scripts point to file paths that are not recognized by Pitch pRTI 6. You will have to apply the changes appropriate for your platform shown below.

#### Windows

Change the variable in the `start.bat` script:

```shell
@ECHO OFF

Set CP=%PRTI6_LIB_ROOT%/prticore.jar;./SpaceMaster.jar;

java -ea:se.pitch.spacemaster... -cp "%CP%" se.pitch.spacemaster.Main %1 %2 %3

pause
```

#### macOS/Linux

In macOS, the change is slightly complicated because the directory where Pitch pRTI is installed has spaces and the shell script fails to account for it. The duct tape solution is to copy `prti1516e.jar`, `prticore.jar`, and `booster1516.jar` files from `/Applications/Pitch pRTI 6/lib` to the `SpaceMaster` directory where `start.sh` is present and make the following changes to it:

```shell
#!/bin/sh

java --enable-native-access=ALL-UNNAMED -cp prti1516e.jar:prticore.jar:booster1516.jar:SpaceMaster.jar:$CLASSPATH se.pitch.spacemaster.Main "$@"
```

The above step also applies to Linux in which case the pRTI JAR libraries may be located in your home directory instead.

> [!TIP]
> If you get a `permission denied` message in the terminal, type `chmod +x start.sh` to mark the script as executable.

## Installing Space Reference Frame Publisher

The SRFP federate is accessible in the Smackdown Github repository at [this](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown/tree/master/Federates/SpaceReferenceFramePublisher) location. You will probably have to clone the entire repository in order to be able to grab the SRFP files. Open the downloaded project in your respective IDE and make sure to add `prticore.jar`, `prti1516e.jar`, `booster1516.jar`, as well as the NASA Java Astrodynamics Toolkit (JAT) libraries found in the `jat/lib` folder (`jatcore.jar`, `jatcoreNOSA.jar`), and finally `skf-1.5.0.jar` (found in the project's `lib` folder) to your classpath.

> [!TIP]
> If you get errors along the lines of `Unable to make field private final... module java.base does not "opens java.io"` while trying to start SRFP, try adding `--add-opens=java.base/java.io=ALL-UNNAMED` to the VM Arguments for your Java project.
> This issue occurs due to older versions of the SKF writing values directly to class fields at run-time. Since the release of JDK 11, this requires explicit access to be specified for the Java VM, and that's exactly what the supplied argument does.

## Putting It All Together

Now that everything is in place, we're ready to spin up a SpaceFOM federation execution for local testing.

1. Make sure that Pitch pRTI is running.
2. Run `start.sh` if you are on macOS/Linux or `start.bat` on Windows to start `SpaceMaster`.
3. Type A and hit ENTER to start SpaceMaster in Automatic Mode.

![Initializing the SpaceMaster federate](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/blob/wiki-resources/environment_setup/environment_setup_1.png)

4. Run the `SpaceReferenceFramePublisher` federate.

![The SEE 2027 federation execution with SpaceMaster and SpaceReferenceFramePublisher](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/blob/gh-pages/wiki/environment_setup/environment_setup_2.png)

If all goes well, the federation execution should have automatically initialized and started. You can verify that things are functional by clicking on the Time Table button under the federation name (in my case I called it `SEE 2027`) on the left panel of pRTI. If the HLA logical time is incrementing (look at the `Granted to` column), it means that the simulation time is advancing and we're all set.

![The Time Table tab showing the advancement of logical time for the federation execution](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/blob/wiki-resources/environment_setup/environment_setup_3.png)

Now, try running your federate and get it to join the federation execution. You can see the final result below.

![The final SEE 2027 federation execution with SpaceMaster, SpaceReferenceFramePublisher, and our federate connected altogether](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/blob/wiki-resources/environment_setup/environment_setup_4.png)

With this, you have a working local environment for SEE set up on your machine. You have to re-do the steps described in this particular section every time you want to test your federates.

## Notes

[1] Since most SEE federates are simulations of physical objects situated in the South Pole-Aitken basin region, it is sufficient to use the `AitkenBasinLocalFixed` and `SeeLunarSouthPoleBaseLocalFixed` references frames for modeling physical objects. Although this can be different if your simulation operates at a different point in space such as, let's say Mars or the Earth-Moon system.