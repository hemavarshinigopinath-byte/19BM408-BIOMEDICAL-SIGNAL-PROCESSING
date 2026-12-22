# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:

<img width="721" height="1280" alt="WhatsApp Image 2026-12-22 at 8 07 59 PM" src="https://github.com/user-attachments/assets/de2895e9-142f-4a1f-bb3e-b8933f3fa610" />
<img width="721" height="1280" alt="WhatsApp Image 2026-12-22 at 8 07 59 PM" src="https://github.com/user-attachments/assets/7c4d1884-be56-4860-aa1d-d3be1e4976a4" />


# OUTPUT GRAPH:
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 08 29 PM (1)" src="https://github.com/user-attachments/assets/7dd8eef5-898e-4fe8-b43f-98d9338b04b5" />

# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



