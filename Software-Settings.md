# ADC Settings

The board comes with the first ADC configured for voltage monitoring and the second ADC configured for airspeed. However, for multirotor users, airspeed is of no use. Hence, this ADC is not needed. On the PCB, the ADC1 and ADC2 are connected to the middle pins of the POWER_IN port. This is why the following commands have to be run in the CLI mode to configure the ADC for current-monitoring:
<ol>
<li><code>set airspeed_adc_channel = 0</code>
<li><code>set current_adc_channel = 2</code>
<li><code>save</code>
</ol>