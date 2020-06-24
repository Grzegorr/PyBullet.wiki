## Task Structure
Task is an array of waypoints, where each of the waypoints is an array of values which specifies next move of the arm. These are used to generate dataset of tactile readings, grasp failure ground truth and data for physical model.   

### Array structure
The structure of the task is:  
```
[waypoint1, waypoint2, ..... , waypointN]
```
The structure of waypoint array is:  
```
[startStep, position, orientation, targetVelocity, maxVelocity, velocityGain, positionGaing]
```
startStep - simulation step defining when the action should start, **first one shpuld start not earlier then step 6500, to allow time for grabbing the object**  
position - in world coordinates  
orientation - quaternion, recommended to use pybullet.getQuaternionFromEuler([ , , ])  
rest - look in Quickstart Guide for arm position control


### Storage
The tasks are stored in "Tasks" folder as a numpy array. It allows to read and save them quickly in a form they are to be used.  
Example code for saving:  
```
entryName = "PayloadHitTable.npy"
fileName = "Tasks/" + entryName
np.save(fileName, task)
```

Example code for loading: 

```
task = np.load("Tasks/PayloadHitTable.npy", allow_pickle = True) 
```
  
### Collision Detection  
Collisions may cause a fail of the grasp not corresponding to accelerations coming from the movement of the arm. It may include arm colliding with itself, table or floor, or payload colliding with any of these objects. Therefore, at each simulation step two flags are computed - unwanted collision flag and grasp failure flag. If the unwanted collision flag is raised earlier then grasp flag, the task is considered as faulty and not to be included in dataset. [[Results 4 AutoTask_MVP]] is showing MVP of this system.  
**Carefull - it is dependent on loading objects in order shown in [[Results 4 AutoTask_MVP]], as hard coded values are used for objects ID**  
  
### Acceleration control  
While no direct way to control acceleration, and hence inertial force is implemented, it is varied by by adjustment of other inputs. This is due to the fact that torque control is hard to implement, requires very good model of the arm, and makes the movements dependent on payload. The acceleration is adjusted indirectly by max speed, target speed, and PD gains, which control the position of the arm. 


## Test Tasks  
Few test tasks were manually coded to test and demonstrate capability of correct data gathering. The location and names of the arrays, in respect to the repository is:  
```
Tasks/ArmHitFloor.npy         
Tasks/ArmHitTable.npy        
Tasks/PayloadHitTable.npy      
Tasks/SuccessfulLift.npy   
Tasks/FailedLift.npy
```
Any of these can be directly loaded into script described in [[Results 4 AutoTask_MAVP]]. 

### "Hit" Tasks  
Tasks with keyword "Hit" are to check if unwanted collision flag is raised before grasp failure flag. 
  
## Procedurally Generated Tasks  