# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 11 13 PM" src="https://github.com/user-attachments/assets/04c64a53-2d02-4255-a1d5-6ffeb0a5fde1" />
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 11 21 PM" src="https://github.com/user-attachments/assets/e8b45397-d975-4eaa-9705-c73a36466803" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 11 37 PM" src="https://github.com/user-attachments/assets/ae22f5b2-c0e8-49b7-aa28-15b10b0666f3" />
<img width="720" height="1280" alt="WhatsApp Image 2026-12-22 at 8 11 44 PM" src="https://github.com/user-attachments/assets/a63fe250-f249-40fc-a9e2-a934ff5053f7" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



