This is our ECE 387 Final Group project Heads up display wiki!

Our plans for our final project has since changed from our initial proposal, however, we included it below just reference how different our project is now.  The main culprit for why we had to change course is the fact that the OBD-II to UART adapter was sold out for a very long period of time.  To bypass the old proposal, and to get to the point, please head over to [Problem](https://github.com/jonesnf/HUD/wiki/Problem).

This is also serving as a placeholder for our proposal.  Our proposal is the following: 

For our group project, we aim to construct a homemade Heads Up Display that sits in your car and displays your speed and direction onto your windshield.  To construct this device, we will be using an Arduino with an OBD-II to UART adapter that was developed by Sparkfun electronics[1].  The OBD-II connector plugs directly into your car’s OBD-II port, which is on most car models from 1996 and up.  Next, we will transfer the data to our Arduino using UART communication, and finally display our selected data onto the user’s windshield.  How we project our data is a challenge we can already see ourselves running into.  For now, we plan on using a bright LED screen that will be directly under a lens, to magnify and align the data, and then display it on the windshield.   To get the best results for our user, we will have to tinker with how we project our data onto the windshield, which might include us using a reflective film so that we can see clearly even during the daytime. 

Since our OBD-II to UART adapter won’t be using all of our Arduino pins, we also look to explore the use of additional sensors, such as a temperature sensor, or an external ultrasonic sensor for blind spot monitoring.  Our overall goal is to provide the driver an easier and safer experience while driving by limiting the time that their eyes are off the road.  


[1]  [OBD-II to UART Arduino adapter](https://www.sparkfun.com/products/9555?_ga=1.143790513.581750235.1485815248)

