# LTspice Simulation

## Goal

To simulate:
1. 24 Volts input protection circuit
2. 3.3 Volts buck regulator
3. Integration of input circuit and buck regulator

## Test 1: 24 Volts input protection circuit

Test for reverse polarity, transient clamp, bulk capacitance is performed on 24 Vin supply.

### Reverse polarity

To prevent your circuit from getting damage by accidently providing reverse supply, ![Vishay PMOSFET SUD50P06-15-GE3](https://www.vishay.com/docs/68940/sud50p06-15.pdf) is used with the drain on the input side and the source on the load side so the body diode ![Nexperia Zener Diode BZX84-C12](https://assets.nexperia.com/documents/data-sheet/BZX84_SER.pdf) conducts in normal polarity.

<img src="images/0-polarity-sch.png" alt="Schematics for reverse polarity" width="600">

1. When you connect the supply correctly i.e. Normal polarity: Vin = +24V:
- R1 pulls the gate toward ground i.e. Vg = 0V
- Q1's source is at about +24V i.e. Vs = +24V
- Therefore: Vgs = Vg - Vs = 0 - 24 = -24V

A P-MOSFET turns ON when Vgs is sufficiently negative but the problem is that -24V is too large for the MOSFET's gate. D2 is a 12V zener connected between gate and source. D2 conducts and clamps:
Vgs = -12V

2. When you connect the supply backwards i.e. Reverse polarity: Vin = -24V:
- R1 still pulls the gate toward ground i.e. Vg = 0V
- Q1's source is at about -24V i.e. Vs = -24V
- Therefore: Vgs = Vg - Vs = 0 - (-24) = +24V

A P-MOSFET does not turn ON when Vgs is positive. Therefore Q1 stays OFF and blocks the reverse voltage. 

The plot below depicts the behavior of P-MOSFET using normal and reverse polarities:

<img src="images/1-polarity-plot.png" alt="Plot of reverse polarity" width="600">

### transient clamp

When we need protection against brief, high-voltage spikes—like electrostatic discharge (ESD), inductive kickback, or switching surges, a TVS (Transient Voltage Suppressor) diode is used. 

D1 is a unidirectional TVS on the protected rail, after the P-FET. D1 ignores the normal 24V supply but becomes strongly conductive during a sufficiently large transient, diverting the surge current to ground and limiting the voltage to a safer level.

C1 is a bulk input capacitor of 100µF that acts as a small energy tank. Its smoothes and stabilize the voltage. When the voltage on power rail suddenly drops or becomes noisy, C1 can supply some current for a short time.

<img src="images/2-tvs-sch.png" alt="Schematics for transient clamp" width="600">

The input voltage source is configured as Pulse:

<img src="images/3-vin-config.png" alt="Vin Conifguration" width="600">

The output of TVS diode is plotted below:

<img src="images/4-tvs-plot.png" alt="TVS plot" width="600">

• 0 ms – 1 ms (Normal Operation): The circuit sits steady at your 24V operating voltage while the TVS diode stays completely off.
• 1 ms – 1.5 ms (Capacitor Charging): When the 40V pulse hits, C1 (100 µF) charges up through 10 Ω resistance at input.
• 1.5 ms – 3 ms (Active TVS Clamping): As soon as the voltage crosses ~27.8V, D1 (SMBJ24A) turns on and absorbs the surge current of ~1.2A, locking the flat top of the waveform at ~27.8V instead of letting it reach 40V.
• 3 ms – 8 ms (Capacitor Discharging): Once the pulse ends and V1 returns to 24V, D1 turns back off and C1 smoothly discharges back down to 24V.

## Test 2: 3.3 Volts buck regulator

The LT8609A is a synchronous monolithic step-down switching regulator manufactured by Analog Devices. IT can deliver 3A of continuous current with wide Input Voltage Range: 3.0V to 42V. The datasheet can be fetched from ![Analog Devices LT8609A](https://www.analog.com/media/en/technical-documentation/data-sheets/lt8609-8609a-8609b.pdf)

The schematics for fixed 3.3 Volts output is depicted below:

<img src="images/5-buck-regulator-sch.png" alt="Schematics for LT8609A" width="600">

The output response is plotted below in three different zoomed scales:

<img src="images/6-vout-plot.png" alt="Plot for LT8609A" width="1200">

The result matches the datasheet.
- **The 4 ms is the soft-start time C6 sets.** From the datasheet’s 2 μA pull-up current, 10 nF gives about 10 nF × 0.782 V/ 2 μA ≈ 3.9 ms, which is what the plot shows. The linear ramp is the output tracking the TR/SS pin, as the datasheet describes.
- **No overshoot at start-up**, which is what a soft-started converter should show.
- **3.3 V final value matches the divider.** 0.782 V × (1 + 1 MΩ / 309 kΩ) ≈ 3.31 V.
- **Zoomed-in plot** shows the output settling right around 3.306V with roughly 2mV peak-to-peak ripple (well under 0.1% of 3.3V).

## Test 3: Integration of input circuit and buck regulator

### Circuit

<img src="images/7-input-prot-buck-sch.png" alt="Combined Schematic for Input protection and Buck regulator" width="600">

### Plot

<img src="images/8-input-prot-buck-plot.png" alt="Plot of Combined Schematic" width="900">

- **Vin (Blue curve)** depicts input voltage 24V with pulse of 40V at 5 ms for teh duration of 2 ms.
- **V.tvs-diode (Red curve)** measured the voltage signal across TVS diode. It proves the clamping of input voltage at ~28V when spike of 40V occured for a short duration.
- **Vout (Green curve)** depicts the output response of buck converter with respect to input voltage and voltage across TVS-diode.

### Result

The Output log Window of LTspice shows:
- **average value of Vout** is 3.305 Volts measured with-in the duration of 5 ms to 10 ms.
- **average value of V.tvs-diode** is 27.14 Volts measured with-in the duration of 5 ms to 7 ms.  

<img src="images/9-log-ltspice.png" alt="Plot of Combined Schematic" width="900">