## Introduction  
Script Name: Results6_Calibration.py  
  
The Calibration process is used to get a baseline resistande of the grasp to external forces working on the load. As we expect all the force to be cause by either gravity or acceleration of the object, the forces are simulated for the calibration part as an acceleration field. This is done in in 648 directions, what gives 10 degrees resolution for both angles in spherical system of coordinates. In order to get maximum acceleration that the grasp can handle, each of the direction is simulated as a separate simulation. The simulation starts from reading in the environment, aproaching the payload carefully and grasping it in the same way as for the data generation. Then the arm is placing itself in the calibration position, which can be quickly defined as palm facing straight upwards. After this position is stabilazed, the accelearation field is set to zero and is increased with everry simulation step. The simulation is 24.000 steps long, while the gravity starts to pick up from zero at step 10000, 0.05 m/s^2, uodated every 10 steps, providing acceleration field in range between 0 and 700 m/s^2 with resolution of 05. m/s^2. As the acceleration is defined in cartesian coordinates, the translation from polar coordinates must be done at each time acceleration field is adjusted. Results for 0.5kg cylinder with friction cooeficient on 0.4 are swown below.

Calibration Pose  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/CalibrationPose.PNG)

Facing Flat Circle   
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/FacingFlatAccl_Calibration_cylinder.png)

Facing Edge Circle  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/FacingEdgeAccl_Calibration_cylinder.png)

Horizontal Circle  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/HorizontalAccl_Calibration_cylinder.png)
  
## Known Issues  
