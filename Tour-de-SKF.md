## Introduction

Welcome to SKF 2.0! In this version of the library, the workflow has seen a massive overhaul, along with the concepts that you need to know in order to use the library effectively in your projects. This document is a deep dive into the library's features and how things fit in the grand scheme.

## Choosing Your Difficulty

The SKF comes with federate implementation (classes) that wrap around the HLA API services and save you from having to write boilerplate code every time you need to create a new federate or add features to an existing one. In SKF 2.0, you can choose from three flavors of difficulty like you would in a video game: `SEELateJoinerFederate`, `SEEAbstractFederate`, and `SKBaseFederate`. Each offers a certain level of functionality, allowing you to choose one that works best based on your requirements.

* `SKBaseFederate`: The base-level federate implementation that includes a thin layer of features such as connecting to the RTI, joining federation executions, management of object instances (local and remote) and interactions.
* `SEEAbstractFederate`: Carried over from SKF 1.x, this federate builds on top of the functionality provided by `SKBaseFederate`. It also provides methods for time management, executive mode transitions, and synchronization points.
* `SEELateJoinerFederate`: A federate implementation that qualifies as a "late joiner" in the SpaceFOM standard and further builds on the `SEEAbstractFederate` to provide automatic initialization and executive mode transition procedures.

When starting out, it's a no brainer that the `SEELateJoinerFederate` offers the quickest way to get started with building your federate. Every SEE federate is almost certainly guaranteed to be a late joiner [1], so you'll benefit from not having to re-implement executive operations. With more experience, you may want to customize certain aspects of how your federate works under the hood, and that's when using `SEEAbstractFederate` makes sense; it also serves as pathway for migrating legacy simulations from SKF 1.5 to this version (explained in depth in the porting guide). Finally, if you want to build a SpaceFOM application from scratch with no scaffolding whatsoever, `SKBaseFederate` will be your best bet at achieving the maximum possible customization your heart desires.

Each one of these federates also requires a suitable federate ambassador to be passed in the constructor. The federate ambassador is used to handle callbacks from the RTI. It is separate from the federate classes in order to enable changes to how callbacks *should* be handled independently of the federate itself. Similar to the federates, there are two main federate ambassadors:

* `SKFederateAmbassador`: Designed to complement the `SKBaseFederate`, it manages RTI callbacks for operations supported by `SKBaseFederate`.
* `SEEFederateAmbassador`: This builds on top of `SKFederateAmbassador` and handles RTI callbacks for `SEEAbstractFederate` and its descendants.

Choosing one here doesn't require much thought. If you're using `SKBaseFederate`, then use `SKFederateAmbassador`. Otherwise just use `SEEFederateAmbassador` because unlike the federates, you will rarely have any reason to modify what's included in the federate ambassador.

## Configuration



## Events



## Data Models



## Objects



## Interactions



## Taking Things Further


## Notes

[1] In the SpaceFOM standard, early joiner federates join prior to the start of the federation execution whereas late joiners participate *after* that point.