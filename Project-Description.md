For this group final project, we will attempt to build our heads up display using:

    1.) a raspberry pi 3
    2.) a 3.5" LCD Screen
    3.) an ELM327 OBD Bluetooth adapter
    4.) (optional) pyOBD python library for communicating with ELM327 OBD adapter


Essentially, how our system works is that we pull data from the Engine Control Unit (ECU) from the car using the ELM327 OBD Bluetooth adapter, which is then sent to our raspberry pi (RPi) through it's onboard bluetooth module.  The RPi then displays that data onto our 3.5" LCD monitor, which is positioned on full brightness underneath our windshield.  The data comes back to our RPi in hex format, usually 7-10 bytes at a time, so we have written an algorithm to convert that into readable data.  This, along with some other useful information will be presented in later sections.  For now, we must address the crucial, yet unfortunate part of our project, [Project Obstacles]. 