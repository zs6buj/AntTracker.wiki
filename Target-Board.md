
   From version 2.11 the ESP32 Dev Board is supported. On this board only, WiFi and Bluetooth input of Mavlink telemetry is 
   possible as a #defined option.

   The original target board is an STM32F103 "Blue Pill", chosen for its relative power, small size 
   and second (multi) serial port(s) for debugging. The arduino Teensy 3.x is also suitable,
   but much more expensive and pin designations need to change. . The arduino mini pro or similar can be 
   made to work but is not ideal for performance reasons and lack of second (debugging) serial port.