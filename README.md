# ASK And FSK
# Aim
Write a simple Python program for the modulation and demodulation of ASK and FSK.
# Tools required
 Python: A versatile programming language used for scientific computing and signal
processing.

 NumPy: A powerful numerical library in Python for performing array-based operations
and mathematical computations.
# Program
# ASK
```

import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, lfilter

# Butterworth Low-Pass Filter
def butter_lowpass_filter(data, cutoff, fs, order=5):
    nyquist = 0.5 * fs
    normal_cutoff = cutoff / nyquist
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return lfilter(b, a, data)

# Parameters
fs = 1000
f_carrier = 50
bit_rate = 10
T = 1

t = np.linspace(0, T, int(fs * T), endpoint=False)

# Message Signal (Binary Data)
bits = np.random.randint(0, 2, bit_rate)
bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)

# Carrier Signal
carrier = np.sin(2 * np.pi * f_carrier * t)

# ASK Modulation
ask_signal = message_signal * carrier

# ASK Demodulation
demodulated = ask_signal * carrier
filtered_signal = butter_lowpass_filter(demodulated, f_carrier, fs)

# Decode Bits
decoded_bits = (filtered_signal[::bit_duration] > 0.25).astype(int)

# Plotting
plt.figure(figsize=(12, 8))

plt.subplot(4, 1, 1)
plt.plot(t, message_signal, label='Message Signal (Binary)', color='b')
plt.title('Message Signal')
plt.grid(True)

plt.subplot(4, 1, 2)
plt.plot(t, carrier, label='Carrier Signal', color='g')
plt.title('Carrier Signal')
plt.grid(True)

plt.subplot(4, 1, 3)
plt.plot(t, ask_signal, label='ASK Modulated Signal', color='r')
plt.title('ASK Modulated Signal')
plt.grid(True)

plt.subplot(4, 1, 4)
plt.step(np.arange(len(decoded_bits)), decoded_bits,
         label='Decoded Bits', color='r', marker='x')
plt.title('Decoded Bits')
plt.grid(True)

plt.tight_layout()
plt.show()

# Display Results
print("Original Bits: ", bits)
print("Decoded Bits:  ", decoded_bits)

```
# FSK
```

import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, lfilter

# Butterworth Low-Pass Filter
def butter_lowpass_filter(data, cutoff, fs, order=5):
    nyquist = 0.5 * fs
    normal_cutoff = cutoff / nyquist
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return lfilter(b, a, data)

# Parameters
fs = 1000
f1 = 50
f2 = 100
bit_rate = 10
T = 1

t = np.linspace(0, T, int(fs * T), endpoint=False)

# Message Signal (Binary Data)
bits = np.random.randint(0, 2, bit_rate)
bit_duration = fs // bit_rate
message_signal = np.repeat(bits, bit_duration)

# Carrier Signals
carrier_f1 = np.sin(2 * np.pi * f1 * t)
carrier_f2 = np.sin(2 * np.pi * f2 * t)

# FSK Modulation
fsk_signal = np.zeros_like(t)

for i, bit in enumerate(bits):
    start = i * bit_duration
    end = start + bit_duration
    freq = f2 if bit else f1
    fsk_signal[start:end] = np.sin(2 * np.pi * freq * t[start:end])

# FSK Demodulation
ref_f1 = np.sin(2 * np.pi * f1 * t)
ref_f2 = np.sin(2 * np.pi * f2 * t)

corr_f1 = butter_lowpass_filter(fsk_signal * ref_f1, 20, fs)
corr_f2 = butter_lowpass_filter(fsk_signal * ref_f2, 20, fs)

decoded_bits = []

for i in range(bit_rate):
    start = i * bit_duration
    end = start + bit_duration

    energy_f1 = np.sum(corr_f1[start:end] ** 2)
    energy_f2 = np.sum(corr_f2[start:end] ** 2)

    decoded_bits.append(1 if energy_f2 > energy_f1 else 0)

decoded_bits = np.array(decoded_bits)

# Final Demodulated Signal
demodulated_signal = np.repeat(decoded_bits, bit_duration)

# Plotting
plt.figure(figsize=(12, 12))

plt.subplot(6, 1, 1)
plt.plot(t, message_signal, color='b')
plt.title('Message Signal')
plt.grid(True)

plt.subplot(6, 1, 2)
plt.plot(t, carrier_f1, color='g')
plt.title('Carrier Signal for bit = 0')
plt.grid(True)

plt.subplot(6, 1, 3)
plt.plot(t, carrier_f2, color='r')
plt.title('Carrier Signal for bit = 1')
plt.grid(True)

plt.subplot(6, 1, 4)
plt.plot(t, fsk_signal, color='purple')
plt.title('FSK Modulated Signal')
plt.grid(True)

plt.subplot(6, 1, 5)
plt.plot(t, demodulated_signal, color='orange')
plt.title('Final Demodulated Signal')
plt.grid(True)

plt.subplot(6, 1, 6)
plt.step(np.arange(bit_rate), decoded_bits, color='r', marker='x')
plt.title('Decoded Bits')
plt.grid(True)

plt.tight_layout()
plt.show()

# Display Results
print("Original Bits: ", bits)
print("Decoded Bits:  ", decoded_bits)

```
# Output Waveform
# ASK
<img width="1190" height="790" alt="image" src="https://github.com/user-attachments/assets/9d0ff8ca-effd-4251-9988-05ebcc1f27f9" />

# FSK
<img width="1190" height="1189" alt="image" src="https://github.com/user-attachments/assets/33550e1c-1c39-4a7a-945b-70a6ec909ac3" />

# Results
Thus the FSK(Frequency shift keying) is performed using Python
