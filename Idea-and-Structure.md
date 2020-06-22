## Idea  
  
  
## Structure  
Simulation runs for 24000 steps, some values are saved each steps, some every 24 steps(10Hz).
Saved values:  
Payload Orientation(each step) - to be used to compute force on fingers from a simple physical model.  
Payload Velocity(each step) - to be used to compute acceleration of payload at each step.  
Payload acceleration(each step) - source of inertial force  
Tactile information(every 24 steps) - information about normal force coming from 27 tactile sensors(9 each finger)  


