# Lesson 3: Basic Control Systems

This lesson covers the fundamentals of basic control systems in physical AI, enabling devices to respond intelligently to sensor inputs.

## Hands-on Activity: Simple Control Loop

You will implement a simple control loop that uses sensor data to make decisions and control an actuator.

1.  Combine the temperature sensor from Lesson 2 with an actuator (e.g., a fan).
2.  Write a program that turns on the fan if the temperature exceeds a certain threshold.
3.  Observe the control system in action.

**Code Example:**

```python
# Example Python code for a simple control loop
import random
import time

def simple_control_loop(threshold=25.0):
    print("Starting simple control loop...")
    for _ in range(5):
        temperature = round(random.uniform(20.0, 30.0), 2) # Simulate temperature reading
        print(f"Current Temperature: {temperature}°C")
        if temperature > threshold:
            print("Temperature above threshold. Actuator ON (Fan On)!")
        else:
            print("Temperature below threshold. Actuator OFF (Fan Off).")
        time.sleep(3)
    print("Control loop finished.")

if __name__ == "__main__":
    simple_control_loop()
```