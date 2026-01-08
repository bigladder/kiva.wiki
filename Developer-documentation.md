There are a few key classes:

* [Foundation](https://github.com/bigladder/kiva/blob/develop/src/libkiva/Foundation.hpp): more-or-less the class that holds the inputs and is used to create the mesh data
* [Domain](https://github.com/bigladder/kiva/blob/develop/src/libkiva/Domain.hpp): Converts the mesh into a structure of cell objects
* [Cell](https://github.com/bigladder/kiva/blob/develop/src/libkiva/Cell.hpp): holds the properties needed to perform the 2D or 3D heat transfer calculations
* [Ground](https://github.com/bigladder/kiva/blob/develop/src/libkiva/Ground.hpp): Pulls everything together and constructs the linear system of equations that solve the heat balance throughout the Domain. It also [stores the calculated temperatures](https://github.com/bigladder/kiva/blob/cea15551d4b6e58e8ef0376b47e909760cc9bf7b/src/libkiva/Ground.hpp#L64-L65) and aggregates the results for each surface into values used by the client simulation engines.