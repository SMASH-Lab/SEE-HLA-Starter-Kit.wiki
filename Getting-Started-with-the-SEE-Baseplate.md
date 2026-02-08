# Getting Started with the SEE Baseplate

The project setup, maintenance, and deployment process can get cumbersome, especially when there are multiple dependencies and IDE configurations involved. This is why huge software projects tend to integrate dedicated build systems to handle those problems. With SKF 2.0, there is now a new starter template called [Baseplate](https://github.com/SMASH-Lab/SEE-Baseplate) that uses [Apache Maven](https://maven.apache.org/) to help you get started faster with developing your federates.

## Prerequisites

Make sure you have the following programs installed and ready to go:

1. Git (a recent version)
2. Java Development Kit (JDK) 11 or higher
3. Maven 3.9
4. An IDE with Maven integration (IntelliJ or Eclipse recommended)
5. Pitch pRTI 6.1 or higher

> [!IMPORTANT]
> Make sure Maven and Java are set to be on your system PATH or the commands shown in this tutorial won't work. 

## Cloning the Baseplate

Clone the SEE Baseplate project:

```sh
git clone https://github.com/SMASH-Lab/SEE-Baseplate.git
```

Make sure to read the README.md file in the project root and familiarize yourself with the project structure. Next, download the latest release of the SEE HLA Starter Kit from the [official repository](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/releases).

## Installing the pRTI and SKF Libraries

Open the Baseplate project you just cloned to your file system, in your favorite IDE. It will come as no surprise that the classes in the project will mostly all be highlighted in red with complaints from Maven about being unable to resolve the pRTI and SKF dependencies. This happens because Maven attempted to look for them in public repositories on the web, but failed to find anything. The Pitch pRTI libraries are proprietary and bundled with the application when you install it. On Windows, they should be all located in `C:\Program Files\Pitch pRTI 6\lib` and `~/Applications/Pitch pRTI 6/lib` on macOS. The three main pRTI libraries we care about are:

* `booster1516.jar`
* `prti1516-hla4.jar`
* `prticore.jar`

Now, navigate to the root of the Baseplate project directory and execute the following commands one-by-one. You have to replace the `<PATH-TO-JAR-FILE>` with the full path name of where the pRTI library is located as mentioned earlier. Also, ensure that you enter the correct version number for these libraries to avoid mismatches when you install a new version of the program later on. 

```sh
mvn install:install-file -Dfile="<PATH-TO-JAR-FILE>" -DgroupId="se.pitch" -DartifactId="booster1516" -Dversion="6.1.0" -Dpackaging=jar
mvn install:install-file -Dfile="<PATH-TO-JAR-FILE>" -DgroupId="se.pitch" -DartifactId="prti1516-hla4" -Dversion="6.1.0" -Dpackaging=jar
mvn install:install-file -Dfile="<PATH-TO-JAR-FILE>" -DgroupId="se.pitch" -DartifactId="prticore" -Dversion="6.1.0" -Dpackaging=jar
```

The exact same procedure applies to the SKF library as well. 

```sh
$ mvn install:install-file -Dfile="<PATH-TO-JAR-FILE>" -DgroupId="org.see" -DartifactId="skf" -Dversion="2.0.3" -Dpackaging=jar
```

Proceed to reload the project in your IDE and those errors should go away automatically, as Maven will find these dependencies now that they have been locally installed in your system.


### Local Testing Environment

>[!WARNING]
> This step requires you to have access to the [SEE Smackdown GitHub](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown) repository.

You need to have the following two federates to set up a local testing environment:

* **SpaceMaster**: The master federate that controls the SpaceFOM federation execution and also handles pacing i.e., the rate of time advancement.
* **SpaceReferenceFramePublisher**: A root reference frame publisher that creates the base references frames like `SolarSystemBarycentricInertial` that are used by most SEE federates.

Both can be downloaded from the SEE repository. Look for the [`PitchSpaceMaster.txt`](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown/blob/master/Federates/PitchSpaceMaster.txt) file and [`SpaceReferenceFramePublisher`](https://github.com/FlaSpaceInst/SEE-Sim-Smackdown/tree/master/Federates/SpaceReferenceFramePublisher) directory. Once you download the SpaceMaster federate, you need to edit the `master.conf` file inside the `conf/` directory:

```properties
# The address and port number can vary depending on which machine you're connecting to. If you're using localhost, it'll typically be as below.
master.federation.ipaddress = localhost
master.federation.port = 8989
# The federation name will probably be different too!
master.federation.federationname = "SEE 2026"

# ...

# Very important: This HAS to be the SpaceReferenceFramePublisher.
master.federation.rootreferenceframepublisher = "SpaceReferenceFramePublisher"

# ...
```

These are the only fields you need to worry about. Similarly, the `conf.json` file in SpaceReferenceFramePublisher also has to be changed:

```json
{
  ...
  // Here, just make sure the following settings mirror whatever you've changed in SpaceMaster.
  // N.B. crcHost is the "ipaddress" field and crcPort is the "port" field in SpaceMaster.
  "crcHost" : "localhost",
  "crcPort" : 8989,
  "federateName" : "SpaceReferenceFramePublisher",
  "federationName" : "SEE 2026",
  ...
}
```

SpaceMaster can be run via command line, however, SpaceReferenceFramePublisher needs to be opened in an IDE. Since it was written in the days of SKF 1.x, it has the best compatibility with Eclipse. Furthermore, you will have to lower your firewall before starting the program (due to the firewall testing service in SKF 1.x which has since been removed in 2.0), but you can turn it back on once the federate has completed initializing.

With these two running, the federation is officially in full execution. You can then connect the federates you have created.

> [!IMPORTANT]
> Since 2025, SEE hosts a SpaceFOM federation execution that is always online and can be connected to via the dedicated VPN infrastructure. If possible, it may be worth connecting your federates with the VPN to avoid the hassle of setting things up locally.

## Conclusion

Now that your project is completely set up to use Maven, you can easily add as many external libraries as you want, to help expedite development. What's pretty cool is that if you wish to deploy your federate as a runnable JAR file, Maven makes that pretty simple with its deployment options.