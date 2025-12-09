---
sidebar_position: 3
---

# Lesson 3: Basic Control Systems in AI Humanoid Robotics

## Introduction

This lesson covers the fundamentals of basic control systems in AI Humanoid Robotics, which enable robots to respond intelligently to sensor inputs and execute coordinated movements. Control systems in humanoid robots must manage multiple degrees of freedom while maintaining balance and achieving desired tasks.

## Theoretical Concepts

Humanoid robot control systems involve several key concepts:

1. **Feedback Control**: Using sensor data to continuously adjust actuator commands to achieve desired behaviors.
2. **Motion Planning**: Algorithms that determine how the robot should move its joints to achieve specific goals while avoiding obstacles.
3. **Balance Control**: Maintaining the robot's center of mass to prevent falls during movement.
4. **Trajectory Generation**: Creating smooth paths for the robot's joints and limbs to follow over time.

## Hands-on Activity: Simulating Humanoid Balance Control

In this activity, you will implement a simulation of a basic balance control system for a humanoid robot. This will involve:

1. Creating a simplified model of a humanoid robot's balance system
2. Implementing a feedback control loop to maintain balance
3. Testing the system under different conditions

**Steps:**

1. Create a Python script that simulates a humanoid's balance control
2. Implement a proportional-integral-derivative (PID) controller for balance
3. Test the balance system with different perturbations

## Code Examples

**Humanoid Balance Control Simulation:**

```python
import numpy as np
import matplotlib.pyplot as plt
import time

class HumanoidBalanceController:
    def __init__(self):
        # Robot parameters
        self.com_position = 0.0  # Center of mass position (relative to support)
        self.com_velocity = 0.0  # Center of mass velocity
        self.com_acceleration = 0.0  # Center of mass acceleration

        # Control parameters
        self.target_com_position = 0.0  # Desired center of mass position
        self.support_width = 0.3  # Width of support base (feet distance)

        # PID controller parameters
        self.kp = 10.0  # Proportional gain
        self.ki = 1.0   # Integral gain
        self.kd = 2.0   # Derivative gain

        self.error_integral = 0.0
        self.previous_error = 0.0

        # Simulation parameters
        self.dt = 0.01  # Time step (10ms)
        self.gravity = 9.81  # m/s^2

    def update_balance(self, external_force=0.0):
        """Update the balance control system with a single time step"""
        # Calculate error
        error = self.target_com_position - self.com_position

        # Update integral and derivative terms
        self.error_integral += error * self.dt
        error_derivative = (error - self.previous_error) / self.dt

        # Calculate control output (torque/force to apply)
        control_output = (self.kp * error +
                         self.ki * self.error_integral +
                         self.kd * error_derivative)

        # Apply control output and external forces to update dynamics
        total_force = control_output + external_force

        # Simple physics: F = ma -> a = F/m (assuming unit mass)
        self.com_acceleration = total_force
        self.com_velocity += self.com_acceleration * self.dt
        self.com_position += self.com_velocity * self.dt

        # Store current error for next iteration's derivative
        self.previous_error = error

        return {
            'com_position': self.com_position,
            'com_velocity': self.com_velocity,
            'com_acceleration': self.com_acceleration,
            'control_output': control_output,
            'error': error
        }

    def is_balanced(self):
        """Check if the robot is within its support base"""
        return abs(self.com_position) <= self.support_width / 2

def simulate_balance_test(duration=10.0):
    """Run a balance control simulation"""
    controller = HumanoidBalanceController()

    # Store data for plotting
    time_data = []
    position_data = []
    target_data = []
    balance_status = []

    # Simulation loop
    for t in np.arange(0, duration, controller.dt):
        # Apply occasional disturbances
        external_force = 0.0
        if 2.0 < t < 2.1 or 5.0 < t < 5.1 or 8.0 < t < 8.1:
            external_force = np.random.uniform(-3.0, 3.0)  # Random disturbance

        # Update balance control
        state = controller.update_balance(external_force)

        # Store data
        time_data.append(t)
        position_data.append(state['com_position'])
        target_data.append(controller.target_com_position)
        balance_status.append(controller.is_balanced())

        # Print status every second
        if int(t) != int(t - controller.dt) or t == 0:
            status = "BALANCED" if controller.is_balanced() else "FALLEN"
            print(f"Time: {t:.1f}s, COM: {state['com_position']:.3f}, Status: {status}")

    # Plot results
    plt.figure(figsize=(12, 8))

    plt.subplot(2, 1, 1)
    plt.plot(time_data, position_data, label='Center of Mass Position', linewidth=2)
    plt.plot(time_data, target_data, label='Target Position', linestyle='--', linewidth=2)
    plt.axhline(y=controller.support_width/2, color='r', linestyle=':', label='Support Limits')
    plt.axhline(y=-controller.support_width/2, color='r', linestyle=':', linewidth=1)
    plt.xlabel('Time (s)')
    plt.ylabel('Position (m)')
    plt.title('Humanoid Balance Control Simulation')
    plt.legend()
    plt.grid(True)

    plt.subplot(2, 1, 2)
    balance_numeric = [1 if b else 0 for b in balance_status]
    plt.plot(time_data, balance_numeric, linewidth=2)
    plt.xlabel('Time (s)')
    plt.ylabel('Balance Status')
    plt.yticks([0, 1], ['Fallen', 'Balanced'])
    plt.title('Balance Status Over Time')
    plt.grid(True)

    plt.tight_layout()
    plt.show()

    return controller

def main():
    print("Starting Humanoid Balance Control Simulation...")
    print("The robot will attempt to maintain balance while experiencing disturbances.")
    print("The control system uses a PID controller to adjust the center of mass position.")
    print()

    controller = simulate_balance_test()

    print()
    print("Simulation completed!")
    print(f"Final COM position: {controller.com_position:.3f}m")
    print(f"Final balance status: {'BALANCED' if controller.is_balanced() else 'FALLEN'}")

if __name__ == "__main__":
    main()
```

## Summary

In this lesson, you've learned about the basic control systems that enable humanoid robots to maintain balance and execute coordinated movements. You've implemented a simulation of a balance control system using PID control principles. This foundational knowledge is essential for understanding more complex humanoid robot control systems.

## Reflection Questions

1. How does the balance control system respond to external disturbances?
2. What factors would affect the stability of a real humanoid robot's balance control system?

## Troubleshooting

- If the simulation doesn't run properly, ensure you have numpy and matplotlib installed: `pip install numpy matplotlib`
- Adjust the PID gains (kp, ki, kd) if the system is oscillating or responding too slowly
- The support width parameter affects how stable the robot is - wider support makes it easier to balance