## Grasping Class
'Grasping' is located in 'Grasping' script. It takes PyBullet client and ID of the arm as inputs. Simplest code:  
```
import pybullet as p
import pybullet_data
import pybullet_robots.panda.panda_sim as panda_sim
from Grasping import Grasping as Grasp

#Connet to the API
physicsClient = p.connect(p.GUI)
#Path to defaultyly downloaded data
p.setAdditionalSearchPath(pybullet_data.getDataPath())
#Spawn a robot in a given place
cubeStartPos = [0,0,1]
cubeStartOrientation = p.getQuaternionFromEuler([0,0,0])
Id = p.loadURDF("franka_panda/panda.urdf",cubeStartPos, cubeStartOrientation)
G = Grasp(p,Id) 
```




## Finger spreading  
On one side of the hand there is two fingers, and the angle between then can be adjusted. There is a method for it in 'Grasping' class. The argument is an angle by which every finger will move from its original position, so 0 deg for fingers together, 90 deg for fingers completely spread. Example code:  
```
G = Grasp(p,TheArm)  
G.spreadFingers(90)  
```




## Stiff finger hand closing  
Closing the hand can be done with 'Grasping' class from 'Grasping' script. Argument taken is angle in degrees. The convention is **0 deg for open hand, 180 deg for closed hand**. Position control with maximum speed of 1 is used. Example code:  
```
G = Grasp(p,TheArm)  
G.stiffFingerClosePosition(90)  
```
