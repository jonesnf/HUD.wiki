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

The following lines show the commands used to send data that can be sent using CAN communication to our ECU.  Let's break up the uncommented command `010C`.  The first byte `01`, lets the ECU know that we are requesting it to show us current data [2].  The next byte `0C` is the code used to let the ECU know that we are looking for RPM data.  So, putting the two bytes together, we are asking the ECU to send us current data about the car's RPM. The commented line works the exact same way but instead we send the code asking for speed, `0D`.  Finally, we have a infinite while loop that continuously sends carriage return statements (actually handled in our own `send_command` function), which will tell  the ELM327 chip to keep returning the data for the last sent commmand, RPM in our case. 

### Threading
  Finally, the last important aspect of our code is the use of threading.  This was sought to be implemented so we could have a way to display real time data of our car onto our UI.  Threading in python essentially works like this: You first create a "worker" who is a single thread of processing power that will go out and do a certain job in the background, so that you can continue to run your program without much interruption.  This is a specific aspect of parallel programming, so this experience served as a really cool introduction into the field.  The next thing done so that we are actually doing some real processing in parallel, is the introduction of another worker.  This worker, worker_2, is now in charge of collecting the speed data, while worker_1 is responsible for collecting RPM data.  Together, they can provide real time data concurrently to our GUI.  Some import aspects are: 

     wx.PostEvent(self._notify_window, SpeedEvent(newData))

which signifies our gui that we have new data coming in, and posts it based on how we have defined the function `SpeedEvent` in our code.  One thing that we had to keep in mind is that while having two threads, or "workers", certainly increases efficiency, it is important that we are cautious with what they are trying to access, since they are essentially running in parallel.  To combat any serious errors, we use a concept called `Lock()`, which locks a certain set of operations in our code, so that only one thread can use it at a time.  This is very useful so that both threads don't try to open the port and try to send data at the same time.

The lock is first created by 
     serialLock = threading.Lock()

and then implemented by the `acquire` and `release` function

     serialLock.aqcuire()
     self.elm = serial.Serial(port, parity = serial.PARITY_NONE, stopbits = 1, bytesize = 8, timeout = 1)
     print(self.elm.is_open)
     self._port_connected = True
     serialLock.release()

This is how we are able to gather two different pieces of data in real time.  

References:
[2] https://www.elmelectronics.com/wp-content/uploads/2016/07/ELM327DS.pdf
