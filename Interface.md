This is a class which is build to display current forces measured by tactile sensing. It does not work automatically, the window needs to be updated. The window is updated by undrawing and drawaing the objects again, so it takes non zero time and should not be run more than at 20 Hz. It is recommended to run it at 10 Hz, since then the update time can be neglected.  
![](https://github.com/Grzegorr/PyBullet/blob/master/wiki_pics/InterfaceExample.png)

## Updating window
Updating can be done by using **updateWindow(...)** method. The inputs are exactly as these coming from the method reading sensors from grasping package, therefore it is recommended to use them together. Example use:  
```
G = Grasp(p,TheArm)
I = Interface.Interface()

#Run the simulation
for i in range (0,200000):
    if i % 20 == 0:
        proximal1, proximal2, proximal3, distal1, distal2, distal3 = G.readTactile()
        I.updateWindow(proximal1, proximal2, proximal3, distal1, distal2, distal3)
```
  