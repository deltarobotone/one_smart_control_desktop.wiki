## The Workingspace

Tis widgets gives you a better view of the limits the robot has because of it's kinematics. To provide a better usablility the workingspace widges shows your control commands directly. Not only the position of the tool center point but also the light and the gripper state of the robot. The round area on this widget shows the 2D workingspace (X/Y-Axis) of the robot. On the right side is an vertical bar wich reprents the third dimention (Z-Axis) and the 4 levels splittet by horizontal lines. 

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(8).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(8).png)

If you moving the TCP of the robot (displayed as a cross) on the Z-Axis you can check out the diffent levels of the working space. What happens? The area for X/Y movement is getting bigger or smaller depending on the level of the Z-Axis. At the first and the last level the workingspace is very small. That is because of the robot kinematics. The workingspace the robot could reachon the different levels is displayed in a gray circle. The not reachable area has a gray pattern. This area the robot can reach on a different level.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(9).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(9).png)

If the robot TCP leaves workingspace the area is painted in red. So you can see the not reachable positions on the level. In this state you can't add the command to the flowchart. Move the TCP back to the reachable area and move on.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(10).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(10).png)

In this image the workingspace shows a green light. the light is displayed depending on the intesity and the colour of the light control widget. The TCP is painted in a blue colour wich means the gripper is closed.

[<img src="https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(7).png" width="300">](https://raw.githubusercontent.com/deltarobotone/image_database/master/smart_control/smart_control%20(7).png)