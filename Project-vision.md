The vision behind the GenkidamaDP project is to build a easy-to-use API that can help with very high compute managerial problems (like crypto-currency mining or searching problems such as genetic searching, see [AkumaEvolution](https://github.com/sophyelord/AkumaEvolution) project) by merging together the compute power of an arbitrary large amount of computers.

# Target architecture
The beauty of GenkidamaDP (if it is ever conceived) is that almost any computer, regardless of hardware architecture or operating system, can be added to this computation network and add to the net performance of it, to achieve that we use the java platform which is a perfect platform because it is very widely spread and it runs on top of abstract hardware (the Java JVM) negating many of the hardware dependent problems that would appear without that added layer. 

# Performance
Also a core idea of the project is that it must be easy to set up a computation network on the fly or statically, and performance has to scale accordingly even if the compute devices produce varying levels of compute power (i.e. efficiency has to remain constant for different scenarios). GenkidamaDP uses the network protocol stack as means to communication which might generate overhead (e.g. if using the internet), the idea is that this overhead must be mitigated as much as possible by reducing the time synchronizing(e.g. by assigning compute devices with poor connections a lot of tasks at once and tasks that have a high computation/data ratio).

## GPU (Graphic Processing Unit)
GPGPUs (General Purpose GPU) have some of the most advanced architectures for certain type of tasks (tasks that require parallel computing on parallel data), and are currently being utilized in many industries that need massive computations done in real-time (e.g. self driving cars, real-time neural-network inference, real-time graphics) or absurdly big computations over a practical amount of time (e.g. searching problems like neural network training, photo realistic graphics and simulation). Needless to say, the ability to support heterogeneous (CPU and GPU, and possibly other more specific hardware) programming is a killer feature and is one of the aspects that defines the project.

# Paradigm and Flexibility
In terms of how this libraries are thought to be leveraged as, I expect that the programming paradigm that is followed is easy to learn and to use, but most importantly it must be flexible and allow for the execution of very different programs and provide tools to tune the performance to make the most out of each program properties. That's why I am dividing the architecture into several layers that provide different amount of control over the system at different complexities and I am making the top layers object oriented and _loose coupled_ and the bottom layers _tight coupled_ and more procedural.


