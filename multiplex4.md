multiplex4 (m4) is a compressed file and hence has a small capacity. And can store multi-IQ data simultaneously (sample 4bit)

![fileinfo](https://user-images.githubusercontent.com/64675096/246158499-59ed59cd-4cbd-4fb0-8bcc-31dce8b08ac6.png)
![fileinfo2](https://user-images.githubusercontent.com/64675096/246158685-a75e261a-9e4e-48c6-8583-dc49740c910c.png)


# Feature
- [x] multi-IQ
- [x] small capacity

# Demo Code
```py
from damp11113.format import create_multiplex4_file, read_multiplex4_file

sample_rate = 1000000  # Example: 1 MHz
data_format = 2  # Example: 1 for complex float
data_streams = [
    {
        'id': 0,  # Example: Stream ID 1
        'iq_data': [1, 2, 3, 4, 5, 6]  # Example: List of 4-bit IQ samples
    },
    {
        'id': 1,  # Example: Stream ID 2
        'iq_data': [7, 8, 9, 10, 11, 12]  # Example: List of 4-bit IQ samples
    },
    {
        'id': 2,  # Example: Stream ID 3
        'iq_data': [13, 14, 15, 16, 17, 18]  # Example: List of 4-bit IQ samples
    },
    {
        'id': 3,  # Example: Stream ID 4
        'iq_data': [19, 20]  # Example: List of 4-bit IQ samples
    }
    # Add more data streams if needed
]
file_path = 'file.m4'  # Path to the .m4 file

create_multiplex4_file(file_path, sample_rate, data_format, data_streams)

# Usage example
sample_rate, data_format, data_streams = read_multiplex4_file(file_path)

# Print the retrieved data
print(f"Sample Rate: {sample_rate}")
print(f"Data Format: {data_format}")
for stream_data in data_streams:
    print(f"IQ Data for ID {stream_data['id']}: {stream_data['iq_data']}")

print("---------------------------")

# Select data for a specific ID
selected_id = 0  # Replace with the desired stream ID
selected_data = None

for stream_data in data_streams:
    if stream_data['id'] == selected_id:
        selected_data = stream_data['iq_data']
        break

# Print the selected data
if selected_data is not None:
    print(f"IQ Data for ID {selected_id}: {selected_data}")
else:
    print(f"No data found for ID {selected_id}")
```
Here this is output
```
Sample Rate: 1000000
Data Format: 2.0
IQ Data for ID 0: [1, 2, 3, 4, 5, 6]
IQ Data for ID 1: [7, 8, 9, 10, 11, 12]
IQ Data for ID 2: [13, 14, 15, 16, 17, 18]
IQ Data for ID 3: [19, 20]
---------------------------
IQ Data for ID 0: [1, 2, 3, 4, 5, 6]
```

