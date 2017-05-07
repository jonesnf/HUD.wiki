To access our full code, please click [here](https://github.com/jonesnf/HUD/blob/master/HUD_RPM_SPEED.py). 

In this section I will be breaking down our code to explain some import aspects.  To begin, we start with one of the most important aspects: 

### Setting Up Communication with ELM327 OBD Bluetooth

  To be able to talk to devices via bluetooth, we were able to successfully use the Python Library "Serial".  This library provides some basic functionality with regards to opening up a serial port on your current device, talk to the object using said port, and then closing off communication if necessary.  The following code details how this is done.  

First, we check to see which port our device is currently on.  This will cycle through a list of ports on /dev/rfcommX, where X is some integer. 
    
       self.available = []
     
       for i in range(256):
       try:
	    self.s = serial.Serial("/dev/rfcomm"+str(i))
	    self.available.append(self.s.portstr)
	    self.s.close()
       except serial.SerialException:
	    pass

Then, we open that port for communication

         for port in self.available:
               print("Available ports: " + str(port))
	       wx.PostEvent(self._notify_window, ConnectEvent(port))
		
	      try:
		self.elm = serial.Serial(port, parity = serial.PARITY_NONE, stopbits = 1, bytesize = 8, timeout = 1)
		print(self.elm.is_open)
		self._port_connected = True
	      except serial.SerialException as e:
                         print(e)

The `wx.PostEvent` function will be covered later, in the threading section.  For now, all we need to know is that `serial.Serial()` is doing the bulk of the work, handling the initialization of that port to be ready for use.  We always want to wrap our port opening sections with try/except statements just in case we are not able to successfully connect to that port.  
