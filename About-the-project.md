### Goal
This project is a result of my semestral assignment from Computer Architectures (b0b35apo). 

From the proposal:
> As my semestral assigment I will build a control circuit for a wood dryer.
This circuit would control heating and air circulation elements to achieve
quick, controlled and even drying of wood inside an enclosed chamber. It
would achieve this by reading input from several temperature and humidity
sensors. For added safety (as dry wood is highly flamable) some fearures
(smoke sensor, flame sensor, quick disconnect, etc.) will be provided.

### Motivation
In my spare time I make guitars (and other wooden stuff). The ability to accurately dry wood speeds up the process and results in higher quality of the product.

### Architecture 
The project consists of two major parts. I/O expander and Main controller.

**Main Controller:**

Main controller is the brain of the whole system. It uses an RISC-V based Esp32 MCU with Nuttx RTOS. It's jobs include refreshing of the screen and polling the current state of the sensors.

**I/O Expander:**

I/O expander is used to expand the limited GPIO capabilities of the main controller. It is currently based on an Arduino Uno (ATmega328p) MCU, with likely upgrade to larger chip (ATmega2560 or similar) in the future. I/O expander's firmware uses interrupt-driven architecture, as it mostly responds to external interrupts, doing very little (reading the sensors) on its own.

**UART Protocol:**

I/O expander and main controller communicate using a custom protocol, using UART as its physical layer. The protocol is structured as so:
- Packet header: bytes 'S', 'P' (**S**tart of **P**acket)
- Packet command: 2 bytes
- Packet payload: 8 bytes
- Packet tail: bytes 'E', 'P' (**E**nd of **P**acket)
- CRC16 Checksum

The protocol implements Stop-And-Wait ARQ, as the speed of transfer and relatively small packets (16 bytes) don't create big delays during transmission.

