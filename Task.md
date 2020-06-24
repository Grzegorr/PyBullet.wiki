## Task Structure
Task is an array of waypoints, where each of the waypoints is an array of values which specifies next move of the arm.  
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