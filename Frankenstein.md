# Frankenstein  
## Basic Information  
[[Franka Panda Arm]] with its gripper detached, and [[ReFlex Hand]] attached on its place, and can be controlled by class [[Grasping]].

Final model has 27 joints(some fixed).  
7 joints(indexes 0-6) - panda's revolute joint  
index 8 joint - fixed connection with the hand(fixed joint)  

  
## Getting the model
The two models were connected by deleting links and joints that build the gripper of the panda arm and connecting it to the base of the ReFlex Hand. Fixeed joint between 'link_8' of panda arm and 'shell' link of the ReFlex Hand was added.

## Known Issues:  


## Joint names,types and indexes 
Legend:
0 - JOINT_REVOLUTE  
1 - JOINT_PRISMATIC  
2 - JOINT_SPHERICAL  
3 - JOINT_PLANAR  
4 - JOINT_FIXED  

```

```
