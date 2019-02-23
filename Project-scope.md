# Abstract
The **GenkidamaDP** project consists on creating an **API** that will aid in writing high compute managerial programs to run distributively in many "compute devices" of any kind and of any compute capability(a PC, a raspberry PI, a smartphone... anything that can run a JVM) . This is to be achieved with efficiency in mind avoiding overhead due to synchronization, at the end of the day this is an application to speed up the execution of programs.

The connection to compute devices is performed through the network interface (it can use a LAN or the Internet, but of course there are different connection overheads). The system is supposed to be centralized, there is a host that mandates what program will be run. The application must be able to leverage any type of connection (whether it has high or low throughput and/or delay).

# Scope Refinement
There are two products that must be generated from this project:
 * **GenkidamaCD**: is the software that runs on the machines that do the computation. The genkidamaCD is software that complies with the Genkidama application protocol. The project will produce a default implementation of the GenkidamaCD and a bunch of interfaces to interact with it from a user interface and to allow reimplementaion of parts of the default implementation.

 * **GenkidamaH**: is the API that allows to interact with a Genkidama context over the network. It implements the interfaces (at different levels) that allow programs to be written on top of it. (And, of course, fully complies with the application protocol).