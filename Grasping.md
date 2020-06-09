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
  
## closeHandTorques()/openHandorques()  
This function is used to close and open hand with torque control. It uses torques predefined inside the function. It also takes care of disable VELOCITY/POSITION control, as needed for torque control in pyBullet(look quickstart guide). **The function must be used on every step of the simulation, as it applies torque only at given step.**  
Example Code:
```
for i in
 range (0,200000):
    if i % 5000 <= 2500:
        G.closeHandTorques()
    if i % 5000 > 2500:
        G.openHandTorques()
    p.stepSimulation()
    time.sleep(1./240.)
```
  
  
## Finger spreading  
On one side of the hand there is two fingers, and the angle between then can be adjusted. There is a method for it in 'Grasping' class. The argument is an angle by which every finger will move from its original position, so 0 deg for fingers together, 90 deg for fingers completely spread. Example code:  
```
G = Grasp(p,TheArm)  
G.spreadFingers(90)  
```
  
## Reading sensor output  
**readTactile()** is used to read out outputs of the tactile sensors in organized order. The output is 6 arrays - one for each proximal and distal part of the finger. Each entry is a readout of force in a fixed joint connecting the pad to the finger. The output is organised as shown below. More on sensor placement and naming convention in [[ReFlex Hand]].
```
return proximal1, proximal2, proximal3, distal1, distal2, distal3
```
Example use, together with using it for interface update(interface can be skipped, it is just for graphica representation):  
```
import pybullet as p
from Grasping import Grasping as Grasp

G = Grasp(p,TheArm)
I = Interface.Interface()
for i in range (0,200000):
    if i % 20 == 0:
        proximal1, proximal2, proximal3, distal1, distal2, distal3 = G.readTactile()
        I.updateWindow(proximal1, proximal2, proximal3, distal1, distal2, distal3)
    if i % 5000 <= 2500:
        G.closeHandTorques()
        G.spreadFingers(60)
    if i % 5000 > 2500:
        G.openHandTorques()
        G.spreadFingers(60)
    p.stepSimulation()
    time.sleep(1./240.)
```
  
## turnSensorsOn()  
This function is used to enable torque sensing is specified joints. It's run when initializing Grasping. REMEMBER: sensing needs to be enabled before reading forces in joints!
   

## Stiff finger hand closing  
Closing the hand can be done with 'Grasping' class from 'Grasping' script. Argument taken is angle in degrees. The convention is **0 deg for open hand, 180 deg for closed hand**. Position control with maximum speed of 1 is used. Example code:  
```
G = Grasp(p,TheArm)  
G.stiffFingerClosePosition(90)  
```
  







