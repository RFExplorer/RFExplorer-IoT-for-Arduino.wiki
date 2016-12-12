This is a more complex example of using RF Explorer 3G+ IoT, based on [RFE_IoT_GetPeak example](https://github.com/RFExplorer/RFExplorer-IoT-for-Arduino/wiki/RFE_IoT_GetPeak-example).

The main limitation of RFE_IoT_GetPeak is the selection of frequency range, used by default and not actually selected by the Arduino sketch.

## What it does

This sketch configures multiple different scan start/stop frequency ranges, iteratively displaying captured peak signal result on each one of them.

## How to run it

Upload the RFE_IoT_SweepAndChangeConfig example into the Arduino DUE and see the results in the Arduino Serial Monitor.