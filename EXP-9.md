# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 34 49 PM" src="https://github.com/user-attachments/assets/0048fd57-f418-469f-91e9-19b574e7cffe" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 34 59 PM" src="https://github.com/user-attachments/assets/1b71fb6d-0f27-4409-ba67-40765340c094" />

# RESULT :
The FIR filter was designed using Hanning window.
