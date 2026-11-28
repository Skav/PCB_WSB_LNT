\# WSB LNT PCB



Simple PCB designs for the \*\*Laboratoria Nowych Technologii\*\* (New Technologies Laboratory) at \*\*WSB Merito University in Poznań\*\*.



The repository contains three boards, each built for a different hands-on exercise. All boards were designed in Altium Designer.



| Board | Purpose |

|-------|---------|

| \[Signal Generator](#wsb\_lnt\_pcb\_signal\_generator) | Series components and a bridge rectifier |

| \[Power Supply](#wsb\_lnt\_pcb\_power\_supply) | Voltage divider and diode / LED behavior |

| \[Step-Up](#wsb\_lnt\_pcb\_stepup) | Boost converter with PWM control |



\---



\## WSB\_LNT\_PCB\_Signal\_Generator



A board for showing students how different components placed in series with a signal generator change its output signal. Students can insert diodes, capacitors, coils, etc. into the gold pin headers and observe the result.



The board also includes a Graetz bridge (full-wave bridge rectifier). After connecting an AC signal to the AC IN terminals, students can see how the bridge rectifies it. Also J8 and J8 headers allows us to put capacitor between VCC and GND to make signal a stable DC signal



| 3D view | PCB layout |

|:---:|:---:|

| !\[Signal Generator 3D](images/signal\_generator\_1.png) | !\[Signal Generator PCB](images/signal\_generator\_2.png) |



\---



\## WSB\_LNT\_PCB\_Power\_Supply



A deliberately simple board with two independent experiments:



\- \*\*Left side – voltage divider.\*\* Students build a voltage divider by placing resistors in the J2–J3 and J5–J6 connectors.

\- \*\*Right side – diode and LED.\*\* Students place a diode in the J7 and J8 connectors, first in the forward (conducting) direction and then reverse-biased, and observe how it affects the LED.



| 3D view | PCB layout |

|:---:|:---:|

| !\[Power Supply 3D](images/power\_supply\_1.png) | !\[Power Supply PCB](images/power\_supply\_2.png) |



\---



\## WSB\_LNT\_PCB\_StepUp



A more advanced board that lets students explore how an inductor works in a boost (step-up) converter.



An Arduino Pro Micro drives the MOSFET gate through pin 10 with a PWM signal. Two potentiometers, R4 and R5, set the frequency and duty cycle of that signal.



\- \*\*SW1 OFF:\*\* only the inductor is in the circuit. Students can observe the voltage spikes across the coil each time the MOSFET turns off.

\- \*\*SW1 ON:\*\* a Schottky diode and a capacitor are connected, which smooths and stabilizes the output voltage.

\- \*\*SW2:\*\* switches the load of the converter between the on-board LED and an external load (for example, a PC fan).



| 3D view | PCB layout |

|:---:|:---:|

| !\[Step-Up 3D](images/stepup\_1.png) | !\[Step-Up PCB](images/stepup\_2.png) |



\---



\## Used libraries



\- Potentiometer WH148-1A-2-18T-L20 (KLS Electronics): \[SnapEDA](https://www.snapeda.com/parts/WH148-1A-2-18T-L20/Kls%20electronics/view-part/)

\- SparkFun Pro Micro (DEV-12587): \[SnapEDA](https://www.snapeda.com/parts/DEV-12587/SparkFun/view-part/)



\## Author



mgr inż. Dawid Smułkowski

