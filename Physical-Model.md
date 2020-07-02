## Idea  
The model is designed especially in a way to fit a use in residual physics. Therefore the effort was made, so the single physical value could be used to estimate the stability of the grasp. This approach by its nature needs to be a simplification, but a machine learning part should be able to compute a residual to compensate for theese higher order effects.  
  
Therefore, the system should work by computing a total force magnitude and direction **in palm's frame of reference**, being a sum of inertial force and gravity force. While this force is computed. One obsticle is the need of knowing the mass of the object. Fortunately, we can either work with acceleration, eliminating the need of the knowledge of the mass, or eventually get the mass from joint forces. This model is working in acceleration. Moving to forces is just scalar multiplication by mass.

## Assumtions and simplifications  
The acceleration and orientation of the load is estimated from the orientation and acceleration of the dummy end effector (red sphere, look [[Frankenstein]]). Therefore the model assumes that the payload stays in place until grasp failure, which is another area where the residual can improve the model.  
  
## Polar to Cartesian translation  
The angle convention is shown below:  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/CartesianToSpherical.png)  
Equations Cartesian to Spherical:  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/CartesianToSpherical2.png)  
Equations Spheriacal to Cartesian, **BUT SWAP ANGLES AROUND DUE TO USING PHYSICS CONVENTION**:
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/CartesianToSpherical3.png)  

## Calibration
Calibration is done to find a threshold 

