Please Use Float32 on DSP

It is easy to make your own DSP (digital signal processing) application with low-code

# Demo Code
## FM MPX encoder
```py
import numpy as np
import pyaudio
from damp11113 import RTtonegen, RTSubtract, RTAdd, RTLimiter

# Parameters
sample_rate = 192000
stream_block_size = 19200  # Number of samples per audio block

# Initialize PyAudio
p = pyaudio.PyAudio()

device_name_input = "Line 5 (Virtual Audio Cable)"
device_index_input = 0
for i in range(p.get_device_count()):
    dev = p.get_device_info_by_index(i)
    if dev['name'] == device_name_input:
        device_index_input = dev['index']
        break

device_name_output = "Line 6 (Virtual Audio Cable)"
device_index_output = 0
for i in range(24, p.get_device_count()):
    dev = p.get_device_info_by_index(i)
    if dev['name'] == device_name_output:
        device_index_output = dev['index']
        break

streaminput = p.open(format=pyaudio.paFloat32, channels=2, rate=sample_rate, input=True, input_device_index=device_index_input)
streamoutput = p.open(format=pyaudio.paFloat32, channels=1, rate=sample_rate, output=True, output_device_index=device_index_output)

# Generate a Pilot tone 19Khz
Pilot = RTtonegen(19000, buffer=stream_block_size, amplitude=0.1, sample_rate=sample_rate)
LSRtone = RTtonegen(38000, buffer=stream_block_size, amplitude=0.1, sample_rate=sample_rate)

# Real-time loop
try:
    while True:
        try:
            data = np.frombuffer(streaminput.read(stream_block_size), dtype=np.float32)
            data = RTLimiter(data, 0.8)
            # no De-emphasis
            #L = RTDemphasis(data[0::2], sample_rate=sample_rate)
            #R = RTDemphasis(data[1::2], sample_rate=sample_rate)

            L = data[0::2]
            R = data[1::2]

            LPR = RTAdd(L, R)
            LSR = RTSubtract(L, R)

            T38K = LSRtone * LSR

            mpx = LPR + Pilot + T38K


            # Convert the samples to bytes and play them
            streamoutput.write(mpx.astype(np.float32).tobytes())

        except:
            pass
except KeyboardInterrupt:
    print("Interrupted by user")
```
## Stereo Detection and Meter
```py
import numpy as np
import pyaudio
from damp11113 import RTSubtract, RTAdd, getDBFS, RTCompressor2

# Parameters
sample_rate = 48000
stream_block_size = 4096  # Number of samples per audio block

bar = "|"
clip = "!"
bg = " "

maxrange = 10
gain = 1000

# Initialize PyAudio
p = pyaudio.PyAudio()

device_name_input = "Line 5 (Virtual Audio Cable)"
device_index_input = 0
for i in range(p.get_device_count()):
    dev = p.get_device_info_by_index(i)
    if dev['name'] == device_name_input:
        device_index_input = dev['index']
        break

device_name_output = "Headphones (2- Realtek(R) Audio"
device_index_output = 0
for i in range(p.get_device_count()):
    dev = p.get_device_info_by_index(i)
    if dev['name'] == device_name_output:
        device_index_output = dev['index']
        break

streaminput = p.open(format=pyaudio.paFloat32, channels=2, rate=sample_rate, input=True, input_device_index=device_index_input)
streamoutput = p.open(format=pyaudio.paFloat32, channels=2, rate=sample_rate, output=True, output_device_index=device_index_output)

# Real-time loop
try:
    while True:
        try:
            data = np.frombuffer(streaminput.read(stream_block_size), dtype=np.float32)
            data = RTCompressor2(data, -50, 2, 1, 0.01, 0.1, 1)

            L = data[0::2]
            R = data[1::2]

            LPR = RTAdd(L, R)
            LSR = RTSubtract(L, R)

            IL = np.average(np.abs(L)) * 50
            IR = np.average(np.abs(R)) * 50
            ILB = bar * int((50 * IL / 2 ** 16) * gain)
            IRB = bar * int((50 * IR / 2 ** 16) * gain)
            ILB2 = ILB[:maxrange] + clip if len(ILB) > maxrange else ILB
            IRB2 = IRB[:maxrange] + clip if len(IRB) > maxrange else IRB

            DBFSLSR = getDBFS(LSR, 1)
            DBFSLPR = getDBFS(LPR, 1)

            if DBFSLSR > -50 and DBFSLPR > -50:
                print(f"\r ((( ST ))) | [L {ILB2.ljust(maxrange + 1, bg)} | R {IRB2.ljust(maxrange + 1, bg)}]", flush=True, end="")
            elif DBFSLPR > -70:
                print(f"\r    MONO    | [L {ILB2.ljust(maxrange + 1, bg)} | R {IRB2.ljust(maxrange + 1, bg)}]", flush=True, end="")
            else:
                print(f"\r    NOIN    | [L {ILB2.ljust(maxrange + 1, bg)} | R {IRB2.ljust(maxrange + 1, bg)}]", flush=True, end="")

            streamoutput.write(data.astype(np.float32).tobytes())

        except Exception as E:
            print(E)
except KeyboardInterrupt:
    print("Interrupted by user")
```

