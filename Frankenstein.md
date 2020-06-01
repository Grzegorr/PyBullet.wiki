# Frankenstein  
## Basic Information  
[[Franka Panda Arm]] with its gripper detached, and [[ReFlex Hand]] attached on its place, and can be controlled by class [[Grasping]].

Final model has 27 joints(some fixed).  
7 joints(indexes 0-6) - panda's revolute joint  
index 8 joint - fixed connection with the hand(fixed joint) 
10,16 joints - "spreading fingers" joints, there are not independent.
11,17,22 - joints connecting fingers to the palm  

  
Usefull info:  
The yellowish parts are called 'finger_x_flex_link'  
The links called 'distal_x_pad' are just a coating, do not consider as a separate section of a finger  


  
## Getting the model
The two models were connected by deleting links and joints that build the gripper of the panda arm and connecting it to the base of the ReFlex Hand. Fixeed joint between 'link_8' of panda arm and 'shell' link of the ReFlex Hand was added.

## Known Issues:  

The Hand is modelled with a single joint per finger, so the fingers dont bend.

## Joint names,types and indexes 
Legend:
0 - JOINT_REVOLUTE  
1 - JOINT_PRISMATIC  
2 - JOINT_SPHERICAL  
3 - JOINT_PLANAR  
4 - JOINT_FIXED  

```
Number of joints in the Frankenstein: 27

Joint index: 0
Joint name: b'panda_joint1'
Joint type: 0


Joint index: 1
Joint name: b'panda_joint2'
Joint type: 0


Joint index: 2
Joint name: b'panda_joint3'
Joint type: 0


Joint index: 3
Joint name: b'panda_joint4'
Joint type: 0


Joint index: 4
Joint name: b'panda_joint5'
Joint type: 0


Joint index: 5
Joint name: b'panda_joint6'
Joint type: 0


Joint index: 6
Joint name: b'panda_joint7'
Joint type: 0


Joint index: 7
Joint name: b'panda_joint8'
Joint type: 4


Joint index: 8
Joint name: b'connecting_joint'
Joint type: 4


Joint index: 9
Joint name: b'shell_to_pad'
Joint type: 4


Joint index: 10
Joint name: b'preshape_1'
Joint type: 0


Joint index: 11
Joint name: b'proximal_joint_1'
Joint type: 0


Joint index: 12
Joint name: b'proximal_1_to_pad'
Joint type: 4


Joint index: 13
Joint name: b'proximal_1_to_flex'
Joint type: 4


Joint index: 14
Joint name: b'flex_to_distal_1'
Joint type: 4


Joint index: 15
Joint name: b'distal_1_to_pad'
Joint type: 4


Joint index: 16
Joint name: b'preshape_2'
Joint type: 0


Joint index: 17
Joint name: b'proximal_joint_2'
Joint type: 0


Joint index: 18
Joint name: b'proximal_2_to_pad'
Joint type: 4


Joint index: 19
Joint name: b'proximal_2_to_flex'
Joint type: 4


Joint index: 20
Joint name: b'flex_to_distal_2'
Joint type: 4


Joint index: 21
Joint name: b'distal_2_to_pad'
Joint type: 4


Joint index: 22
Joint name: b'proximal_joint_3'
Joint type: 0


Joint index: 23
Joint name: b'proximal_3_to_pad'
Joint type: 4


Joint index: 24
Joint name: b'proximal_3_to_flex'
Joint type: 4


Joint index: 25
Joint name: b'flex_to_distal_3'
Joint type: 4


Joint index: 26
Joint name: b'distal_3_to_pad'
Joint type: 4

```
