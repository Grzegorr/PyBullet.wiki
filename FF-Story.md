### 1. FF is able to (at least) detect grasp failure, based on full information.  
  
PROOF:  
When fed all the trajectoryies waypoint by waypoint , the network is really good at sorting them into grasp/fail categories (Accuracy = 0.954, Fscore = 0.949)  
[[Single Point Pose Difference(Aggressive)]]  
Constraint: 
This can be done only by detecting failure that already happened, since most entries are no failure or already failed before. Therefore futrher investigation is made.

### 2. Is majority of this information learned from trajectory or from tactile information?  
To test it, the previous experiment was done for either only tactile information and only trajectory information.
Most information is indeed in tactile information - when trained only on trajectory result is (), and on tactile only is ().
[[Single Point Pose Difference(Aggressive)TactileOnly]]  
[[Single Point Pose Difference(Aggressive)TrajectoryOnly]]