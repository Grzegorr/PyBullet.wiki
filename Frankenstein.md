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
Joint name: b'pad_joint'
Joint type: 4


Joint index: 10
Joint name: b'preshape_1'
Joint type: 0


Joint index: 11
Joint name: b'proximal_joint_1'
Joint type: 0


Joint index: 12
Joint name: b'flex_joint_1'
Joint type: 4


Joint index: 13
Joint name: b'distal_joint_1'
Joint type: 0


Joint index: 14
Joint name: b'dist1_pad_joint'
Joint type: 4


Joint index: 15
Joint name: b'distal_1_tactile_joint'
Joint type: 4


Joint index: 16
Joint name: b'dist_1_tactile_to_sensor_1'
Joint type: 4


Joint index: 17
Joint name: b'dist_1_tactile_to_sensor_2'
Joint type: 4


Joint index: 18
Joint name: b'dist_1_tactile_to_sensor_3'
Joint type: 4


Joint index: 19
Joint name: b'dist_1_tactile_to_sensor_4'
Joint type: 4


Joint index: 20
Joint name: b'prox1_pad_joint'
Joint type: 4


Joint index: 21
Joint name: b'proximal_1_tactile_joint'
Joint type: 4


Joint index: 22
Joint name: b'prox_1_tactile_to_sensor_1'
Joint type: 4


Joint index: 23
Joint name: b'prox_1_tactile_to_sensor_2'
Joint type: 4


Joint index: 24
Joint name: b'prox_1_tactile_to_sensor_3'
Joint type: 4


Joint index: 25
Joint name: b'prox_1_tactile_to_sensor_4'
Joint type: 4


Joint index: 26
Joint name: b'prox_1_tactile_to_sensor_5'
Joint type: 4


Joint index: 27
Joint name: b'preshape_2'
Joint type: 0


Joint index: 28
Joint name: b'proximal_joint_2'
Joint type: 0


Joint index: 29
Joint name: b'flex_joint_2'
Joint type: 4


Joint index: 30
Joint name: b'distal_joint_2'
Joint type: 0


Joint index: 31
Joint name: b'dist2_pad_joint'
Joint type: 4


Joint index: 32
Joint name: b'distal_2_tactile_joint'
Joint type: 4


Joint index: 33
Joint name: b'dist_2_tactile_to_sensor_1'
Joint type: 4


Joint index: 34
Joint name: b'dist_2_tactile_to_sensor_2'
Joint type: 4


Joint index: 35
Joint name: b'dist_2_tactile_to_sensor_3'
Joint type: 4


Joint index: 36
Joint name: b'dist_2_tactile_to_sensor_4'
Joint type: 4


Joint index: 37
Joint name: b'prox2_pad_joint'
Joint type: 4


Joint index: 38
Joint name: b'proximal_2_tactile_joint'
Joint type: 4


Joint index: 39
Joint name: b'prox_2_tactile_to_sensor_1'
Joint type: 4


Joint index: 40
Joint name: b'prox_2_tactile_to_sensor_2'
Joint type: 4


Joint index: 41
Joint name: b'prox_2_tactile_to_sensor_3'
Joint type: 4


Joint index: 42
Joint name: b'prox_2_tactile_to_sensor_4'
Joint type: 4


Joint index: 43
Joint name: b'prox_2_tactile_to_sensor_5'
Joint type: 4


Joint index: 44
Joint name: b'proximal_joint_3'
Joint type: 0


Joint index: 45
Joint name: b'flex_joint_3'
Joint type: 4


Joint index: 46
Joint name: b'distal_joint_3'
Joint type: 0


Joint index: 47
Joint name: b'dist3_pad_joint'
Joint type: 4


Joint index: 48
Joint name: b'distal_3_tactile_joint'
Joint type: 4


Joint index: 49
Joint name: b'dist_3_tactile_to_sensor_1'
Joint type: 4


Joint index: 50
Joint name: b'dist_3_tactile_to_sensor_2'
Joint type: 4


Joint index: 51
Joint name: b'dist_3_tactile_to_sensor_3'
Joint type: 4


Joint index: 52
Joint name: b'dist_3_tactile_to_sensor_4'
Joint type: 4


Joint index: 53
Joint name: b'prox3_pad_joint'
Joint type: 4


Joint index: 54
Joint name: b'proximal_3_tactile_joint'
Joint type: 4


Joint index: 55
Joint name: b'prox_3_tactile_to_sensor_1'
Joint type: 4


Joint index: 56
Joint name: b'prox_3_tactile_to_sensor_2'
Joint type: 4


Joint index: 57
Joint name: b'prox_3_tactile_to_sensor_3'
Joint type: 4


Joint index: 58
Joint name: b'prox_3_tactile_to_sensor_4'
Joint type: 4Joint index: 0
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
Joint name: b'pad_joint'
Joint type: 4


Joint index: 10
Joint name: b'preshape_1'
Joint type: 0


Joint index: 11
Joint name: b'proximal_joint_1'
Joint type: 0


Joint index: 12
Joint name: b'flex_joint_1'
Joint type: 4


Joint index: 13
Joint name: b'distal_joint_1'
Joint type: 0


Joint index: 14
Joint name: b'dist1_pad_joint'
Joint type: 4


Joint index: 15
Joint name: b'distal_1_tactile_joint'
Joint type: 4


Joint index: 16
Joint name: b'dist_1_tactile_to_sensor_1'
Joint type: 4


Joint index: 17
Joint name: b'dist_1_tactile_to_sensor_2'
Joint type: 4


Joint index: 18
Joint name: b'dist_1_tactile_to_sensor_3'
Joint type: 4


Joint index: 19
Joint name: b'dist_1_tactile_to_sensor_4'
Joint type: 4


Joint index: 20
Joint name: b'prox1_pad_joint'
Joint type: 4


Joint index: 21
Joint name: b'proximal_1_tactile_joint'
Joint type: 4


Joint index: 22
Joint name: b'prox_1_tactile_to_sensor_1'
Joint type: 4


Joint index: 23
Joint name: b'prox_1_tactile_to_sensor_2'
Joint type: 4


Joint index: 24
Joint name: b'prox_1_tactile_to_sensor_3'
Joint type: 4


Joint index: 25
Joint name: b'prox_1_tactile_to_sensor_4'
Joint type: 4


Joint index: 26
Joint name: b'prox_1_tactile_to_sensor_5'
Joint type: 4


Joint index: 27
Joint name: b'preshape_2'
Joint type: 0


Joint index: 28
Joint name: b'proximal_joint_2'
Joint type: 0


Joint index: 29
Joint name: b'flex_joint_2'
Joint type: 4


Joint index: 30
Joint name: b'distal_joint_2'
Joint type: 0


Joint index: 31
Joint name: b'dist2_pad_joint'
Joint type: 4


Joint index: 32
Joint name: b'distal_2_tactile_joint'
Joint type: 4


Joint index: 33
Joint name: b'dist_2_tactile_to_sensor_1'
Joint type: 4


Joint index: 34
Joint name: b'dist_2_tactile_to_sensor_2'
Joint type: 4


Joint index: 35
Joint name: b'dist_2_tactile_to_sensor_3'
Joint type: 4


Joint index: 36
Joint name: b'dist_2_tactile_to_sensor_4'
Joint type: 4


Joint index: 37
Joint name: b'prox2_pad_joint'
Joint type: 4


Joint index: 38
Joint name: b'proximal_2_tactile_joint'
Joint type: 4


Joint index: 39
Joint name: b'prox_2_tactile_to_sensor_1'
Joint type: 4


Joint index: 40
Joint name: b'prox_2_tactile_to_sensor_2'
Joint type: 4


Joint index: 41
Joint name: b'prox_2_tactile_to_sensor_3'
Joint type: 4


Joint index: 42
Joint name: b'prox_2_tactile_to_sensor_4'
Joint type: 4


Joint index: 43
Joint name: b'prox_2_tactile_to_sensor_5'
Joint type: 4


Joint index: 44
Joint name: b'proximal_joint_3'
Joint type: 0


Joint index: 45
Joint name: b'flex_joint_3'
Joint type: 4


Joint index: 46
Joint name: b'distal_joint_3'
Joint type: 0


Joint index: 47
Joint name: b'dist3_pad_joint'
Joint type: 4


Joint index: 48
Joint name: b'distal_3_tactile_joint'
Joint type: 4


Joint index: 49
Joint name: b'dist_3_tactile_to_sensor_1'
Joint type: 4


Joint index: 50
Joint name: b'dist_3_tactile_to_sensor_2'
Joint type: 4


Joint index: 51
Joint name: b'dist_3_tactile_to_sensor_3'
Joint type: 4


Joint index: 52
Joint name: b'dist_3_tactile_to_sensor_4'
Joint type: 4


Joint index: 53
Joint name: b'prox3_pad_joint'
Joint type: 4


Joint index: 54
Joint name: b'proximal_3_tactile_joint'
Joint type: 4


Joint index: 55
Joint name: b'prox_3_tactile_to_sensor_1'
Joint type: 4


Joint index: 56
Joint name: b'prox_3_tactile_to_sensor_2'
Joint type: 4


Joint index: 57
Joint name: b'prox_3_tactile_to_sensor_3'
Joint type: 4


Joint index: 58
Joint name: b'prox_3_tactile_to_sensor_4'
Joint type: 4


Joint index: 59
Joint name: b'prox_3_tactile_to_sensor_5'
Joint type: 4


Joint index: 60
Joint name: b'base_tactile_joint'
Joint type: 4



Joint index: 59
Joint name: b'prox_3_tactile_to_sensor_5'
Joint type: 4


Joint index: 60
Joint name: b'base_tactile_joint'
Joint type: 4

```
