There are two common tm1638 boards on eBay. The cheaper has 8 keys and 8 LEDs above the 7-segment display. The 16 key one is larger, but does not have the 8 LEDs above the display.

The test program has four main options and another to test blinking.
```c
//#define SHOW_NUMBER   /* show incrementing number */
//#define SHOW_CLOCK    /* show incrementing clock */
#define SHOW_WORDS      /* show selected words */
//#define SHOW_KEYS     /* read keys and echo to display */

/* Blink test may be combined with anything */
//#define TEST_BLINK    /* test blink function: 8 seconds on, 8 off */
```
If you use SHOW_KEYS, every key press will send a character to the 7-segment display. On the 8 key board, the light above the key will also turn on while the key is pressed.