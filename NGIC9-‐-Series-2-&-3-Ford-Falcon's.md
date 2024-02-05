# Welcome to the Home Page for NGIC9!


## About NGIC9
NGIC9 was the last strategy developed for Ford Falcons before Ford would ultimately move to EEC-VI with the BA falcon and its new Barra DOHC engine.
The Barra engine as has been used from then on to this day, demanded an engine management system that was more powerful than what EEC-V could offer, not to mention the pressure for ford to be fully OBD-II compliant meant that EEC-V was not an option going forward.


At this time just before the Barra, ford was already approaching the design limitations of the EEC-V system given its limiting 8-bit architecture and memory, which was just 256kb total, including RAM and KAM. However, despite these limitations, Ford was still able to build on the existing features of N9XJ4 which had previously been used by fully implementing there SmartShield Technology into the PCM as they had been trialing in the later Series 1 models of the AU falcon (Dubbed the Series 1.5). Ford would also implement further enhanced Automatic Shift Logic, supporting Torque Management and Adaptive Shifting. As well as some other optimizations. NGIC9 would thus become the last MAP based 6cyl strategy and the most advanced one at that.




## NGIC9 - Fueling

Calculation of Engine Fueling in NGIC9 is mostly identical to other MAP based bins before it. The EEC calculates engine airflow to derive the required fuel. Pulse width is then modded to achieve the desired Lambda from the base calculation based on Airflow following the target Lambda set out in the LAMSE target tables. The system supports open and closed loop fueling via the well understood LAMSE / KAMSE system, as well as full support for HEGO (Including Bias, Gain, and Delay as seen in V8s) when running under closed loop. Open loop is entirely based on the EEC's calculation of Engine Airflow through the Volumetric Efficiency Calculation. The EEC is also setup to treat the engine as one "Bank" meaning the one HEGO sensor affects fueling of all cylinders and there is no LAMSE2 or KAMSE2.

## NGIC9 - Ignition

NGIC9's Ignition handling is different to almost every V8 or American Strategy in the sense that rather than the EEC having a MBT base advance, high altitude advance and BDLN advance, NGIC9 has a MBT and BDLN table for all possible conditions (Running LPG, Running ECON Mode, Both at once). The advance calculation function then determines which table to view dependent on the status of the engine. Aside from this, the system is the same as the High Resolution EDIS system used in the Later V8s, with a 3 channel EDIS module running 2 cylinders per coil. There are also corrections applied based on ACT and ECT as well as LAMSE. Spark can also be modded based on a request from NGIC9's torque management system, designed to prevent overloading of the BTR automatic Transmission by limiting torque during shifting via Spark Retard and Mixture Leaning. This same system would be expanded on in the later EEC-VI strategies used in Barra applications with the addition of the Electronically controlled throttle being available for the primary method of limiting torque.


## To be continued