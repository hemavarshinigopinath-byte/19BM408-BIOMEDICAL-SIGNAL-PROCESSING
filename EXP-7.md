# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 29 24 PM" src="https://github.com/user-attachments/assets/20d38ef6-e5d2-466b-b37b-08c954c8552d" />
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 29 34 PM" src="https://github.com/user-attachments/assets/d9d28429-7425-4f71-9ff1-07d749f487ea" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 29 45 PM" src="https://github.com/user-attachments/assets/d4eb0305-418e-48fb-a089-013eb105ed2a" />

# RESULT :
The FIR filter was designed using Rectangular window.
