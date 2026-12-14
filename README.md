# Fire_and_Smoke_Detection_Rover
A fully functional rover that detects fire and smoke

# How to Operate the Fire Detection Rover
1. Start the Rover
1. Place the rover on a clear, level surface.
2. Check that the battery and all connections are secure.
3. Switch on the rover.
2. Connect via Bluetooth
1. Enable Bluetooth on your Android phone.
2. Open a Bluetooth serial terminal/controller application.
3. Scan for available devices.
4. Connect to FIRE_ROVER.
3. Manual Mode
1. Send M to select manual mode.
2. Select the speed using 0--`9`.
3. Use the following commands to control the rover:
  Command      Action
  L          Move forward
  R          Move backward
  F          Turn left
  B          Turn right
  S or D   Stop
  0--`9`     Select speed level
  q          Set maximum speed

Send one command at a time. If an obstacle is detected in front while
moving forward, the rover performs its programmed stop-and-reverse
action. Send another movement command after that action finishes.
4. Autonomous Mode
1. Connect to the Bluetooth device FIRE_ROVER.
2. Send A to select autonomous mode.
3. Place the rover in an open area with a clear path ahead.
4. The rover moves forward and uses its ultrasonic sensor to detect
   obstacles. When an obstacle is detected, it stops, reverses to the
   configured clearance distance, and attempts a right turn.
5. Send M to return to manual mode.
5. Fire Alert
When the flame sensor is active, the MQ-2 reading is above the
configured threshold, and the LM35 temperature is above the configured
threshold at the same time, the rover stops and activates the buzzer and
LED.
6. Safety Instructions
- Supervise the rover while it is operating.
- Test it at low speed in an open area.
- Keep hands, wires, and objects away from the wheels.
- Keep the rover away from stairs, water, people, and pets.
- The ultrasonic sensor faces forward only; it cannot confirm that the
  reverse or turning path is clear.
- If Bluetooth disconnects or the rover behaves unexpectedly, stop it
  and switch off the power before checking the connections.
- This is an academic prototype, not a certified fire-protection
  device.
