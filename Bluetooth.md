The DBK Drymatic Boost machine has a bluetooth serial interface. It constantly broadcasts the following fields:

```
13:35:13.245 Time = 1038
13:35:13.257 HoursRun = 32
13:35:13.282 NTC1 = 2979 K
13:35:13.282 NTC1 = 250 C
13:35:13.282 NTC2 = 2990 K
13:35:13.285 NTC2 = 260 C
13:35:13.285 FlowIn = 3461 K
13:35:13.297 FlowIn = 731 C
13:35:13.297 FlowOut = 3457 K
13:35:13.307 FlowOut = 727 C
13:35:13.333 Airflow? = 0
13:35:13.333 Max Air Off = 3230 K
13:35:13.333 Min Air Off = 3180 K
13:35:13.334 Run? = 1
13:35:13.334 AutoRestart = 1
13:35:13.336 ECal = 0
13:35:13.336 E+/‑ = 255
13:35:13.336 PowerLevel = 0
13:35:13.337 Volts = 117
13:35:13.357 Amps = 0
13:35:13.357 Power = 0
13:35:13.382 kWh = 8
13:35:13.382 Wh = 0
13:35:13.382 X = 0
13:35:13.383 Y = 0
13:35:13.383 Z = 0
13:35:13.407 Current = 1300
13:35:13.407 CoordinateX = 459
13:35:13.409 CoordinateY = 225
13:35:13.411 
```

Note there is a blank line at the end (i.e., broadcast terminates with `\n\n` or possibly `\n\r\n\r`). Also, the time stamps are not part of the broadcast data; they are logs provided by the serial interface used to record the data.


The time between broadcasts has been measured once at 2.762 seconds. Further data will be collected about the delay.

The total time to send the transmission was measured once at 166ms. Again, more data will be collected.