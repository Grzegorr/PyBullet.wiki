### 1. FF is able to detect grasp failure, based on primary tactile information.  
  
PROOF:  
When fed all the trajectoryies waypoint by waypoint , the network is really good at sorting them into grasp/fail categories (Accuracy = 0.954, Fscore = 0.949)  
[[Single Point Pose Difference(Aggressive)]]  
Constraint: 
This can be done only by detecting failure that already happened, since most entries are no failure or already failed before. Therefore futrher investigation is made.