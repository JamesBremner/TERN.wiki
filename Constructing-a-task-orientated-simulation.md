This page describes how to use TERN to construct a task orientated simulation.

The simulation will model an industrial process where product moves through machines that stop from time to time.  The machines are arranged in series, so that when a machine stops the product will accumulate in a queue just ahead of the stopped machine and machines later in the series will have to stop once they have exhausted their own product.

The complete code for this simulation can be browsed at https://github.com/JamesBremner/TERN/tree/master/tst/stops

The first step is to model the stopping machines.  This can be done by specializing the cDelay event handler

```C++
/** Simulate a machine that stops from time to time */
class cStoppingMachine : public raven::sim::task::cDelay
```

Implement a constructor that takes the statistical parameters of the stopping behaviour of the machine.

```C++
     /** Construct to use randomly generated stopping schedule
        @param[in] name of the machine
        @param[in] MeanSecsBetweenStops Mean time between a restart and the next stop
        @param[in] MeanSecsStopDuration
        @param[in] DevSecsStopDuration  Standard deviation of stop duration
     */
     cStoppingMachine(
        const string& name,
        int MeanSecsBetweenStops,
        int MeanSecsStopDuration,
        int DevSecsStopDuration );
```

Over-ride the cDelay::Start() method to calculate the time when the first stop occurs.  TERN provides various helpful statistical methods in the stats namespace

```C++
void cStoppingMachine::Start()
{
   myNextStop = stats::poisson( myMeanSecsBetweenStops );
}
```

Over-ride the cDelay::Delay method to simulate a sing stop
