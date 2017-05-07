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

### Communicating with ELM327 and ECU
  To be able to gather any useful data, the first thing we have to do is initialize our ELM327 chip.  To do this we send the following commands


      #self.elm.write(b"ATZ\r\n")
      #x = self.elm.readline()
      #x = self.read_cmd()
      #print(x)
       
      #echo off
      self.elm.write(b"ATE0\r\n")
      x = self.read_cmd()
      print(x)

All these lines do is tell the ELM327 to reset itself, and then turn the echo function off, since we don't care to see what we are sending it.  There are other parameters that one can play around with, including: turning on/off linefeeds, turning low power mode on, or turning headers on.  Most of these functions are not of great importance to us, and therefore we do not deal with them.  From there we are ready to send commands to the ECU to gather some data.  

       self.send_command("010D")   #OBD command used to gather data about current RPMs
       #self.send_command("010D")  #OBD command used to gather data about current speed
	
       while 1:
          time.sleep(.1)
          self.send_command("")
          data = self.read_cmd()
          newData = self.interpret(data)
          print(newData)

The following lines show the commands used to send data that can be sent using CAN communication to our ECU.  Let's break up the uncommented command `010C`.  The first byte `01`, lets the ECU know that we are requesting it to show us current data [2]





References:
[2] https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf
