# ADC Settings

The board comes with the first ADC configured for voltage monitoring and the second ADC configured for airspeed. However, for multirotor users, airspeed is of no use. Hence, this ADC is not needed. On the PCB, the ADC1 and ADC2 are connected to the middle pins of the POWER_IN port. This is why the following commands have to be run in the CLI mode to configure the ADC for current-monitoring:
<ol>
<li><code>set airspeed_adc_channel = 0</code>
<li><code>set current_adc_channel = 2</code>
<li><code>save</code>
</ol>

<hr>

# Sensor Settings

In the stock firmware, you will find that no sensors are enabled (except the gyro, which is auto-probed by the software). However, for stable flight, you need at-least an accelerometer, and preferably, a compass and a baro (GNSS units can also be added). the accelerometer, gyroscope, barometer and the compass is available on-board and the following commands will enable them. then they can be calibrated:

<ol>
<li><code>set mag_hardware = QMC5883</code><sup>1</sup>
<li><code>set baro_hardware = BMP280</code>
<li><code>set acc_hardware = MPU6500</code>
<li><code>save</code>
</ol>

<sup>1</sup> = On some boards, it might not work and <code>set mag_hardware = HMC5883</code> might be needed. 

<hr>

# Other Settings

Other than this, you will need to do more configuring using the various tabs - ports, configuration, RX, calibration, etc. The above steps are for basic configuring and this enables all sensors of the controller.

<hr>

# Betaflight Settings

In INAV, you can directly use the configurator. However, with BetaFlight, you need to run the .txt file on the master-branch in the CLI tab of the configurator.