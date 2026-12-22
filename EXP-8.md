# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 32 14 PM" src="https://github.com/user-attachments/assets/79190bb9-4d45-41e7-9e3d-8b3ae72c6e3a" />
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 32 24 PM" src="https://github.com/user-attachments/assets/9d192be1-c78a-44b7-9f6c-da930befe70b" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 32 35 PM" src="https://github.com/user-attachments/assets/2a7ac120-364f-4c03-96e9-2c02f94c79af" />

# RESULT :
The FIR filter was designed using Hamming window .

