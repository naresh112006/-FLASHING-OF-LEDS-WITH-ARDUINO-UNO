
# LED BLINKING USING ARDUINO UNO

## AIM
To interface and blink an LED using Arduino UNO.

## COMPONENTS REQUIRED

### HARDWARE:
- Arduino UNO
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires

### SOFTWARE:
- Arduino IDE

## PIN CONNECTIONS

| LED Pin | Arduino UNO |
|---|---|
| Anode (+) | Digital Pin 13 |
| Cathode (-) | GND through 220Ω resistor |

## CIRCUIT DIAGRAM
Connect the LED anode to digital pin 13 and cathode to GND through a 220Ω resistor.

## PROGRAM

```cpp
void setup()
{
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop()
{
  digitalWrite(8, HIGH);
  digitalWrite(7, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(8, LOW);
  digitalWrite(7, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## PROCEDURE

1. Connect the LED to Arduino UNO using the specified pin connections.
2. Connect Arduino UNO to the computer using a USB cable.
3. Open Arduino IDE.
4. Select Arduino UNO under Tools → Board.
5. Select the appropriate COM port.
6. Write the LED blinking program.
7. Verify and upload the code.
8. Observe the LED blinking continuously at one-second intervals.

## OUTPUT

<img width="606" height="581" alt="image" src="https://github.com/user-attachments/assets/6b48d565-f3c9-4e7f-b757-beb32f7fd2b6" />
<img width="558" height="745" alt="image" src="https://github.com/user-attachments/assets/7181debf-20fd-4bc0-ad11-dff4260fbfbe" />


## RESULT

Thus, the LED was successfully interfaced with Arduino UNO and blinking was implemented using Arduino IDE.
