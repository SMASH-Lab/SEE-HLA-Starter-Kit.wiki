Every federate created with the SKF is required to supply a configuration file. By default, the framework uses [property file](https://en.wikipedia.org/wiki/.properties) format to define and parse federate configurations. Each line describes a property as a key-value pair. Below are the supported configuration parameters.

* `rtiAddress` (String): The address of the machine acting as the RTI. It can be expressed as `<IP_ADDRESS>:<PORT_NUMBER>`.
* `federationName` (String): Name of the SpaceFOM federation execution.
* `federateName` (String): Preferred name for your federate. If another federate has already taken the name supplied in the configuration file, the framework will attempt to append a number like 1 or 2 at the end of the federate's name.
* `federateRole` (String): The role played by your federate in accordance with the SpaceFOM. It boils down to three choices: "Master", "Early" or "Late". Almost every SEE simulation is guaranteed to be a late joiner.
* `federateType` (String): A term describing the category this federate belongs to.
* `lookahead` (Integer): The look ahead interval of the SpaceFOM federation execution. This corresponds to the look ahead interval enforced by the Master federate.
* `asynchronousDelivery` (Boolean): The federate will receive messages from the RTI in-between time step transitions. This parameter will be ignored when using the `SEELateJoinerFederate` class because asynchronous delivery precludes determinism and can lead to undefined behavior. It is recommended to only  enable this setting if your federate is an early joiner.
* `timeRegulating` (Boolean): The RTI will regulate the federate's time axis.
* `timeConstrained` (Boolean): The RTI will constrain the federate's time advancement.
* `fomDirectory` (String): Path to the directory where FOM module extensions are placed.