This is an example of how to use the hardware SPI library and testing and verifying it.

Three of the test cases are for testing transmit-only, receive-only, and transmit and receive. When receiving, the bytes are dumped in hex as UART messages. Transmit data is verified with an oscilloscope or logic analyzer, or in the case of TX+RX, the received data can be verified visually from the UART dumps. These tests are at slow speed (250khz) and most significant bit (MSB) first. MOSI and MISO are connected with a loopback jumper.

The fourth test case is sending data to an LED and keypad module with a TM1638 controller. The SPI speed is higher (1mhz), the data is least significant bit (LSB) first, and uses one bi-directional pin for input and output. The test loop sends a command to the tm1638 to read the keypad, then receives the keypad data. This was verified with UART messages and the oscilloscope.

Each SPI configuration has its own SPI context structure, and the library switches configuration as needed for the current device. NOTE: When switching between devices, you may need to call ```c spi_config(SPI_CTX *spi_context) ``` before asserting the device's *enable pin. The SPI library does not assert *enable, your code needs to do that before starting an SPI transaction. This example code shows how to do this.
```c
/*
 *  Chose the test to run.
 *  For the RX tests, connect MOSI (C6) to MISO (C7) and use a USB-TTL
 *  serial converter to get the results over serial.
 */
//#define TEST_TX	/* Test TX only transaction. */
//#define TEST_RX	/* Test RX only transaction. */
#define TEST_TXRX	/* Test combined TX+RX transaction. */
//#define TEST_TM1638	/* Text bidirectional mode with LED/KEYPAD device. */

/*
 *  Choose whether you want an SPI transaction every millisecond (better
 *  for viewing on oscilloscope, or every tenth second (better for watching
 *  UART output on terminal.)
 */
//#define TENTHS
#define MILLISECONDS
```
