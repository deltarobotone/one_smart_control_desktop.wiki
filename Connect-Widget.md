## Setup the Robot

Please...
- Power your robot with the power supply (5V 4A).
- Connect Delta Robot One to your device like a pc or notebook using an USB cable. 
- Take the USB Mode switch to control mode (Ctrl). It can be found on the right side of the display on the circuit board.
- Take the robot in serial remote mode using the menu (Menu -> Remote-> USB Serial) 


[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(21).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(21).png)

## Connect the Robot

Initial state of connect widget. It's only possible to scan all the COM ports of you device. Please press the scan/refresh button.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(11).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(11).png)

The software scans all 256 COM ports of your device. It takes around 30 seconds to check all ports for devices. A progressbar shows the state of the scan.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(12).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(12).png)

All availible ports are listed in the listview on the right side after a scan. If there is no port availible an infoscreen appears.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(13).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(13).png)

Select the port of your robot. If you don't know wich port the robot is connected use the windows device manager to check where an arduino is plugged in or try all ports out. The robot only connects after a successful handshake. Please press the connect button on the left.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(14).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(14).png)

The robot and your device are doing a handsake. The ID of the robot will be checked. It takes around one second.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(15).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(15).png)

If the handshake is successfully done the robot is connected to the control software. Now you are able to control the robot and create some flowcharts.

**Attention: Every command runs directly after connecting the robot!**

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(16).png" width="500">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(16).png)
