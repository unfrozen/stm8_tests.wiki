If you would like to measure a distance up to ten or twelve feet with accuracy, an ultrasonic rangefinder may be a good solution. The HC-SR04 is an inexpensive example (I just bought ten on eBay for $1.20 each.) They have a narrow (15 degree) beam width, so you might want more than one in your device.

The library is "lib_ping" and this example program shows how to initialize the device(s) and get a distance reading every 100 milliseconds. The output is sent over the UART serial like at 115200 baud.

The library sends a 10 microsecond pulse to the ultrasonic device, and then the device sends back a pulse equal to the sonic round trip time. When the pulse is complete (generally 20 milliseconds or less), the library calls your callback function so you can do something with the distance value.

The STM8S103 has three fixed Timer2 inputs for the distance pulse. The trigger pins can be anything you wish. I suggest that you start with this example code and modify it to your needs. There are a number of structures that define the pins and callback functions that may not be obvious the first time.