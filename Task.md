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
  
## Test Tasks  
  
## Procedurally Generated Tasks  