  Before you build/compile the tracker firmware, be sure to un-comment the appropriate 
  #define macro according to your choice of heading source:

    //#define Heading_Source   1  // GPS 

    //#define Heading_Source   2  // Flight Computer 

    #define Heading_Source   3  // Tracker_Compass  

  If your servo pair is of the 180 degree type, be sure to comment out this line like 
  this:    

    //#define Az_Servo_360 

  Note that the elevation (180 degree) servo flips over to cover the field-of-view behind 
  you when the craft enters that space.

  If your servo pair comprises a 360 degree azimuth servo and 90 degree elevation servo, please
  un-comment the line like this:    

  `#define Az_Servo_360 - 360 degree - code contributed by macfly120`2
  