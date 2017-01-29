This more advanced example shows how to use the Arduino SerialPlotter feature with RF Explorer 3G+ IoT board. 

The SerialPlotter tool available in the Arduino IDE, albeit limited, makes it very easy to display a basic graphical RF spectrum for any supported range.
In this case we will use a configuration to display the range 902-928MHz, but can be easily modified to any other value.

## What it does

This sketch configures the IoT analyzer to display a graphical capture of the RF spectrum. To achieve that, it does not report data to be listed in the Serial Monitor as in previous examples. We rather use the Serial Plotter available in Arduino IDE version 1.6.6 or newer. Note: Arduino SerialPlotter is still under development by the Arduino community, so it may add extra features in coming versions; we will do our best to update this example to adapt to any upcoming enhancement.

## How to run it

Load the RFE_IoT_SerialPlotter in the Arduino and display results using the Arduino SerialPlotter. You can reset the Arduino to get a new capture anytime.

## Expected results

Using a direct connection (for instance with the [RF Explorer Signal Generator](http://j3.rf-explorer.com/60-rfe/specifications/132-rf-explorer-signal-generator-rfe6gen-specification)) tuned at 915MHz and configured for a power of -28.5dBm, we will get the below depicted image.

![](http://j3.rf-explorer.com/images/stories/RFExplorer/IoT/Arduino_SerialPlotter_915Mhz.png)

Details on how to interpret the graphical data below:

* The blue trace depict the RF sweep data captured
* The Y axis displays scale in dBm. The image displays a noise floor in the range of about -105dBm, and a peak signal at -28dBm.
* The X axis display the ordinal samples, as they get captured in the RF sweep by the IoT board. Unfortunately the Arduino SerialPlotter does not allow to label or scale the X axis in any different way. In the image below, the display includes 240 sample points corresponding to 902 to 928Mhz.

More details on how the Serial Plotter is used to display those values: 