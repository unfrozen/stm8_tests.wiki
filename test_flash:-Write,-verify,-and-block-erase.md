This program writes a pattern to Flash memory and then verifies it. It uses the UART and your serial adapter (115200 baud) to tell you if there are any errors. Then it uses the flash_clear() function to erase blocks in the Flash memory.

You can verify the erase function by reading out the program memory with your ST-LINK and stm8flash, then view memory with `hd -v image | less`

The flash_clear() function uses block erase when possible, and simple byte writes for the top and bottom as needed.
