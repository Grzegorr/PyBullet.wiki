# ReFlex Hand  


## Basic Information  
  
Manufacturer: RightHand Labs  
No of fingers: 3  
Degrees of Freedom: 4 (1 for 2 fingers rotation, 3 for each of fingers)  

## Getting the model  
  
The model was extracted from the package made by PhD student Mabel Zhang, accessible at https://github.com/mabelzhang/tactile_triangles . The xarco.urdf file was transfered to urdf file by command
  
```
rosrun xacro xacro --inorder -o model.urdf model.urdf.xacro  
```

The resulting urdf file is stored in the top level of model folder, whiles all the CAD produced objects are store in 'meshes' folder. Addresses of the .STL files needed to be changed in following format:

```
<mesh filename="package://meshes/base_link_coll.stl"/>
```

## Tactile sensors  
Originally the model was used for proximity sensing. Therefore, the revolute joints with zero max efforts were used. These joints were changed to fixed joints.  
  
For each of these joint the torque sensing needs to be enabled in the simulation code. Example:  
```
p.enableJointForceTorqueSensor(TheArm,50)
```










