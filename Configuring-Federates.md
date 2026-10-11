Every federate created with the SKF is required to supply a configuration file. The framework uses [property file](https://en.wikipedia.org/wiki/.properties) format to define and parse federate configurations. Each line describes a property as a key-value pair. Below are the supported configuration parameters.

* `rtiAddress` (String): The address of the machine hosting the RTI. It is expressed as `<IP_ADDRESS>:<PORT_NUMBER>`.
* `federationName` (String): Name of the SpaceFOM federation execution the federate will participate in.
* `federateName` (String): Preferred name for your federate. If another federate has already taken the name supplied in the configuration file, the framework will attempt to append a number at the end of the federate's name in an effort to mitigate the name clash.
* `federateRole` (String): The role played by your federate in accordance with the SpaceFOM. Supported values are "Early" or "Late" (lower or upper case works). Almost every SEE federate is a late joiner.
* `federateType` (String): The category this federate belongs to.
* `lookahead` (Integer): The look ahead interval of the SpaceFOM federation execution. This corresponds to the look ahead interval enforced by the Master federate.
* `maxThreads` (Integer): An optional field to specify the number of threads that can be employed in the framework's internal thread pool in order to resolve callbacks and other asynchronous operations.
* `fomDirectory` (String): Path to the directory where FOM module extensions are placed.