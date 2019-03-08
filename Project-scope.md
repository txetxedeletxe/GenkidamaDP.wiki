# Abstract
The **GenkidamaDP** project consists on creating an **environment** that will aid in writing high compute managerial programs to run distributively in many "compute devices". 

# Environment description
The environment includes the following elements:
* A network application protocol (**Genkidama**)
* An implementation of the "Compute Device" application side (**GenkidamaCD**).
* An implementation of the "Host" application side (**GenkidamaH**).
* A definition of an **API** of which **GenkidamaH** is a implementation and can be used to write applications

# Scope refinement
## API
The most important element of the environment in terms of functional requirements is the **API**. The API must be multi-layer. Each layer enables different levels of control at a different abstraction level. Top levels are very abstract and provide very little control over the processes but are very easy to use, while lower levels are not as straightforward but there is more control over the atomic actions.

The higher level interfaces are meant for very canonical problems which have little exploitable properties. The lower level interfaces have to be used if fine-grain control is needed. In general all interfaces are meant to be used at the same time for the highest control/complexity ratio.

The higher level interfaces are supposed to have few functions that do plenty of behind the scenes work whereas the lower level interfaces have plenty of functions that do very atomic work.

Ideally each interface level should be implemented on top of the interface immediately bellow, but that is a problem of the **GenkidamaH** implementation.

## Genkidama network application protocol
The Genkidama application protocol runs on top of the TCP transport protocol in the network protocol stack. 

The protocol is a client-server protocol (where the machine running GenkidamaH is the client and the one running GenkidamaCD), it is thus asymmetric. 

The protocol operates at byte level and defines the commands and the command syntax to enable the use cases. 

The command list should be as minimalist as possible but the commands have to be at a tangible level of refinement. This might compromise performance at first, to fix that, commands may be added further down the line to close these performance gaps. Testing will dictate which additional commands are critical. 

## GenkidamaH
The default implementation for the Host implements the API and is the element that drives the project, as it acts as a beacon of the implemented use-cases. GenkidamaH is designed around the abstract state machine design pattern. It shares the connection and domain part with GenkidamaCD and is responsible for the non-functional requirements. The design is modular and aligns pretty well with the layered design of the API.

## GenkidamaCD
The default implementation for the compute device. Defines how a device processes the queries from the host. The compute device has its own set of additional requirements. The design is also interfaced as expandability is a pursued property of the implementation. The performance non-functional requirements are very sensitive about the GenkidamaCD implementation, something to bear in mind.