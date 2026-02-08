# Tour de SKF

Welcome to SKF 2.0! In this version of the library, the workflow has seen a massive overhaul, along with the concepts that you need to know in order to use the library effectively in your projects. This document is a deep dive into the library's features and how things fit in the grand scheme.

## Choosing Your Starting Point

The Starter Kit Framework (SKF) provides federate implementation (classes) that wrap around the HLA Java API services, saving you considerable time and effort when developing new federates. The framework allows you to choose from three implementations; each offering a certain level of functionality, allowing you to pick whichever works best for your requirements:

* [`SKBaseFederate`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html): The base federate implementation that comes with a thin layer of features such as connecting to the RTI, joining federation executions, object instance management and interactions.
* [`SEEAbstractFederate`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SEEAbstractFederate.html): This federate inherits the functionality provided by `SKBaseFederate` and has SpaceFOM-specific methods for time management, executive mode transitions, and synchronization points.
* [`SEELateJoinerFederate`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SEELateJoinerFederate.html): Further building on top of `SEEAbstractFederate`, this federate is a complete implementation of a late joiner [1] in the SpaceFOM standard. It includes automatic initialization and executive mode transition procedures.

The `SEELateJoinerFederate` is the quickest and recommended way to get started with building your federate. Since every SEE federate is almost certainly guaranteed to be a late joiner, you will benefit from not having to re-implement executive operations. More experienced users may wish to build custom federates, in which case, using the `SEEAbstractFederate` makes sense. It also serves as a pathway for migrating legacy 1.5 federates to 2.0 (see the [porting guide](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/wiki/Porting-Guide) for more information). Finally, if you intend to build a SpaceFOM application from scratch with minimum scaffolding, `SKBaseFederate` will be your best bet.

A federate ambassador is required by these federate implementations to work. It handles RTI callbacks [2] and exists separately in order to allow independent changes to how callbacks are dealt. Much like federates, there are two federate ambassadors in the framework:

* [`SKFederateAmbassador`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKFederateAmbassador.html): Complements the `SKBaseFederate` and manages RTI callbacks for all operations supported by this federate type.
* [`SEEFederateAmbassador`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SEEFederateAmbassador.html): Extends `SKFederateAmbassador` and manages RTI callbacks for `SEEAbstractFederate` and its descendants.

Choosing one here does not require much thought. If you are using `SKBaseFederate`, use `SKFederateAmbassador`. Otherwise, use `SEEFederateAmbassador`, because unlike the federates, you will rarely have any reason to modify it.

### Configuration

Each federate implementation digests configuration settings and applies them when joining the federation execution. These settings have to be supplied in a configuration file that follows the [.properties](https://en.wikipedia.org/wiki/.properties) format, and will typically look something like this:

```
rtiAddress = localhost:8989
federationName = SEETestEnvironment
federateName = Spacecraft
federateType = Utility
federateRole = late
...
```

The configuration file **must be** on the project classpath in order for the federate to start. You can read about the supported configuration parameters in detail [here](https://github.com/SMASH-Lab/SEE-HLA-Starter-Kit/wiki/Configuring-Federates).

### Using the Late Joiner Federate

The late joiner implementation bundled with the SKF condenses the executive operations of a SpaceFOM late joiner federate to be as straightforward as possible.

```java
public class RoverFederate extends SEELateJoinerFederate {
    private static final File confFile = new File("rover_federate.conf");

    public RoverFederate(SEEFederateAmbassador federateAmbassador, FederateConfiguration federateConfiguration) {
        super(federateAmbassador, federateConfiguration);
    }

    @Override
    public void declareClasses() {
        // ...
    }

    @Override
    public void declareObjectInstances() {
        // ...
    }

    @Override
    public void update() {
        // ...
    }

    public static void main(String[] args) {
        FederateConfiguration config = FederateConfiguration.Factory.create(confFile);
        RoverFederate federate = new RoverFederate(new SEEFederateAmbassador(), config);
        federate.configureAndStart();
    }
}
```

As explained above, the federate expects a configuration file with the parameters needed for initialization, which is passed to the `RoverFederate`. It is then started by calling the `configureAndStart()` method.

The three methods of concern to us here are:

1. `declareClasses()`: All object and interaction classes that need to be published/subscribed are declared here using the [`publishObjectClass()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#publishObjectClass(java.lang.Class)), [`subscribeObjectClass()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#subscribeObjectClass(java.lang.Class)), [`publishInteractionClass()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#publishInteractionClass(java.lang.Class)), and [`subscribeInteractionClass()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#subscribeInteractionClass(java.lang.Class)).
2. `declareObjectInstances()`: Object instances used in your simulation have to be registered in this step. See the next section for more information about creating object instances.
3. `update()`: This method is called at each time step to run the miscellaneous jobs that are performed by the federate; here that action would probably be the movement of rovers on the lunar surface. 

## Data Models

The HLA standard uses a robust hierarchical system known as the Federation Object Model (FOM) for data exchange. The object model specifies two principal concepts: objects and interactions.

An object class represents something that has *attributes* and **persists** in the federation execution. Instances of object classes can be created, and will possess values for these attributes. Object instances may be updated and deleted as well. Every object class has `HLAobjectRoot` as its common ancestor.

An interaction class, on the otherhand, represents something ephemeral and defines its values as *parameters*. Interactions essentially function as short-hand messages or events that can be transmitted among federates participating in the federation execution. Every interaction class has `HLAinteractionRoot` as its common ancestor.

One other important concept associated with the FOM is *data types*. HLA standardizes the data types that can be used in the federation execution. By default, some basic types are already included with the standard such as `HLAinteger32BE`, `HLAfloat64LE`, `HLAunicodeString` etc. It is possible to build more complex data types from these elementary types, which is exactly what the SpaceFOM does. Each object attribute and interaction parameter has to map to a supported data type in the FOM.

> [!NOTE]
>  The RTI cannot interpret Java data types as-is. They have to be represented as **byte arrays** of a supported HLA data type, thus demanding conversion. For example, a `String` in Java could equate to `HLAunicodeString`. Data transformation occurs when you send the data to the RTI, and the `String` is converted to `HLAunicodeString` (called **encoding**); and again when you receive data from the RTI, and the `HLAunicodeString` is converted to a Java `String` (called **decoding**).

### Coders

To resolve the encoding/decoding conundrum, the SKF provides *coders*. These function as an intermediary for transforming HLA data types into their native Java equivalents and vice versa.

```java
interface Coder<T> {
    byte[] encode(T element);
    T decode(byte[] buffer);
    // ...
}
```

Here, `T` represents the native Java type. Taking our earlier example, the `encode()` method will accept a `String` value and return it as a byte array which can then be sent to the RTI. Similarly, the `decode()` method will take in a byte array and convert it to a `String`.

Following is an example of how the framework internally translates `HLAunicodeString`. An `EncoderFactory` object (part of the HLA Java API) is required to generate any new HLA data type, similar to how you would do `Object o = new Object()` to create a new Java object. The `coder` variable is where the byte array equivalent of the `String` is written to and read from.

```java
public class HLAunicodeStringCoder implements Coder<String> {
    private final HLAunicodeString coder;

    public HLAunicodeStringCoder(){
        // The SKF stores important HLA objects like the RtiAmbassador and EncoderFactory
        // in the HLAUtilityFactory class.
        EncoderFactory encoderFactory = HLAUtilityFactory.INSTANCE.getEncoderFactory();
        this.coder = encoderFactory.createHLAunicodeString();
    }

    @Override
    public String decode(byte[] buffer) throws DecoderException {
        coder.decode(buffer);
        return coder.getValue();
    }

    @Override
    public byte[] encode(String element) {
        coder.setValue(element);
        return coder.toByteArray();
    }
    
    // ...
}
```

The framework employs coders to automatically translate values back and forth for object instance attributes and interaction parameters. Coders for most of the elementary HLA data types are already included in [`org.see.skf.util.encoding.*`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/util/encoding/package-summary.html) package, so you don't have to write them yourself.

### Objects

The SpaceFOM comes with a few object classes you can use to represent your simulated entities. The entire object hierarchy looks like this:

```
.
└── HLAobjectRoot/
    ├── PhysicalEntity/
    │   └── DynamicalEntity
    ├── PhysicalInterface
    └── ReferenceFrame
```

Let's take `PhysicalEntity` as an example. The FOM defines it as "the highest-level object class in the SpaceFOM hierarchy. This object class provides attributes that describe an entity's location in time and space". `PhysicalEntity` has a number of attributes - we'll specifically look at `state` and `acceleration`:

* **State**: A four-dimensional representation of the entity's translational and rotational state with respect to its reference frame.
* **Acceleration**: A 3-vector that specifies the acceleration of the entire body frame origin with respect to the parent reference frame.

We can use a Java class to represent this object class with the SKF as follows:

```java
@ObjectClass(name = "HLAobjectRoot.PhysicalEntity")
public class PhysicalEntity {
    @Attribute(name = "state", coder = SpaceTimeCoordinateStateCoder.class, scope = ScopeLevel.PUBLISH)
    private SpaceTimeCoordinateState state;
    
    @Attribute(name = "acceleration", coder = Vector3DCoder.class, scope = ScopeLevel.SUBSCRIBE)
    private Vector3D acceleration;
    
    // ...More attributes.
    
    public PhysicalEntity() {
        state = new SpaceTimeCoordinateState();
        // ...More initialization statements.
    }
    
    public SpaceTimeCoordinateState getState() { return state; }
    public void setState(SpaceTimeCoordinateState state) { this.state = state; }
    
    public void setAcceleration(Vector3D acceleration) { this.acceleration = acceleration; }
    public Vector3D getAcceleration() { return acceleration; }
    
    // ...More getters and setters.
}
```

There's a lot of information to unpack here, so let's take things step by step.

#### @ObjectClass

In order for the framework to know that a particular Java class represents an HLA object class, the `@ObjectClass` annotation must be attached to it, along with the name of the HLA object class that it corresponds to in the FOM - here, that would be `PhysicalEntity`.

The lineage of the object class has to be supplied in the name field of the `@ObjectClass` annotation. The hierarchy level is denoted by the `.` (period) operator. `PhysicalEntity` inherits from `HLAobjectRoot`, hence `HLAobjectRoot.PhysicalEntity` is passed as the name. If we were using a `DynamicalEntity`, then the name would have been `HLAobjectRoot.PhysicalEntity.DynamicalEntity`.

#### @Attribute

Class fields that correspond to an object class' attributes are marked by the `@Attribute` annotation. This annotation supports the following three fields:

* `name` (Mandatory): The name of the object class attribute this field corresponds to in the FOM. The "state" and "acceleration" attributes both belong to the PhysicalEntity object class.
* `coder` (Mandatory): As mentioned earlier, object class attributes use data types supported by the FOM. An appropriate coder for the FOM data type used by this attribute has to be passed to the coder field.
* `scope` (Optional): Attributes can be published, subscribed, or both. This can be explicitly declared with the use of `ScopeLevel`. In the above example, `name` will only be published and acceleration will only be subscribed. If the scope field is absent, the framework will assume you want to publish AND subscribe the attribute. For debugging purposes, you can prevent the attribute from being declared to the RTI by using `ScopeLevel.NONE`.

#### Creating Object Instances

With the object class defined, an object instance can be instantiated and registered at the RTI with the [`registerObjectInstance()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#registerObjectInstance(java.lang.Object)) method available in the federate implementations bundled with the SKF.

```java
public class RoverFederate extends SEELateJoinerFederate() {
    private PhysicalEntity rover;
    
    // ...
    
    public void declareObjectInstances() {
        rover = new PhysicalEntity();
        
        // If you don't want to use a specific name for the object.
        registerObjectInstance(rover);
        
        // In case you have a name in mind, you can use it.
        registerObjectInstance(rover, "lunar_rover");
    }
}
```

Keep in mind that the name you want to use for an object instance **may not** always be available. It could be in use for another federate's object instance, in which case, the federate will rely on the RTI to provide a unique name.

#### Updating Object Instances

When the values of an object instance change locally (within your simulation), they are **not automatically shared** with the RTI. You have to manually use the [`updateObjectInstance()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#updateObjectInstance(java.lang.Object)) method to share the updated attributes with other federates in the federation execution.

```java
public class RoverFederate extends SEELateJoinerFederate() {
    private PhysicalEntity rover;
    
    // ...
    
    public void update() {
        // ...
        updateObjectInstance(rover);
    }
}
```

Typically this will happen within the [`update()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SEEAbstractFederate.html#update()) loop of your federate, where objects and other data is updated at each time step. As a word of caution, make sure to update your objects sparingly, and only when necessary, to avoid overwhelming the RTI with redundant calls.

#### Deleting Object Instances

To delete an object instance that was previously registered with the RTI, you simply call the [`deleteObjectInstance()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#deleteObjectInstance(java.lang.Object,boolean)) method.

```java
public class RoverFederate extends SEELateJoinerFederate() {
    private PhysicalEntity rover;
    private boolean journeyCompleted = false;
    
    // ...
    
    public void update() {
        // ...
        
        // If the rover has completed its journey, delete it.
        if (journeyCompleted) {
            deleteObjectInstance(rover);
        }
    }
}
```

#### Querying (Remote) Object Instances

An object instance is said to be *remote* if it is owned by another federate. When you subscribe to an object class, say a SpaceFOM `ReferenceFrame`, your federate will discover remote instances of that class. This could lead to the discovery of multiple frames like `AitkenBasinLocalFixed`, `SolarSystemBarycentricInertial` etc. However, the federate also needs to request the latest attribute values for those instances in order to read things like the position, rotation data of those frames.

Thankfully, the framework bears that burden for you and conveniently stores all remote object instances into a list that you can query. Each federate implementation comes with the [`queryRemoteObjectInstance()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#queryRemoteObjectInstance(java.lang.String)) method that can be used for this purpose.

```java
public class RoverFederate extends SEELateJoinerFederate() {
    private ReferenceFrame aitkenBasinFrame;
    
    // ...
    
    public void declareObjectClasses() {
        // We subscribe to the reference frame class.
        subscribeObjectClass(ReferenceFrame.class);
        // ...
    }
    
    // ...
    
    public void update() {
        // ...
        
        // We discover the Aitken basin reference frame.
        Object aitkenBasinObject = queryRemoteObjectInstance("AitkenBasinLocalFixed");
        if (aitkenBasinObject != null) {
            // Type-cast it to ReferenceFrame class.
            aitkenBasinFrame = (ReferenceFrame) aitkenBasinObject;
        }
        
        // ...
    }
}

@ObjectClass(name = "HLAobjectRoot.ReferenceFrame")
class ReferenceFrame {
    @Attribute(name = "name", coder = HLAunicodeStringCoder.class, scope = ScopeLevel.SUBSCRIBE)
    private String name;
    
    @Attribute(name = "parent_name", coder = HLAunicodeStringCoder.class, scope = ScopeLevel.SUBSCRIBE)
    private String parentName;
    
    @Attribute(name = "state", coder = SpaceTimeCoordinateStateCoder.class, scope = ScopeLevel.SUBSCRIBE)
    private SpaceTimeCoordinateState state;
    
    public void setName(String name) { this.name = name; }
    public String getName() { return name;}

    // ...
}
```

Here, we define the ReferenceFrame class and subscribe to it. Then, we check to see if the object instance representing the `AitkenBasinLocalFixed` reference frame is available or not. If it is, we cast and store it in the `aitkenBasinFrame` variable.

> [!WARNING]
> You need to manually type cast the queried object instance to a suitable class because the framework has no runtime type information about the object instance.

### Interactions

Defining interaction classes works in a similar vein as object classes. The major difference being the use of the `@InteractionClass` annotation instead and `@Parameter` in place of `@Attribute`.

```java
@InteractionClass(name = "HLAinteractionRoot.SpaceshipDockingRequest")
public class SpaceshipDockingRequest {
    @Parameter(name = "SourceObject", coder = HLAunicodeStringCoder.class, scope = ScopeLevel.PUBLISH)
    private String sourceObject;
    
    @Parameter(name = "TargetObject", coder = HLAunicodeStringCoder.class, scope = ScopeLevel.PUBLISH)
    private String targetObject;
    
    // ...More parameters.
    
    public SpaceshipDockingRequest() {
        sourceObject = "";
        targetObject = "";
        // ...More initialization statements.
    }
    
    public String getSourceObject() { return sourceObject; }
    public void setSourceObject(String sourceObject) { this.sourceObject = sourceObject; }
    
    public void setTargetObject(String targetObject) { this.targetObject = targetObject; }
    public Vector3D getTargetObject() { return targetObject; }
    
    // ...More getters and setters.
}
```

Parameters only accept the `name` and `coder` fields. The `scope` field is limited to object class attributes because interactions and their parameters are published/subscribed in whole. Parameters cannot be selectively published/subscribed.

#### Sending Interactions

An interaction can be sent by calling the [`sendInteraction`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#sendInteraction(java.lang.Object)) method. In the example below, we define the interaction class CargoPickedUpInteraction, which is sent when a payload has been acquired by a rover.

```java
public class RoverFederate extends SEELateJoinerFederate() {
    private PhysicalEntity rover;
    private boolean cargoPickedUp = false;
    
    // ...
    
    public void update() {
        // ...
        
        // If the rover has picked up some cargo, send an interaction.
        if (cargoPickedUp) {
            // The rover has picked up 100 units of cargo payload.
            CargoPickedUpInteraction cargoPickedUp = new CargoPickedUpInteraction("lunar_rover", 100);
            sendInteraction(cargoPickedUp);
        }
    }
}

@InteractionClass(Name = "HLAinteractionRoot.CargoPickedUpInteraction")
class CargoPickedUpInteraction {
    @Parameter(name = "Vehicle", coder = HLAUnicodeStringCoder.class)
    private String vehicle;
    
    @Parameter(name = "Quantity", coder = HLAinteger32BECoder.class)
    private int quantity;
    
    public CargoPickedUpInteraction() {
        vehicle = "";
        quantity = 0;
    }
    
    public CargoPickedUpInteraction(String vehicle, int quantity) {
        this.vehicle = vehicle;
        this.quantity = quantity;
    }
    
    private String getVehicle() { return vehicle; }
    private void setVehicle(String vehicle) { this.vehicle = vehicle; }
    
    private int getQuantity() { return quantity; }
    private void setQuantity(int quantity) { this.quantity = quantity; }
}
```

### Conformance

Java classes that represent object and interaction classes **must** conform to the following rules (that borrow elements of the popular [JavaBeans](https://en.wikipedia.org/wiki/JavaBeans) standard):

1. A constructor that accepts zero arguments. Additionally, all attributes are recommended to be initialized to some default value in the constructor to avoid undefined behavior.

```java
@ObjectClass(name = "HLAobjectRoot.PhysicalEntity")
public class PhysicalEntity {
    // Zero-arg constructor.
    public PhysicalEntity() {
        // Initialization to arbitrary values.
        state = new SpaceTimeCoordinate();
        acceleration = Vector3D.of(0, 0, 0);
        // ... 
    }
    
    public PhysicalEntity(SpaceTimeCoordinateState state, Vector3D acceleration) {
        this.state = state;
        this.acceleration = acceleration;
        // ...
    }
}
```

> [!NOTE]
> You can still have constructors that accept more than zero arguments in addition to a zero-argument constructor as seen above.

2. All fields are marked as private, thus preventing them from being read/written directly.

```java
@Attribute(name = "acceleration", coder = Vector3DCoder.class, scope = ScopeLevel.PUBLISH)
private Vector3D acceleration;
// ...
```

3. All fields **must** have a getter and setter to allow the framework to perform automatic read/write operations. The names of the getters and setters must follow the `camelCase` notation.

```java
public void setAcceleration(Vector3D acceleration) { this.acceleration = acceleration; }
public Vector3D getAcceleration() { return acceleration; }
```

## Events

The lifetime of a distributed simulation is **event**ful, to say the least; with possibilites ranging from the creation/deletion of entities to the dispatch of messages. The SKF treats these occurrences as *events*. In order to manage them, a model inspired by the event-driven programming approach of libraries such as Swing is used.

Under said model, a *listener* is tuned in and waiting for a type of event to occur. As soon as that event is triggered, the listener is immediately notified and executes a segment of code in response. The event-driven model is an abstraction of the HLA callback system that we looked at earlier. Currently, the SKF supports three kinds of events: [`RemoteObjectInstanceListener`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/RemoteObjectInstanceListener.html), [`PropertyChangeListener`](https://docs.oracle.com/en/java/javase/11/docs/api/java.desktop/java/beans/PropertyChangeListener.html), and [`InteractionListener`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/InteractionListener.html)

### RemoteObjectInstanceListener

This listener is fired when an event concerning a remote object instance happens in the federation execution.

```java
interface RemoteObjectInstanceListener {
    void instanceAdded(String name, Object objectInstanceElement);
    void instanceRemoved(String name);
}
```

The reference provided in the `instanceAdded()` method (`objectInstanceElement`) is of the type [`java.lang.Object`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html). As a consequence, you won't be able to call the specific methods of the class this actually belongs to. For example, if we had a spacecraft class, it would probably look something like this:

```java
@ObjectClass(name = "HLAobjectRoot.PhysicalEntity.DynamicalEntity")
public class Spacecraft {
    @Attribute(name = "state", coder = SpaceTimeCoordinateStateCoder.class)
    private SpaceTimeCoordinateState state;
    
    // ...More attributes

    public Spacecraft() {
        // ...
    }

    public SpaceTimeCoordinateState getState() {}
    public void setState() {}
    // ...More getters and setters
}
```

When a remote spacecraft is created and your federate is subscribed to the `DynamicalEntity` object class, it receives the event and the `instanceAdded()` method is called. If you wanted to get the `SpaceTimeCoordinateState` of this spacecraft instance, you would need to call the `getState()` method. Unfortunately, that won't be possible, because the reference provided is `java.lang.Object`, which has no `getState()` method. So, you have to type cast it to the `Spacecraft` class as shown below.

```java
public class SpacecraftListener implements RemoteObjectInstanceListener {
    void instanceAdded(String name, Object objectInstanceElement) {
        if (objectInstanceElement instanceof Spacecraft) {
            Spacecraft sp = (Spacecraft) objectInstanceElement;
            System.out.println("Spacecraft <" + name + "> State: " + sp.getState());
            // Spacecraft <Millenium Falcon> State [(-1000.0, 1000.0, 100.0)...]
        }
    }
}
```

> [!WARNING]
> A remote object instance listener is fired whenever any remote object instance is created. It is imperative to check whether the object belongs to that particular class before performing a cast, otherwise an exception will be thrown.

Similarly, when a remote object instance is deleted, the `instanceRemoved()` method is called. When this happens, you're only provided the name of the deleted instance (Millenium Falcon in this case). Beyond this point, it's recommended to stop using any references to the remote object instance because the data is effectively **obsolete**.

> [!IMPORTANT]
> The remote object instance listener has to be registered with the federate in order to be provided with events. This can be done by calling [addRemoteObjectInstanceListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#addRemoteObjectInstanceListener(org.see.skf.core.RemoteObjectInstanceListener)). To remove the listener, call [removeRemoteObjectInstanceListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#removeRemoteObjectInstanceListener(org.see.skf.core.RemoteObjectInstanceListener)).

### PropertyChangeListener

To be made aware of updates to a remote object instance, you use the [`PropertyChangeListener`](https://docs.oracle.com/en/java/javase/11/docs/api/java.desktop/java/beans/PropertyChangeListener.html). 

On top of that, the object class whose instances you want to monitor must extend the [`PropertyChangeSubject`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/PropertyChangeSubject.html) class, which will allow the framework to dispatch events to registered property change listeners:

```java
@ObjectClass(name = "HLAobjectRoot.PhysicalEntity.DynamicalEntity")
public class Spacecraft extends PropertyChangeSubject {
    @Attribute(name = "state", coder = SpaceTimeCoordinateStateCoder.class)
    private SpaceTimeCoordinateState state;
    
    // ...More attributes

    public Spacecraft() {
        // ...
    }

    public void setState() {}
    public SpaceTimeCoordinateState getState() {}
    // ...More getters and setters
}
```

A *property* in this context refers to each of the attributes of the Java class. When one of these properties changes (happens when the remote object instance attributes are updated), your registered listener will receive a `propertyChanged()` event with the new and old values for comparison.

> [!IMPORTANT]
> A property change listener has to be registered with the object in order to be provided with events. This can be done by calling [addPropertyChangeListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/PropertyChangeSubject.html#addPropertyListener(java.beans.PropertyChangeListener)). To remove the listener, call [removePropertyChangeListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/PropertyChangeSubject.html#removePropertyListener(java.beans.PropertyChangeListener)).

### InteractionListener

When an interaction is received from the RTI, registered interaction listeners are triggered and call the [`received()`](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/InteractionListener.html#received(java.lang.Object)) method.

```java
interface InteractionListener {
    void received(Object interactionElement);
}
```

As with remote object instance listeners, the received interaction is of the type `java.lang.Object`, so you need to cast it to a specific interaction class in order to use it.

```java
public class SpacecraftDockingRequestListener implements InteractionListener {
    void received(Object interactionElement) {
        if (interactionElement instanceof SpacecraftDockingRequest) {
            SpacecraftDockingRequest dockingRequest = (SpacecraftDockingRequest) interactionElement;
            System.out.println("Docking request from <" + dockingRequest.getSource() + "> .");
            // Docking Request from <Millenium Falcon>.
        }
    }
}
```

> [!IMPORTANT]
> An interaction listener has to be registered with the federate in order to be provided with events. This can be done by calling [addInteractionListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#addInteractionListener(org.see.skf.core.InteractionListener)). To remove the listener, call [removeInteractionListener()](https://smash-lab.github.io/SEE-HLA-Starter-Kit/docs/org/see/skf/core/SKBaseFederate.html#addInteractionListener(org.see.skf.core.InteractionListener)).

## Conclusion

That's it! We've covered most of the important concepts you need to know in order to use the SKF. Have a look at the other pages on this wiki to learn more about using the framework for your projects. Also consult the example code in [this](https://github.com/SMASH-Lab/SEE-Tutorial/tree/main) repository to see how these concepts are applied.

## Notes

[1] In the SpaceFOM standard, early joiner federates join prior to the start of the federation execution whereas late joiners participate *after* that point.

[2] The result of an operation returned by the RTI is referred to as a *callback*. For instance, making a request to the RTI to get the latest attribute values for an object instance is a *call*. The latest values returned by the RTI is the *callback*.