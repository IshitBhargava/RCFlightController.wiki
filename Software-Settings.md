# ADC Settings

The board comes with the first ADC configured for voltage monitoring and the second ADC configured for airspeed. However, for multirotor users, airspeed is of no use. Hence, this ADC is not needed. On the PCB, the ADC1 and ADC2 are connected to the middle pins of the POWER_IN port. This is why the following commands have to be run in the CLI mode to configure the ADC for current-monitoring:
<code>hello</code>
<ol>
<li>```set```
<li>```set```
<li>```set```
<li>```save```
</ol>