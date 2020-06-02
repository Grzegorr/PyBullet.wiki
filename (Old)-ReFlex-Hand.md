# ReFlex Hand  

## Basic Information  
Manufacturer: RightHand Labs  
No of fingers: 3  
Degrees of Freedom: 4 (1 for 2 fingers rotation, 3 for each of fingers)  


  
## Getting the model 

The model was extracted from the package provided by Utah Learning Lab for Manipulation Autonomy, accessible at https://robot-learning.cs.utah.edu/ll4ma_software . The xarco.urdf file was transfered to urdf file by command  
```
rosrun xacro xacro --inorder -o model.urdf model.urdf.xacro
```


The resulting urdf file is stored in the top level of model folder, whiles all the CAD produced objects are store in 'meshes' folder. Addresses of the .STL files needed to be changed in following format:  
```
<mesh filename="package://meshes/base_link_coll.STL"/>
```




