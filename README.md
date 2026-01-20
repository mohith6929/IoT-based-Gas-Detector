# IoT-based-Gas-Detector

BASIC IDEA OF THE PROJECT : 
Gas leakage accidents can lead to fires, explosions, and serious health risks, 
especially in places where LPG is widely used. This project provides a low-cost 
and user-friendly solution to detect gas leaks early using the MQ-2 gas sensor, 
which continuously monitors gas concentration. When leakage occurs, the 
system alerts nearby users through a buzzer and LED, and also sends real-time 
notifications to a smartphone via the Blynk app using the Arduino D1 WiFi 
board. This ensures improved safety and quick action even when the user is not 
present near the system.

COMPONENTS USED : 
ARDUINO D1 WIFI BOARD (Brain of the system) 
• Acts as the main controller that reads gas levels and controls alarms. 
• Has built-in WiFi for sending alerts to smartphone/cloud in real time. 
• Provides digital and analog pins to interface sensors like MQ-2.
MQ-2 Gas Sensor – Component Description 
• Detects combustible/toxic gases such as LPG, methane, hydrogen, smoke, and butane. 
• Provides analog voltage output proportional to gas concentration (ppm). 
• Sensor with fast response time and high sensitivity for leakage detection. 
• Includes an onboard heating element to maintain sensor stability and operate properly
Buzzer 
LED 
22Ω Resistors  
IoT Platform (Blynk) : 
• Sends real-time gas leakage notifications to user’s smartphone. 
• Allows remote monitoring of gas concentration values.

WORKING PRINCIPLE : 
The MQ-2 gas sensor continuously monitors the surrounding air and sends an analog voltage to the Arduino D1 WiFi board based on the gas concentration. The Arduino constantly reads this sensor value and compares it with a predefined safety threshold of 450 ppm. When the gas level is below the threshold, the system remains in a safe state with no alarm. If the gas concentration rises above 450 ppm, the Arduino immediately activates the buzzer and LED to warn the nearby users and if connected to WiFi sends a real-time alert message to the Blynk server, which then notifies the user through the Blynk mobile app. The system continues monitoring and updates the readings in real time until the gas levels return to normal, ensuring continuous safety and remote monitoring.

Project Video: 
https://drive.google.com/file/d/1tUcPLOaWQAadhnQisP0ofZphYWm-0fGL/view?usp=drive_link 
