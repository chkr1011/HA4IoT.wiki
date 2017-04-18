This page contains some tips for the installation of devices which are using the I2C bus. The I2C bus is not designed for long cables.

## Official documentation

http://www.nxp.com/documents/application_note/AN10216.pdf

## Tips
1. As per official datasheet use twisted pair cables for SDA+GND and SCL+GND.
3. Use a cable with shielding (connected with PE, CAT7).
4. Use a stranded cable if possible (CAT7).
5. Add an I2C level shifter directly after the Pi and shift level to 5V.
6. Add a level shifter in the middle of the bus to create segments (if required and lots of devices are used).
7. Add 10k pull-up (to 5V) at the end (after last device which is not Pi) of the bus. One for SDA and one for SCL.
8. The HA4IoT services use 100 Hz speed. This es enough for home automation. If slave devices can be configured set them to 100 Hz too.
9. Place the bus whire physically not in near distance to high power cables (a longer bus is better than crossing high power cables).
10. Only use the bus inside of the power cabinet. If you have I2C sensors in rooms find a different approach like I2C Transceiver or TCP bridge with Arduinos etc.
11. Use the interrupts whenever possible. Polling the bus can cause false detections and cause slow response time and may miss a pressed button for example.
12. Place all I2C boards near together to keep the bus short.