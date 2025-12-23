# Lesson 1: What is Physical AI?

This lesson introduces the fundamental concepts of Physical AI, its applications, and its importance.

## Hands-on Activity: Hello World Physical AI

To get started, we'll create a simple "Hello World" program for a physical AI system. This will involve:

1.  Setting up your development environment.
2.  Writing a basic program to control a simple output (e.g., blinking an LED).
3.  Deploying the program to a physical device.

**Code Example:**

```python
# Example Python code for blinking an LED
import time

def blink_led(duration=10):
    print("Starting LED blink...")
    for _ in range(duration):
        # Simulate turning LED on
        print("LED ON")
        time.sleep(0.5)
        # Simulate turning LED off
        print("LED OFF")
        time.sleep(0.5)
    print("LED blink finished.")

if __name__ == "__main__":
    blink_led()
```