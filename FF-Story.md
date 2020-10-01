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
[[UPSAMPLED Single Point Only After Fail(Aggressive)]]  
The results are (FScore: 0.582 Accuracy: 0.627), so the larger data made by upsampling hardly helped. So FF is quite bad at predicting a failure.

### 4. Now it is time to try predict in future,  
 the only thing it could be done with FF network is by extending the input for more trajectory information or by shifting the tactile information.  

Results T-1:  
TP: 3160  
FP: 1726  
TN: 3978  
FN: 2544  
FScore: 0.5967894239848914  
Accuracy: 0.6257012622720898  

Results T-2:  
TP: 2972  
FP: 1857  
TN: 3533  
FN: 2417  
FScore: 0.5817185359170092  
Accuracy: 0.6034882642174598 

Results T-3:  
TP: 2843  
FP: 1834  
TN: 3247  
FN: 2237  
FScore: 0.5827610945987496  
Accuracy: 0.5993504576321228  

Results T-4:  
TP: 2752  
FP: 1750  
TN: 3028  
FN: 2026  
FScore: 0.593103448275862  
Accuracy: 0.6048555881121809 

Results T-5:  
TP: 2691  
FP: 1750  
TN: 2734  
FN: 1793  
FScore: 0.6030252100840336  
Accuracy: 0.60492863514719  











