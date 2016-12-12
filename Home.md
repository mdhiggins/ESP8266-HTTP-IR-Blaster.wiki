Welcome to the ESP8266-HTTP-IR-Blaster wiki!

Here is a step by step guide to flashing and getting the script up and running.

1. Download the firmware (a .bin file) from here: https://github.com/esp8266/Basic/tree/NewWebSockets/Flasher/Build/4M (firmware should be version 3.0)

*Filename should be ESP8266Basic.cpp.bin*

2. [NodeMCU-flasher software](https://github.com/nodemcu/nodemcu-flasher)

3. Wire the board and your IR Receiver and LED as below

![fwdyrhrittd0ofg](https://cloud.githubusercontent.com/assets/3608298/21053650/64b46402-bdf8-11e6-8198-a8f73761b194.png)

4. Connect your ESP8266 via USB to your computer

5. Determine your COM port by opening device manager after the device has been connected.

![image1](https://cloud.githubusercontent.com/assets/3608298/21062505/3d13b6d8-be1f-11e6-80de-1996ac4f03fa.PNG)

*In this case its COM4, look for the same text in your device manager*

6. Extract NodeMCU Flasher and Run `ESP8266Flasher.exe` (found in `/Win32/Release` or `/Win64/Release`)

7. Point to your ESP8266Basic.cpp.bin file and set offset to 0x00000

![image2](https://cloud.githubusercontent.com/assets/3608298/21062639/c2f739aa-be1f-11e6-9b2d-ac9211028230.PNG)

![image3](https://cloud.githubusercontent.com/assets/3608298/21062907/04b046e2-be21-11e6-9144-e32942b69484.PNG)

8. Set your baud rate to **9600** and your flash size to **4M**

![image4](https://cloud.githubusercontent.com/assets/3608298/21062665/d4fe2a46-be1f-11e6-9a3e-02befcb8b524.PNG)

9. Flash _(this may take 5-10 minutes)_. Reboot the device by unplugging and replugging or pressing reset button.

![image5](https://cloud.githubusercontent.com/assets/3608298/21062672/da8d32c2-be1f-11e6-8b0b-6a2d95dcfa21.PNG)

10. Connect to the WiFi network being broadcast by your ESP8266, starts with ESP**

![image7](https://cloud.githubusercontent.com/assets/3608298/21062700/ff8a8e58-be1f-11e6-9005-96ae2331e51c.png)

11. Navigate in your browser to `http://192.168.4.1/`

![image8](https://cloud.githubusercontent.com/assets/3608298/21062720/1b6a301a-be20-11e6-98a9-967dd697a47d.PNG)

12. Paste the code from [default.bas](https://github.com/mdhiggins/ESP8266-HTTP-IR-Blaster/blob/master/default.bas) on Github into your textbox for default.bas in the browser

![image10](https://cloud.githubusercontent.com/assets/3608298/21062743/2ee88ace-be20-11e6-8438-1db6aef7751f.PNG)

13. Click `[RUN]` which should bring you to the following page

![image11](https://cloud.githubusercontent.com/assets/3608298/21062762/3edae954-be20-11e6-8c92-2430f49d6d47.png)

14. Point your remote at the IR receiver and press whichever button you wish to capture. The code should appear in the first text box. Name this code and save it to one of the 6 slots

![image12](https://cloud.githubusercontent.com/assets/3608298/21062780/5a516cf8-be20-11e6-9222-7ca904dcdfb7.png)

15. Connect you ESP8266 to your wireless router. This will change the IP address of the ESP8266 and you will need to enter a different address in the URL to access it. Your router should be able to display a list of wireless clients to get you this IP address, or you could hard code it in the settings panel. Save, then Restart.

![image9](https://cloud.githubusercontent.com/assets/3608298/21062795/7032b720-be20-11e6-9f6f-d4a99c93607a.PNG)

16. Execute IR commands using the `http://[IPAddress]/msg?code#` where the `#` corresponds to one of the 6 slots you previously saved.

![final](https://cloud.githubusercontent.com/assets/3608298/21063410/7eddc794-be23-11e6-8f75-a65225585201.PNG)

17. Add pulse/repeat options as needed (see Readme)

18. To set this up with Alexa you will need to forward an external port to this device and make an IFTTT trigger that points to the device. For example I'm forwarding port 8081 to my device and then pointing IFTTT to my external IP address.

![ifttt-example](https://cloud.githubusercontent.com/assets/3608298/21062872/ce8d0302-be20-11e6-8225-8e77f96e36f7.PNG)