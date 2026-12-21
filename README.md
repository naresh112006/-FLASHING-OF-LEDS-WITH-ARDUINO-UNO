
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
// C++ code
//
void setup()
{
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(LED_BUILTIN, LOW);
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

<img width="960" height="582" alt="Screenshot 2026-12-21 154650" src="https://github.com/user-attachments/assets/6cb3591e-ebeb-4900-9781-531d3092174c" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-09 at 5 36 15 PM" src="https://github.com/user-attachments/assets/b9e1559a-b0f4-41f3-9f86-6e703f0d3778" />



## RESULT

Thus, the LED was successfully interfaced with Arduino UNO and blinking was implemented using Arduino IDE.
