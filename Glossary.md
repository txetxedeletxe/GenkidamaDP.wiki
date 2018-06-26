## Compute device
Computer (anything that can run a JVM) that is running an instance of GenkidamaCD (Genkidama Compute Device) and is possibly connected to a GenkidamaHost. The compute device is a slave of the host and  can be mandated the computation of certain code on certain data.

## GenkidamaHost
Computer (anything that can run a JVM, if possible powerful enough not to bottleneck the whole network) that is running  an instance GenkidamaH (Genkidama Host) and is possibly connected to one or more Compute Devices. The Genkidama Host runs the main program and can delegate the computation of certain compute intensive job to the network (divide the job into tasks) or to particular compute devices.

