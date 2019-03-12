This is the facade of the environment. It exposes the functionality to achieve what is stated in the Genkidama environment description. The API is, in principle, independent from the rest of the products of the project, since it might be implemented several different ways. However, the API is defined and built as the implementation advances and as testing is performed.

# Multi layer API
As stated in the project scope, the API consist of different layers, each layer has its corresponding level of abstraction which has implications on the complexity and the control that that layer provides. 

The higher level interfaces are meant for very canonical problems which have little exploitable properties. The lower level interfaces have to be used if fine-grain control is needed. In general all interfaces are meant to be used at the same time for the highest control/complexity ratio.

The higher level interfaces are supposed to have few functions that do plenty of behind the scenes work whereas the lower level interfaces have plenty of functions that do very atomic work.

Ideally each interface level should be implemented on top of the interface immediately bellow, but that is a problem of the GenkidamaH implementation.

These are the API layers at the identified levels, from lowermost to uppermost level:
* **Application protocol layer**: Connect , send parametrized commands to the server, and receive parametrized commnad responses
* **GenkidamaCD layer**: Wrapper, of the **Application protocol layer**, this layer represents a Compute Device and the operations that are allowed with it.
* ** Genkidama context layer** : Wrappes various GenkidamaCD objects and represents a context in which a distributed computation is executed. 


