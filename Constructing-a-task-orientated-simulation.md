This page describes how to use the TERN simulation engine to construct a task orientated simulation.

The simulation will model an industrial process where product moves through machines that stop from time to time.  The machines are arranged in series, so that when a machine stops the product will accumulate in a queue just ahead of the stopped machine and machines later in the series will have to stop once they have exhausted their own product queue.

The complete code for this simulation can be browsed at https://github.com/JamesBremner/TERN/tree/master/tern_in_console/models

The first step is to model the stopping machines.

This can be done by writing a minimal amount of code, though it does require a moderate knowledge of how to use C++, especially object orientated programming ( OOP ) inheritance.

The stopping machine is specialization of the cDelay event handler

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

Over-ride the cDelay::Start() method to calculate the time when the first stop occurs.  TERN provides various helpful statistical methods in the `stats `namespace

```C++
void cStoppingMachine::Start()
{
   myNextStop = stats::poisson( myMeanSecsBetweenStops );
}
```

Over-ride the int Delay( tern::cPlanet * planet ) method to simulate a single stop.  (The 'planet' represents a unit of production arriving at the machine, so the delay could depend on the details of the production unit - but this is not used for this model )

```C++
int cStoppingMachine::Delay( tern::cPlanet * planet )
{
            // normally distributed stop duration
            int delay = stats::normal( myMeanSecsStopDuration, myDevSecsStopDuration );

            // exponentially distributed run time to next stop
            myNextStop = tern::theSimulationEngine.theTime + delay + stats::poisson( myMeanSecsBetweenStops );

            return delay;
}
```

This complete the stopping machine model.

Now we construct the simulation.  This requires a modest knowledge of C++. Code writing can be avoided, now that the stopping machine has been completed, by using the VASE graphical user interface.

![](https://github.com/JamesBremner/TERN/blob/master/docs/screenshots/stops_in_vase.PNG)

However, VASE is not yet completely integrated with the latest version of TERN, so let's continue with the C++ code. 

First, construct the machines.  I will use the same stopping parameters for all the machines

```C++
    int MeanSecsBetweenStops = 10;
    int MeanSecsStopDuration = 4;
    int DevSecsStopDuration = 1;

    cStoppingMachine  MAC01A( "MAC01A", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
    cStoppingMachine  MAC01B( "MAC01B", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
    cStoppingMachine  MAC01C( "MAC01C", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
    cStoppingMachine  MAC02A( "MAC02A", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
    cStoppingMachine  MAC02B( "MAC02B", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
    cStoppingMachine  MAC02C( "MAC02C", MeanSecsBetweenStops, MeanSecsStopDuration, DevSecsStopDuration );
```

We also need something to create the input production and absorb the finished product.  I will use the standard event handlers for this

```C++
    task::cSource S1( "src1" );
    task::cSource  S2( "src2" );
    task::cSink   K{"sink"};
```

Now we are ready to arrange the machines in two parallel lines of three machines

```C++
    tern::theSimulationEngine.Connect( "src1", "MAC01A" );
    tern::theSimulationEngine.Connect( "MAC01A", "MAC01B" );
    tern::theSimulationEngine.Connect( "MAC01B", "MAC01C" );
    tern::theSimulationEngine.Connect( "MAC01C", "sink" );

    tern::theSimulationEngine.Connect( "src2", "MAC02A" );
    tern::theSimulationEngine.Connect( "MAC02A", "MAC02B" );
    tern::theSimulationEngine.Connect( "MAC02B", "MAC02C" );
    tern::theSimulationEngine.Connect( "MAC02C", "sink" );
```

Specify how long the simulation should run for

```C++
    tern::theSimulationEngine.myStopTime = 600;
```

Now we can actually run the simulation

```C++
tern::theSimulationEngine.Run();
```

The simulation will run for 10 simulated minutes, then output some statistics about the amount of production delivered to the sink, maximum queue sizes, and delays.

Since this models a random stopping process, one run is not very meaningful, except to show that the simulation has been correctly constructed.  To obtain statistically meaningful results the simulation must be run manu times and the results of individual runs collected and analysed.  This can be done by replacing the call to cTERN:Run() with

```C++
tern::theSimulationEngine.ReplicateRun( 100 );
```

This will run the simulation 100 times and look after statistical analysis and reporting.  The output looks like this:

<pre>
Running 100 replications of the simulation ...
MAC01A replication report
 Q max report: count:100 min:3 aver:3 max:5 std dev:0
MAC01B replication report
 Q max report: count:100 min:4 aver:5 max:8 std dev:0
MAC01C replication report
 Q max report: count:100 min:4 aver:5 max:10 std dev:1
MAC02A replication report
 Q max report: count:100 min:3 aver:3 max:8 std dev:0
MAC02B replication report
 Q max report: count:100 min:4 aver:5 max:7 std dev:0
MAC02C replication report
 Q max report: count:100 min:4 aver:5 max:8 std dev:0
sink replication report
 count report: count:100 min:586 aver:592 max:596 std dev:1
 min report: count:100 min:2 aver:2 max:3 std dev:0
 aver report: count:100 min:5 aver:5 max:6 std dev:0
 max report: count:100 min:13 aver:16 max:22 std dev:1

Process returned 0 (0x0)   execution time : 1.649 s
</pre>