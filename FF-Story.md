### 1. FF is able to (at least) detect grasp failure, based on full information.  
  
PROOF:  
When fed all the trajectoryies waypoint by waypoint , the network is really good at sorting them into grasp/fail categories (Accuracy = 0.954, Fscore = 0.949)  
[[Single Point Pose Difference(Aggressive)]]  
Constraint: 
This can be done only by detecting failure that already happened, since most entries are no failure or already failed before. Therefore futrher investigation is made.

### 2. Is majority of this information learned from trajectory or from tactile information?  
To test it, the previous experiment was done for either only tactile information and only trajectory information.
Most information is indeed in tactile information - when trained only on trajectory result is (FScore: 0.674 Accuracy: 0.689), and on tactile only is (FScore: 0.954 Accuracy: 0.959).  
[[Single Point Pose Difference(Aggressive)TactileOnly]]  
[[Single Point Pose Difference(Aggressive)TrajectoryOnly]]  
So tactile is used - prediction should use trajectory only, so FF should be bad at prediction.

### 3. Test the FF prediction on a balanced datasets on the current time step. 
It can be done on a balanced dataset of timesteps on which failure happens, and these before a failure. Results(FScore: 0.573 Accuracy: 0.553)  
[[DOWNSAMPLED Single Point Only After Fail(Aggressive)]]  
It is done on downsampled data, but strongly suggests that its not likely to be learned.  
Maybe add upsampled data training?