## API

**PowerClaw API** function is to receive, monitor and execute sensations. API has a protocol for any application / programming language that supports communication via serial port, can interact. PowerClaw API is compatible with any operating / programming language system that supports serial port.

Let us join in 2 sets sensations: touch (vibration, roughness, contact) and temperature (heat, cold). We can send two different sensations at the same time at different group to the same hand.


Connection

To connect with API in general with any serial port requires 3 data:
* **Serial port name.** Normally in Linux environments is /dev/ttyUSB* on OSX is /dev/tty.*, for windows is COM* 
* **BaudRate.** Is 115200
* **DataBits.**  Is 8


Communication protocol

The communication protocol API PowerClaw was built to be intuitive. You can send sensations to a finger or an hand or hands. The protocol expects 8 characters:

* **Initial character.** '.' character start signal

***

* **Hand.**
* 'l' send sensation left hand
* 'r' send sensation right hand
* 'h' send sensation both hands
* ‘z’ stop all sensations

***

* **Finger.**
* 't' send sensation thumb finger
* 'i' send sensation index finger
* 'm' send sensation middle finger
* 'r' send sensation ring finger
* 'p' send sensation pinkie finger
* 'h' send sensation all fingers
* 'z' stop all sensations specific hand

***

* **Phalanx.**
* ‘0’ Always be 0

***

* **Sensation.**
* 'c' send sensation contact
* 'r' send sensation roughness
* 'v' send sensation vibration
* 'o' send sensation cold
* 'h' send sensation heat
* 'z' stop all sensation specific finger

***

* **Total**
* **'000',** 3-digit number that specifies the intensity of sensation

***