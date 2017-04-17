I have added a new parameter to the stopping machine constructor which specifies the threshold at which the machine stops if the output buffer in the next machine in line exceeds the threshold.

You can browse the changes implementing this feature at https://github.com/JamesBremner/TERN/commit/f047491eb1953b3adabf15ae0719595690059408

Here is the code for the unit test:

```C++
int RunThresholdTest()
{

    tern::cSource S1( "src", 1, true );

    // construct a machine that never stops while output below threshold
    cStoppingMachine  M1( "machine1",
                          1000,     // do not stop for 1000 secs
                          0,        // don't stop for any length
                          1,
                          10        // output buffer threshold
                        );

    // construct a machine that stops quickly and stays stopped
    cStoppingMachine  M2( "machine2",
                          0,            // stop soon after starts
                          20,         // stay stopped for a long tim
                          1,
                          10
                        );

    task::cSink   K{"sink"};
    tern::theSimulationEngine.Connect( "src", "machine1" );
    tern::theSimulationEngine.Connect( "machine1", "machine2" );
    tern::theSimulationEngine.Connect( "machine2", "sink" );
    tern::theSimulationEngine.myStopTime = 50;
    tern::theSimulationEngine.setConsoleLog();
    tern::theSimulationEngine.Run();
}
```

which produces the output

<pre>
machine1 output clear at 1
machine1 output clear at 2
machine2 stopped
machine1 output clear at 3
machine1 output clear at 4
machine1 output clear at 5
machine1 output clear at 6
machine1 output clear at 7
machine1 output clear at 8
machine1 output clear at 9
machine1 output clear at 10
machine1 output clear at 11
machine1 output blocked at 12
machine1 output blocked at 12
machine1 output blocked at 13
machine1 output blocked at 14
machine1 output blocked at 15
machine1 output blocked at 16
machine1 output blocked at 17
machine1 output blocked at 18
machine1 output blocked at 19
machine1 output blocked at 20
machine1 output blocked at 21
machine1 output blocked at 22
machine2 stopped
machine1 output blocked at 23
machine1 output blocked at 24
machine1 output blocked at 25
machine1 output blocked at 26
machine1 output blocked at 27
machine1 output blocked at 28
machine1 output blocked at 29
machine1 output blocked at 30
machine1 output blocked at 31
machine1 output blocked at 32
machine1 output blocked at 33
machine1 output blocked at 34
machine1 output blocked at 35
machine1 output blocked at 36
machine1 output blocked at 37
machine1 output blocked at 38
machine1 output blocked at 39
machine2 stopped
machine1 output clear at 40
machine1 output cleared at 40
machine1 output clear at 40
machine1 output clear at 41
machine1 output blocked at 42
machine1 output blocked at 42
machine1 output blocked at 43
machine1 output blocked at 44
machine1 output blocked at 45
machine1 output blocked at 46
machine1 output blocked at 47
machine1 output blocked at 48
machine1 output blocked at 49
Final Report:
Source src Tasks generated 51
machine1 report: max Queue size 36 Stopped Time 0 Blocked Time 28
machine2 report: max Queue size 11 Stopped Time 57 Blocked Time 0
sink report: count:2 min:22 aver:30 max:38 std dev:8

</pre>

Some things to notice in the output from the unit test:

* When machine2 stops, machine1 continues until the buffer in machine2 ( the output of machine1 ) passes the threshold
* The stopped time ( also called operator time ) for machine1 is zero, but the blocked time is 28.
* The queue size of machine2 is limited by the threshold value set for machine1

## How to build the unit test

* Download and install the CODE::BLOCKS IDE from http://www.codeblocks.org/downloads/26
* Download and install the boost libraries from http://www.boost.org/
* Clone this repository
* The unit test code is in TERN\tern_in_console\models\stops
