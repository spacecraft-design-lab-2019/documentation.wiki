## Sun Lamp Survey

| Name | Link | Spectrum | Power | Notes |
| ---- | ---- | -------- | ----- | ----- |
| Verilux HappyLight VT22  | [link](https://www.amazon.com/dp/B079YBGPM5/ref=sspa_dk_detail_0?psc=1&pd_rd_i=B079YBGPM5&pd_rd_w=BzRZT&pf_rd_p=c83c55b0-5d97-454a-a592-a891098a9709&pd_rd_wg=itbHx&pf_rd_r=AKR7NJ6KB6HGAVJA7NXH&pd_rd_r=cdc1caf6-3051-4cd7-91b1-211607a6a7a6&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUE5WUpLMjZGMFVFNFAmZW5jcnlwdGVkSWQ9QTA4ODg2NzUySzVNWEtIUEU2OUFHJmVuY3J5cHRlZEFkSWQ9QTA0OTMyMDIyN1FIRTNXS1NZUkRKJndpZGdldE5hbWU9c3BfZGV0YWlsX3RoZW1hdGljJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ)  | Full visible, no UV | 10,000 Lux | |
| Ankace Grow Light  | [link](https://www.amazon.com/Ankace-Spectrum-Gooseneck-Lights-Replaceable/dp/B07PFHMNC9/ref=sr_1_5?keywords=full-spectrum+sun+lamp&qid=1570991142&sr=8-5) | 300nm-800 nm | 60 W | |
| CANAGROW 1000W | [link](https://www.amazon.com/CANAGROW-Spectrum-Growing-Function-Sunlike/dp/B07TYCF6DZ/ref=sr_1_17?keywords=full-spectrum+grow+light+uv%2Fir&qid=1570991665&sr=8-17) | 350-800 nm | 1000 W | increased proportion of UV/IR & red light|
| 600W Advanced Full Spectrum LED Grow Light | [link](https://www.amazon.com/Advanced-LED-Generation-Greenhouse-Hydroponic/dp/B07QXJ8XQ7/ref=sr_1_31?keywords=full-spectrum+grow+light+uv%2Fir&qid=1570991665&sr=8-31) | 380-780 nm | 600 W | |
| KOWEKAST LED Grow Light | [link](https://www.amazon.com/dp/B07MB4GND7/ref=sspa_dk_detail_2?psc=1&pd_rd_i=B07MB4GND7&pd_rd_w=kneoi&pf_rd_p=45a72588-80f7-4414-9851-786f6c16d42b&pd_rd_wg=jyTbi&pf_rd_r=09TT65EFS6Y9RC46Z3NJ&pd_rd_r=c934ccc1-8fa2-4829-a7e5-1e80412c1e44&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUE5MExUWUhCNVRXVzYmZW5jcnlwdGVkSWQ9QTAxODY3NTNZWkxDOUhPNk8wT08mZW5jcnlwdGVkQWRJZD1BMDAyNzk5Mks4Sk8zUE9UWTZHNyZ3aWRnZXROYW1lPXNwX2RldGFpbCZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU) | 380-800 nm | 1000 W | |

Decision: Ankace Grow Light
Rationale: Solar cells only use 380-750 nm light so IR/UV is unnecessary, most cost-effective option, closely mimics sunlight (no increased proportion of certain wavelengths to optimize plant growth)

## Test procedure:
* Place solar cell 2 feet beneath grow lamp
* Connect solar cell to variable resistor, voltmeter, and ammeter as shown in Figure 1
* Starting with zero resistance, gradually increase resistance, recording voltage and current at each data point until current is zero
* Plot current vs. voltage & find maximum area under curve

Figure 1:
![](https://infinitypv.com/images/learn/test_cell.png)

Alternative:  
* Build automatic system using microcontroller (see [link](https://www.researchgate.net/publication/321938294_Design_of_an_I-V_Characteristic_Tracer_For_Photovoltaic_Systems))  
* IV_Swinger_2_ss_cell: open-source PCB design & python code for automatic IV-curve tracing (see [link](https://github.com/csatt/IV_Swinger))

## Final Testing Set-Up:
![](https://github.com/spacecraft-design-lab-2019/solar-characterization/blob/master/solartestsetup.png)
Tested under the following conditions:
* Natural sunlight
* 150 W incandescent light w/out heat filter
* 150 W incandescent light with heat filter
* 150 W halogen light w/out heat filter
* 150 W halogen light with heat filter
* 600 W halogen light w/out heat filter
* 600 W halogen light with heat filter

## Results of Initial Solar Cell Characterization:

see results and data here: https://github.com/spacecraft-design-lab-2019/solar-characterization/blob/master/solariv.xlsx

## Key Takeaways

150 W incandescent lamp with no heat filter most accurately met solar cell specs.
Solar cells did heat up during testing, the effects of which can be seen in results graphs.

| Quantity | Expected | Actual |
|----------|----------|--------|
|Max Power | 30.7 mW | 26.1 mW |
|Fill Factor | 0.7 | 0.64 |
|V_mpp | 1.67 V | 1.435 V |
|I_mpp | 18.4 mW | 18.2 mW |

The recommendation is to use 150 W incandescent light for short-term testing (~few minutes). If longer testing is required, the recommendation is to use the 600 W halogen lamp with the heat filter at a suitable distance. While power output will be significantly reduced, overall trends should be consistent and scalable.

Future work will require testing individual solar cells for batch consistency. 