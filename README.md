# PM

## EXP NO: 5 PHASE MODULATION using SCILAB

### AIM
To write a program for Phase Modulation using SCILAB and to observe and measure the frequency deviation and the modulation index of PM.

### APPARATUS REQUIRED
•	Computer with i3 Processor
•	SCI LAB software

### THEORY
Phase modulation is a type of modulation in which the phase of the high-frequency (carrier) signal is varied in accordance with the instantaneous value of the modulating signal.

PHASE DEVIATION Δφ AND MODULATION INDEX 

The phase deviation Δφ represents the maximum shift in the phase of the modulated signal with respect to the phase of the carrier.

We define the modulation index \(m_p\) as the maximum phase deviation.

$$ m_p = \Delta \phi $$

PHASE MODULATION GENERATION

The circuits used to generate phase modulation must vary the phase of a high-frequency signal (carrier) as a function of the amplitude of a low-frequency signal (modulating signal). In practice, phase modulation is generated using a phase modulator circuit.

### ALGORITHM

***1. Define Parameters:***

Fs: Sampling frequency.

T: Duration of the signal.

Fc: Carrier frequency.

Fm: Frequency of the modulating signal.

Beta: Modulation index, which controls the extent of phase deviation.

***2. Generate Signals:***

Modulating signal: Sinusoidal signal used for modulation.

Carrier signal: The high-frequency carrier signal.

Modulated signal: PM modulated signal calculated by varying the carrier phase according to the modulating signal.

***3. PM Modulation:***

Modulated signal is obtained by varying the phase of the carrier signal according to the instantaneous amplitude of the modulating signal.

***4. Visualization:***

Plots the modulating signal, carrier signal, and PM modulated signal for analysis.

### PROCEDURE

•	Refer Algorithms and write code for the experiment.
•	Open SCILAB in System
•	Type your code in New Editor
•	Save the file
•	Execute the code
•	If any Error, correct it in code and execute again
Verify the generated waveform using Tabulation and Model Waveform

### MODEL GRAPH
<img width="550" height="596" alt="image" src="https://github.com/user-attachments/assets/1fb5b08b-7be2-484c-bfa0-65e8f77aa1a9" />

### PROGRAM
~~~
Am=2.86;
Ac=1.8*Am;
fm=354;
fc=10*fm;
fs=10*fc;
betap=3.6
t=0:1/fs:2/fm;
em=Am*cos(2*3.14*fm*t);
ec=Ac*cos(2*3.14*fc*t);
efm=Ac*cos(2*3.14*fc*t+betap*sin(2*3.14*fm*t));
epm=Ac*cos(2*3.14*fc*t+betap*cos(2*3.14*fm*t));
subplot(4,1,1);
plot(t,em);
subplot(4,1,2);
plot(t,ec);
subplot(4,1,3);
plot(t,efm);
subplot(4,1,4);
plot(t,epm)
~~~

### OUTPUT WAVEFORM
<img width="690" height="392" alt="image" src="https://github.com/user-attachments/assets/a299a9bb-1fae-488c-8a88-3895df56daaf" />

### TABULATION
<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/d34a997e-c97b-4258-918d-c524f73b86b8" />

### CALCULATION
<img width="1280" height="898" alt="WhatsApp Image 2026-12-25 at 11 05 42 AM" src="https://github.com/user-attachments/assets/aa87f1ce-fed8-4e40-8238-705d58ff1fa0" />
<img width="1280" height="616" alt="WhatsApp Image 2026-12-25 at 11 06 08 AM" src="https://github.com/user-attachments/assets/62c76a0d-94d6-4bda-9da8-e78a4ef9732b" />

### RESULT
Thus, the Phase modulation is successfully done and the output is experimentally verified.
