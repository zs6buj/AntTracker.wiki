When your flight system includes a compass/magnetometer:

0 Be sure to comment out this line like this :  //#define No_Compass  
1 Power up the craft.
2 Power up the ground ground system.
3 Power up the AntTracker.
4 When AntTracker successfully connects to the ground system, the LED on the front flashes slowly.
5 When AntTracker receives its first good GPS location record, the LED flashes fast.
6 Make sure the front of your craft is pointing in the direction of the AntTracker antenna at rest.
  The compass heading of the craft now determines the relative heading of the AntTracker antenna.
7 Push the home button to register the home position and heading.  The LED goes solidly on.
8 Enjoy your flight! The Tracker will track your craft anywhere in the hemisphere around you.

When your flight system does NOT include a compass/magnetometer:

0 Be sure to un-comment this line like this :  #define No_Compass  
1 Power up the craft.
2 Power up the ground system.
3 Power up the AntTracker.
4 When AntTracker successfully connects to the ground system, the LED on the front flashes slowly.
5 When AntTracker receives its first 3D fix GPS location record, the LED flashes fast.
6 Pick up your craft and walk forward several metres (4 to 8) in the direction of the AntTracker antenna at rest.
  This deternines the relative heading for the AntTracker antenna.
7 Return and push the home button to register the home position and heading. The LED goes solidly on.
8 Enjoy your flight! The Tracker will track your craft anywhere in the hemisphere around you.