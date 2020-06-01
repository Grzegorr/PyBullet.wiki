## Grasping Class
'Grasping' is located in 'Grasping' script. It takes PyBullet client and ID of the arm as inputs. Simplest code:  
```
import pybullet as p
import pybullet_data
import pybullet_robots.panda.panda_sim as panda_sim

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






## Stiff finger hand closing  
Closing the hand can be done with 'Grasping' class from 'Grasping' script. Argument taken is angle in degrees. The convention is **0 deg for open hand, 180 deg for closed hand**. Position control with maximum speed of 1 is used. Example code:  
```
G = Grasp(p,TheArm)  
G.stiffFingerClosePosition(90)  
```
