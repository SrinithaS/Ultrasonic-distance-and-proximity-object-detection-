# Ultrasonic Distance Measurement and Object Detection Using HC-SR04

## Aim
To measure distance using an HC-SR04 and use a threshold for object detection.

## Learning Objectives
- Generate a trigger pulse.
- Measure echo time.
- Convert time to distance.
- Use distance threshold for automation.

## Required Components / Software
- Arduino Uno or ESP32
- HC-SR04
- LED/Buzzer
- Optional servo barrier

## Theory
An ultrasonic sensor measures the time taken for a pulse to travel to an object and return. Distance is estimated from time-of-flight and the speed of sound.

In an ESP32 system, the HC-SR04 ECHO output must be reduced to a safe logic level when the module outputs 5 V.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| TRIG | Arduino D9 / ESP32 GPIO 5 | Output from MCU |
| ECHO | Arduino D10 / ESP32 GPIO 18 through level shifting/divider if needed | Input to MCU |
| VCC | Sensor VCC according to module specification | Power |
| GND | Sensor GND → MCU GND | Common reference |
| Alarm | D8 / GPIO 2 → LED resistor → LED → GND | Object-present indication |

## Procedure
1. Connect the sensor.
2. Generate a 10 microsecond trigger pulse.
3. Use `pulseIn()` to measure ECHO.
4. Calculate distance.
5. Set an object threshold such as 20 cm.
6. Move an object toward and away from the sensor and record the response.

## Program / Logic

```cpp
const int TRIG = 9;
const int ECHO = 10;
const int LED = 8;

const float THRESHOLD_CM = 20.0;

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(LED, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG, LOW);

  long us = pulseIn(ECHO, HIGH, 30000);

  float distance = us > 0 ? (us * 0.0343f) / 2.0f : -1;

  if (distance > 0) {
    Serial.print("Distance = ");
    Serial.print(distance, 1);
    Serial.println(" cm");
  }

  digitalWrite(LED, distance > 0 && distance <= THRESHOLD_CM ? HIGH : LOW);

  delay(100);
}
```

## Expected Output
- Object nearer than the threshold -> LED ON.
- Object farther than threshold -> LED OFF. 


## Output
- Setup
  -<img width="454" height="352" alt="download" src="https://github.com/user-attachments/assets/92fc1e9d-6adb-4330-931e-e31976513097" />
- When object is near
  <img width="1032" height="655" alt="Screenshot 2026-12-09 092617" src="https://github.com/user-attachments/assets/b04723ce-c428-4d00-98dd-9244dfd04161" />
- When object is far
  <img width="1028" height="676" alt="Screenshot 2026-12-09 092937" src="https://github.com/user-attachments/assets/494913a9-2668-4774-99e7-5f1510cb4f83" />

  

## Result
Distance is measured and the object threshold is used to generate an output signal.
