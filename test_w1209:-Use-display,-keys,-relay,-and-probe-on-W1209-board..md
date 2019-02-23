The W1209 is sold as a thermostat board with three LED digits, a relay, a temperature probe, and three push buttons. They are very inexpensive; two dollars is a common price. If three LED digits and buttons are enough, it is convenient to have them on the same board as the CPU.

This test/example program lets you try out the board in three different ways. The first shows a counter that increments every second (0 to 999). The second option shows a number of English words that can show on the LEDs. The third shows the raw temperature probe number. All three will show the hexadecimal key value when you press a key (0x30, 0x31, 0x32) and again when you release the key (with bit-7 set, 0xb0, 0xb1, 0xb2). The second key starts a fast blink of the LEDs and the third key starts a slow blink. The first button turns blink off. Also, the relay and its LED are turned on while any button is pressed. (Note the relay needs the 12 volt power connected.)
```c
/*  Choose one of these display options  */

#define SHOW_NUMBER	/* show incrementing number */
//#define SHOW_WORDS	/* show selected words */
//#define SHOW_PROBE	/* show raw probe value */
```
This program uses my regular library header files and the lib_adc, lib_bindec, and lib_clock libraries.

You can find more detailed information in my wiki in the stm8s_libs section here:
[lib_w1209 details](https://github.com/unfrozen/stm8_libs/wiki/lib_w1209:-Use-display,-keys,-relay,-and-probe-on-W1209-board.)

You may contact me at richard@hodges.org and I am available for embedded projects.