## Tour de SKF

Welcome to SKF 2.0! In this version of the library, the workflow has seen a massive overhaul, along with the concepts that you need to know in order to use the library effectively in your projects. This document is a deep dive into the library's features and how things fit in the grand scheme.

## Choosing Your Starting Point

The Starter Kit Framework (SKF) provides federate implementation (classes) that wrap around the HLA Java API services, saving you considerable time and effort when developing new federates. The framework allows you to choose from three implementations; each offering a certain level of functionality and you can pick whichever works best for your requirements:

* `SKBaseFederate`: The base federate implementation that comes with a thin layer of features such as connecting to the RTI, joining federation executions, object instance management and interactions.
* `SEEAbstractFederate`: This federate inherits the functionality provided by `SKBaseFederate` and has SpaceFOM-specific methods for time management, executive mode transitions, and synchronization points.
* `SEELateJoinerFederate`: Further building on top of `SEEAbstractFederate`, this federate is a complete implementation of a late joiner [1] in the SpaceFOM standard. It includes automatic initialization and executive mode transition procedures.

The `SEELateJoinerFederate` is the quickest way to get started with building your federate. Since every SEE federate is almost certainly guaranteed to be a late joiner, you will benefit from not having to re-implement executive operations. More experienced users may wish to build custom federates, in which case, using the `SEEAbstractFederate` makes sense. It also serves as a pathway for migrating legacy 1.5 federates to 2.0 (see the [porting guide](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/wiki/Porting-Guide) for more information). Finally, if you intend to build a SpaceFOM application from scratch with minimum scaffolding, `SKBaseFederate` will be your best bet.

A federate ambassador is required by these federate implementations to work. It handles RTI callbacks [2] and exists separately in order to allow independent changes to how callbacks are dealt. Much like federates, there are two federate ambassadors in the framework:

* `SKFederateAmbassador`: Complements the `SKBaseFederate` and manages RTI callbacks for all operations supported by this federate type.
* `SEEFederateAmbassador`: Extends `SKFederateAmbassador` and manages RTI callbacks for `SEEAbstractFederate` and its descendants.

Choosing one here does not require much thought. If you are using `SKBaseFederate`, use `SKFederateAmbassador`. Otherwise, use `SEEFederateAmbassador`, because unlike the federates, you will rarely have any reason to modify it.

## Configuration

The framework digests configuration settings for your federate and applies them when joining the federation execution. These settings have to be supplied in a configuration file that follows the [.properties](https://en.wikipedia.org/wiki/.properties) format, and will typically look something like this:

```
rtiAddress = localhost:8989
federationName = SEETestEnvironment
federateName = Spacecraft
federateType = Utility
federateRole = late
...
```

The configuration file **must be** on the project classpath in order for the federate to start. You can read about the supported configuration parameters in detail [here](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/wiki/Configuring-Federates).

## Data Models

The HLA standard uses a robust model known as the Federation Object Model (FOM) for data exchange. The object model specifies two principal concepts: objects and interactions. 

An object class represents something that has *attributes* and persists in the federation execution. Instances of objects can be created, and will exist as standalone entities that possess values for these attributes. Object instances may be updated and deleted as well.

An interaction class, on the otherhand, represents something ephemeral and defines its values as *parameters*. Interactions essentially function as short-hand messages that can be transmitted among federates participating in the federation execution.

One other important concept associated with HLA FOMs is *data types*. HLA standardizes the data types that can be used in the federation execution. By default, some basic types are already included with the standard such as `HLAinteger32BE`, `HLAunicodeString` etc. It is possible to build more complex data types from these elementary types, which is exactly what the SpaceFOM and others do. Each object attribute and interaction parameter has to map to a supported data type in the FOM.

N.B. The RTI cannot interpret Java data types as-is. They have to be represented as **byte arrays** of a supported HLA data type, thus demanding conversion. For example, A `double` in Java (64-bit floating point number) could be equated to `HLAfloat64LE` or `HLAfloat64BE` in HLA. Your data needs to be transformed in two situations: 1) You send the data to the RTI, and the `double` is converted to `HLAfloat64BE` (called **encoding**). 2) You receive data from the RTI and the `HLAfloat64BE` is converted to a Java `double` (called **decoding**)

### Coders

To resolve the encoding/decoding conundrum, the SKF provides *coders*. These are an intermediary for transforming HLA data types to their native Java equivalents and vice versa.

```java
interface Coder<T> {
    byte[] encode(T element);
    T decode(byte[] buffer);
}
```

Here, `T` represents the native Java type. Taking the previous example of using `double` and `HLAfloat64BE` from earlier, the `encode()` method will accept a `double` value and return it as a byte array which can then be sent to the RTI. Similarly, the `decode()` method will take in a byte array and convert it to a `double`.

Following is an example how how the framework internally translates `HLAfloat64BE`. An `EncoderFactory` object (part of the HLA Java API) is required to generate any new HLA data type, similar to how you would do `Object o = new Object()` to create a new Java object. The `coder` variable is where the byte array equivalent of the `double` is written to and read from.

```java
public class HLAfloat64BECoder implements Coder<Double> {
    private final HLAfloat64BE coder;

    public HLAfloat64BECoder() {
        EncoderFactory encoderFactory = HLAUtilityFactory.INSTANCE.getEncoderFactory();
        this.coder = encoderFactory.createHLAfloat64BE();
    }

    @Override
    public Double decode(byte[] buffer) throws DecoderException {
        coder.decode(buffer);
        return coder.getValue();
    }

    @Override
    public byte[] encode(Double element) {
        coder.setValue(element);
        return coder.toByteArray();
    }
}
```

The framework employs coders to automatically translate values back and forth for object instance attributes and interaction parameters.

### Objects



### Interactions



## Events



## Taking Things Further


## Notes

[1] In the SpaceFOM standard, early joiner federates join prior to the start of the federation execution whereas late joiners participate *after* that point.

[2] The result of an operation returned by the RTI is referred to as a *callback*. For instance, making a request to the RTI to get the latest attribute values for an object instance is a *call*. The latest values returned by the RTI is the *callback*.