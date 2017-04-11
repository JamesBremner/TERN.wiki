VASE provides a graphical user interface for TERN simulations.  Once any specialized event handlers have been coded, the user can configure the simulation, run and analyse the results without writing any code and inspect graphs of the dynamic behaviour of the model

![](https://github.com/JamesBremner/TERN/blob/master/docs/screenshots/stop_one_line.jpg)

## Building a basic VASE simulation
This will allow construction of models containing the built in event handlers.

* Open the `tern_in_vase` project.
* Set the defines to `_mingw_ tern_build basic`
* Build

* Open the `vase` project
* Set the defines to `WXWIDGETS _mingw_ basic`
* Build

* Run `bin/vase.exe`
* Add an event handler by right clicking on canvas and selecting event handler from drop down menu
* Configure event handler parameters by left clicking on handler and selecting configure from pop-up menu 
* Connect output of one event handler to input of second by left clicking on first, then right clicking on second and selecting Pipe from pop up menu.
* Run simulation be selecting Simulate | Run from main menu
* Display final report for event handler by left clicking on handler.  Report appears in status panel.
* Display plot of event handler dynamic behaviour by left clicking on handler and selecting Plot from pop-up menu

## Building a specialized VASE simulation

* Select a name for your simulation.  For example, `yours`
* Copy the folder `TERN/models/basic` to a new folder `TERN/models/yours`
* Add to file `TERN/models/model.h`

<pre>
#ifdef yours
#include "../models/yours/ModelFlowers.h"
#endif
</pre>

* Add to file `TERN/models/model.cpp`

<pre>
#ifdef yours
#include "../models/yours/ModelFlowers.cpp"
#endif
</pre>

* Add code to the template files `TERN/models/yours/model.h` and `TERN/models/yours/model.cpp` to implement your specialized event handler.  This requires a good knowledge of C++.  The template files contain some advice, and you can look at the other models for examples.

* Open the `tern_in_vase` project.
* Set the defines to `_mingw_ tern_build yours`
* Build

* Open the `vase` project
* Set the defines to `WXWIDGETS _mingw_ yours`
* Build

* Run `bin/vase.exe`