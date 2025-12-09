---
sidebar_position: 2
---

# Lesson 2: Sensors and Actuators in AI Humanoid Robotics

## Introduction

This lesson explores the essential components of AI Humanoid Robotics: sensors for gathering data from the environment and actuators for interacting with it. Humanoid robots rely on a rich set of sensors to perceive their surroundings and actuators to move and interact with objects in a human-like manner.

## Theoretical Concepts

Humanoid robots typically employ various types of sensors and actuators:

1. **Sensors**: Cameras for vision, microphones for hearing, force/torque sensors for touch, accelerometers and gyroscopes for balance, and proximity sensors for obstacle detection.
2. **Actuators**: Servo motors for precise joint movements, pneumatic or hydraulic systems for more powerful movements, and actuators for facial expressions.
3. **Sensor Fusion**: The process of combining data from multiple sensors to create a comprehensive understanding of the environment.
4. **Control Systems**: Algorithms that translate high-level commands into precise actuator movements while considering sensor feedback.

## Hands-on Activity: Simulating Sensor Data Processing

In this activity, you will create a simulation that processes data from multiple sensors, similar to what a humanoid robot would do. This will involve:

1. Setting up a virtual sensor array with different types of sensors
2. Processing the sensor data to detect objects in the environment
3. Creating a basic control system to respond to sensor inputs

**Steps:**

1. Create a Python script that simulates different sensor types
2. Implement a basic sensor fusion algorithm
3. Visualize the sensor data and robot responses

## Code Examples

**Sensor Simulation and Processing:**

```python
import numpy as np
import time
import random
import matplotlib.pyplot as plt

class HumanoidSensorArray:
    def __init__(self):
        self.vision_range = 10.0  # meters
        self.audio_range = 20.0  # meters
        self.touch_threshold = 5.0  # force units
        self.position = np.array([0.0, 0.0])

    def simulate_vision_sensor(self):
        """Simulate vision sensor detecting objects in the environment"""
        # Simulate detection of 2-5 objects in the environment
        num_objects = random.randint(2, 5)
        objects = []

        for _ in range(num_objects):
            distance = random.uniform(0.5, self.vision_range)
            angle = random.uniform(0, 2 * np.pi)  # radians
            obj_type = random.choice(['person', 'object', 'obstacle'])

            # Calculate relative position
            rel_x = distance * np.cos(angle)
            rel_y = distance * np.sin(angle)
            abs_pos = self.position + np.array([rel_x, rel_y])

            objects.append({
                'type': obj_type,
                'distance': distance,
                'angle': np.degrees(angle),
                'position': abs_pos
            })

        return objects

    def simulate_audio_sensor(self):
        """Simulate audio sensor detecting sounds"""
        # Simulate detection of sounds in the environment
        sounds = []
        num_sounds = random.randint(0, 3)

        for _ in range(num_sounds):
            distance = random.uniform(1.0, self.audio_range)
            direction = random.uniform(0, 360)  # degrees
            sound_type = random.choice(['speech', 'noise', 'music'])

            sounds.append({
                'type': sound_type,
                'distance': distance,
                'direction': direction
            })

        return sounds

    def simulate_touch_sensor(self):
        """Simulate touch sensor detecting contact"""
        # Simulate touch detection (random chance of contact)
        is_touching = random.random() < 0.3  # 30% chance of contact
        force = random.uniform(0, 10) if is_touching else 0

        return {
            'is_touching': is_touching,
            'force': force
        }

def process_sensor_data(sensor_array):
    """Process data from all sensors and make decisions"""
    vision_data = sensor_array.simulate_vision_sensor()
    audio_data = sensor_array.simulate_audio_sensor()
    touch_data = sensor_array.simulate_touch_sensor()

    print("=== Sensor Data Processing ===")
    print(f"Vision: Detected {len(vision_data)} objects")
    for obj in vision_data:
        print(f"  - {obj['type']} at {obj['distance']:.1f}m, {obj['angle']:.1f}°")

    print(f"Audio: Detected {len(audio_data)} sounds")
    for sound in audio_data:
        print(f"  - {sound['type']} at {sound['distance']:.1f}m, {sound['direction']:.1f}°")

    if touch_data['is_touching']:
        print(f"Touch: Contact detected with {touch_data['force']:.1f} force units")
    else:
        print("Touch: No contact detected")

    # Simple decision making based on sensor data
    response = "Standing by"
    if any(obj['type'] == 'person' and obj['distance'] < 3.0 for obj in vision_data):
        response = "Detected person nearby - turning to face"
    elif any(sound['type'] == 'speech' and sound['distance'] < 5.0 for sound in audio_data):
        response = "Heard speech - turning towards sound"
    elif touch_data['is_touching'] and touch_data['force'] > 3.0:
        response = "Strong touch detected - stepping back"

    print(f"Response: {response}")
    print()

    return {
        'vision': vision_data,
        'audio': audio_data,
        'touch': touch_data,
        'response': response
    }

def main():
    sensor_array = HumanoidSensorArray()

    print("Starting Humanoid Sensor Simulation...")
    print("Press Ctrl+C to stop")

    try:
        for i in range(10):  # Run for 10 iterations
            sensor_data = process_sensor_data(sensor_array)
            time.sleep(2)  # Wait 2 seconds between readings
    except KeyboardInterrupt:
        print("\nSimulation stopped by user")

if __name__ == "__main__":
    main()
```

## Summary

In this lesson, you've learned about the sensors and actuators that make AI humanoid robots capable of perceiving and interacting with their environment. You've implemented a simulation that processes data from multiple sensor types and makes decisions based on that data. This understanding is crucial for developing more sophisticated humanoid robot behaviors.

## Reflection Questions

1. How do different sensor types complement each other in a humanoid robot?
2. What challenges arise when fusing data from multiple sensors?

## Troubleshooting

- If the simulation doesn't run properly, ensure you have numpy and matplotlib installed: `pip install numpy matplotlib`
- Make sure your Python environment is properly activated
- Check that all required packages are installed before running the script