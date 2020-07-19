Welcome to the stm8_tests wiki!

These are some test programs that I used to verify the [stm8_libs](https://github.com/unfrozen/stm8_libs) library functions. You can use them to get something working on your boards, modify them to suit your needs, or just see how to use the library functions.

Each one makes a complete program, ready to program in your STM8 board.

* test_flash.c    Write pattern to Flash memory, verify, erase blocks.
* test_max7219.c  Display various things on the LED segments or matrix.
* test_tm1638.c   Display words on the LED segments.
* test_keypad.c   Get key presses and output to the UART.
* test_pwm.c      Control two servos or output PWM.
* test_ping.c     Control one to three HC-SR04 ultrasonic rangefinders, get distance(s).
* test_spi.c      Test and example for using hardware SPI.
* test_w1209.c    Use display, keys, relay, and temperature probe on W1209 board.