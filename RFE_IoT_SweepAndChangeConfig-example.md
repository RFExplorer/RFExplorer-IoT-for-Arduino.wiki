This is a more complex example of using RF Explorer 3G+ IoT, based on [RFE_IoT_GetPeak example](https://github.com/RFExplorer/RFExplorer-IoT-for-Arduino/wiki/RFE_IoT_GetPeak-example).

The main limitation of RFE_IoT_GetPeak is the selection of frequency range, used by default and not actually selected by the Arduino sketch.

## What it does

This sketch configures multiple different scan start/stop frequency ranges, iteratively displaying captured peak signal result on each one of them.

It starts on lowest possible frequency range of 15MHz and, using a span of 10MHz, will do a few configurable sweeps, then will increment to next slot (15+10=25MHz) starting all over again till gets up to 2700MHz max supported frequency.

## How to run it

Upload the RFE_IoT_SweepAndChangeConfig example into the Arduino DUE and see the results in the Arduino Serial Monitor.

## Expected results

As depicted below, the output on the Serial Monitor includes the following information:

* IoT Library header and version
* A print report indicating _New Config_ while the module is reporting current configuration
