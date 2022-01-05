  Before you build/compile the tracker firmware, you should edit config.h according to your circumstances and equipment. 

`//=================================================================================================`
`//                           I N P U T   C H A N N E L       How does telemetry enter the tracker?`
`//=================================================================================================`
`// Choose one only of these input channels `
`#define Telemetry_In  0    // Serial Port (default) - all protocols        `
`//#define Telemetry_In  1    // Mavlink BlueTooth Classic- ESP32 `
`//#define Telemetry_In  2    // Mavlink WiFi - ESP only`
`//#define Telemetry_In  3    // FrSky UDP - ESP only`
`//#define Telemetry_In  4    // FrSky BT classic - ESP32 only`

`//=================================================================================================`
`//                                 T E L E M E T R Y   P R O T O C O L`
`//=================================================================================================`
`// Select only one telemetry PROTOCOL here`
`//#define PROTOCOL 0     // AUTO detect protocol`
`#define PROTOCOL 1     // Mavlink 1`
`//#define PROTOCOL 2     // Mavlink 2`
`//#define PROTOCOL 3     // FrSky S.Port`
`//#define PROTOCOL 4     // FrSky F.Port 1`
`//#define PROTOCOL 5     // FrSky F.Port 2`
`//#define PROTOCOL 6     // LTM`
`//#define PROTOCOL 7     // MSP`
`//#define PROTOCOL 8     // GPS NMEA`

`//=================================================================================================`
`//                                      H E A D I N G   S O U R C E`
`//=================================================================================================`
`// Select one heading source. We need this to relate the external world of co-ordinates to the internal tracker co_ordinates.`
`//#define Heading_Source  1     // 1=Flight Computer GPS, `
`#define Heading_Source  2     // 2=Flight Computer Compass`
`//#define Heading_Source  3     // 3=Trackerbox_Compass `
`//#define Heading_Source  4     // 4=Trackerbox_GPS_And_Compass`

`//#define HMC5883L            // Select compass type`
`#define QMC5883L`

`// If the tracker box has a GPS AND a compass attached, we support a moving tracker. For example,`
`// the tracker could be on one moving vehicle and track a second moving vehicle, or a 'plane could `
`// always point an antenna at home base.`

`//=================================================================================================`
`//                              S E T   H O M E   O N   A R M`
`//#define SET_HOME_AT_ARM_TIME      // else set home location with push button`
`//=================================================================================================`

`#define home_decay_secs 60  // Home data decay secs. if power lost and restored within decay secs, Home is restored from NVM.`

`//=================================================================================================`
`//                      D E F A U L T   B L U E T O O T H   S E T T I N G S   `
`//=================================================================================================`
`// NOTE: The Bluetooth class library uses a lot of application memory. During Compile/Flash`
`//  you may need to select Tools/Partition Scheme: "Minimal SPIFFS (1.9MB APP ...) in the Arduino IDE`

`#define mavBT_Mode  1           // Master Mode - active, initiate connection with slave (name)`
`//#define mavBT_Mode  2           // Slave Mode - passive, advertise our hostname & wait for master to connect to us`
`const char* mavBT_Slave_Name   =   "Mavlink2BT"; //  "TARANISEP";  // Example`

`#define frsBT_Mode  1           // Master Mode - active, initiate connection with slave (name)`
`//#define frsBT_Mode  2           // Slave Mode - passive, advertise our hostname & wait for master to connect to us`
`const char* frsBT_Slave_Name   =   "Frs2BT"; `
`//=========================================================================================================`
`//                                    O T H E R   S E T T I N G S`
`//=========================================================================================================`
`//#define QLRS           // Un-comment if you use the QLRS variant of Mavlink `

`#define Data_Streams_Enabled        // Requests data streams from FC. Requires both rx and tx lines to FC. Rather set SRn in Mission Planner`


`//=========================================================================================================`
`//                                    S E R V O   S E T T I N G S`
`//=========================================================================================================`

  `//#define Az_Servo_360         // Means the azimuth servo can point in a 360 deg circle, elevation servo 90 deg`
                                 `// Default (comment out #define above) is 180 deg azimuth and flip over 180 deg elevation `

  `// Set the degree range of the servos here. Do not adjust servo mechanical limits here.                         `
  `#if defined Az_Servo_360   // 1 x 360, 1 x 90 (or 180) servos  `
    `int16_t minAz = 0;          // Az lower limit in degrees, left of tracker facing flying field`
    `int16_t maxAz = 359;        // Az upper limit in degrees`
    `int16_t minEl = 0;          // El lower limit in degrees, horizontal `
    `int16_t maxEl = 90;         // El upper limit in degrees, straight up`
  `#else                      // 2 x 180 deg servos`
    `int16_t minAz = 0;          // Az lower limit in degrees, left of tracker facing flying field`
    `int16_t maxAz = 180;        // Az upper limit in degrees, right of tracker facing flying field`
    `int16_t minEl = 0;          // El lower limit in degrees, horizontal and forward`
    `int16_t maxEl = 180;        // El upper limit in degrees, horizontal and rearward`
  `#endif `

  `// Sometimes the mechanical movement of a servo is reversed due to the orientation of its mounting`
  `// Its movement may be reversed here to compensate`
  `#define ReverseAzimuth          // my azimuth servo has a reversed action`
  `//#define ReverseElevation`


  `// Default values for SG90 servos; 500 and 2400`
  `// My 180 deg servos have a PWM range of 700 through 2300 microseconds. Your's may differ. `
  `// ADJUST THE MECHANICAL LIMITS OF MOVEMENT OF YOUR SERVOS HERE BELOW`

  `#if defined STM32F1xx      // my STM32 based tracker has different servos`
    `uint16_t minAzPWM = 600;   // right (because mine is reversed)`
    `uint16_t maxAzPWM = 2200;  // left   `
    `uint16_t minElPWM = 700;   // front`
    `uint16_t maxElPWM = 2300;  // back`
  `#else`
    `uint16_t minAzPWM = 625;   // right (because mine is reversed)`
    `uint16_t maxAzPWM = 2240;  // 2265;  // left `
    `uint16_t minElPWM = 700;   // front`
    `uint16_t maxElPWM = 2257;  // back  `
  `#endif`

    


`//=============================================================================================`
`//=====================   S E L E C T   E S P   B O A R D   V A R I A N T   ===================`
`//=============================================================================================`
`//#define ESP32_Variant     1    //  ESP32 Dev Module - there are several sub-variants that work`
`//#define ESP32_Variant     4    //  Heltec Wifi Kit 32 `
`#define ESP32_Variant     5    //  LILYGO® TTGO T-Display ESP32 1.14" ST7789 Colour LCD`
`//#define ESP32_Variant     6    // LILYGO® TTGO T2 ESP32 OLED Arduino IDE board = "ESP32 Dev Module"`
`//#define ESP32_Variant     7    // ESP32 Dev Module with ILI9341 2.8" colour TFT SPI 240x320`


`//=============================================================================================`
`//                            D E F A U L T   W I F I   S E T T I N G S   `
`//=============================================================================================`

`#define Start_WiFi                              // Start WiFi at startup, override startWiFi pin`

`#define HostName             "Frs2BT"        // This translator's host name`
`#define APssid               "AntTrackAP"     // The AP SSID that we advertise         ====>`
`#define APpw                 "12345678"         // Change me! Must be >= 8 chars`
`#define APchannel            9                  // The wifi channel to use for our AP`
`#define STAssid              "FrSkyToWiFi"    // Target AP to connect to (in STA mode) <====`
`#define STApw                "password"         // Target AP password (in STA mode). Must be >= 8 chars      `

`// Choose one default mode for ESP only - AP means advertise as an access point (hotspot). STA means connect to a known host`
`//#define WiFi_Mode   1  //AP            `
`#define WiFi_Mode   2  // STA`
`//#define WiFi_Mode   3  // (STA>AP) STA failover to AP `

`// Choose one default protocol - for ESP only`
`//#define WiFi_Protocol 1    // TCP/IP`
`#define WiFi_Protocol 2    // UDP `

`//  const char    *STAssid =     "EZ-WifiBroadcast";    `
`//  const char    *STApw =       "wifibroadcast";         `

`//  const char    *STAssid =     "TXMOD-54-DD-FE";   `
`//  const char    *STApw =       "txmod123"; `

`uint16_t  TCP_localPort = 5760;     `
`uint16_t  TCP_remotePort = 5760;    `
`uint16_t  UDP_localPort = 14550;    // Mav readPort,  Frsky +1`
`uint16_t  UDP_remotePort = 14555;   // Mav sendPort,  FrSky +1`


