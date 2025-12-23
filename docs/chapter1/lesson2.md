# Lesson 2: Sensors and Actuators

This lesson explores the essential components of physical AI systems: sensors for gathering data from the environment and actuators for interacting with it.

## Hands-on Activity: Reading Sensor Data

In this activity, you will connect a simple sensor (e.g., a temperature sensor) to your physical AI device and read data from it.

1.  Connect the temperature sensor to your device.
2.  Write code to initialize the sensor and read its values.
3.  Display the sensor readings in real-time.

**Code Example:**

```python
# Example Python code for reading temperature sensor
import random
import time

def read_temperature_sensor():
    print("Reading temperature sensor...")
    for _ in range(5):
        temperature = round(random.uniform(20.0, 30.0), 2) # Simulate temperature reading
        print(f"Current Temperature: {temperature}°C")
        time.sleep(2)
    print("Finished reading temperature sensor.")

if __name__ == "__main__":
    read_temperature_sensor()
```