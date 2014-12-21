# Queue

The `Queue` procedure computes the total sojourn time distribution for the nth customer in an M/M/s queue, given that k customers are in the system at time 0. At a minimum, the procedure requires the user to specify X, the distribution of the time between arrivals, Y, the service time distribution and n, the total number of customers in the system. Both the interarrival and service time distributions must be exponential. Optional parameters include k, the number of customers initially in the queue and s, the number of parallel servers. If left unspecified, k will default to 0 and s will default to 1.

### Syntax

```python
Queue(X,Y,n,k=0,s=1)
```

### Examples:

```python
In [5]: X=ExponentialRV(Rational(1,3))

In [6]: Y=ExponentialRV(Rational(1,2))

In [7]: Q=Queue(X,Y,n=5,k=2,s=2)

In [8]: Q.display()
continuous pdf
for 0 <= x <= oo
---------------------------
                                                                              
                                     -x                                       
                              _____  ───                                      
                             ╱  -x    2                      ⎛   2          ⎞ 
0.037434814453125⋅(-x - 2)⋅╲╱  ℯ   ⋅ℯ    + 0.006339111328125⋅⎝- x  - 4⋅x - 8⎠⋅
                                                                              

                                                                              
          -x                                                      -x          
   _____  ───                                              _____  ───   ⎛   4 
  ╱  -x    2                  ⎛   3      2            ⎞   ╱  -x    2    ⎝- x  
╲╱  ℯ   ⋅ℯ    + 0.00068359375⋅⎝- x  - 6⋅x  - 24⋅x - 48⎠⋅╲╱  ℯ   ⋅ℯ    + ──────
                                                                              

                                        -x                                    
                                 _____  ───                               -x  
     3       2              ⎞   ╱  -x    2                         _____  ─── 
- 8⋅x  - 48⋅x  - 192⋅x - 384⎠⋅╲╱  ℯ   ⋅ℯ                          ╱  -x    2  
─────────────────────────────────────────── - 0.111326550292969⋅╲╱  ℯ   ⋅ℯ    
                24576                                                         

                        
                     -x 
                     ───
                      2 
+ 0.702087713623047⋅ℯ   
                        
---------------------------
```