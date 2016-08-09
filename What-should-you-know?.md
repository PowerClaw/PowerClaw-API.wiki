* Communication is via a serial port, which is essential to know what the serial port occupies **PowerClaw**.
* There is a communication protocol through which the sensation / action play is sent. This protocol is detailed in the API section
* To communicate with any application **API PowerClaw** is important to send the correct number of characters (8), these characters include the character '.' This tells us where start reading the signal sent.
* If more or less than 8 characters are sent will stay on hold until receiving the missing characters
* The baud rate is 115200
* If information is sent to **PowerClaw** by a for / while without pause information will be lost. 20 different signals were sent successfully taking a break of 15 milliseconds between each signal