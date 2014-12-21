# Random Variable Algebra

APPLPy is capable of computing probability distributions for complex stochastic models using simple and intuitive syntax. The random variable class is designed to interact with Python's built-in `+`,`-`,`*`,`/` and `**` operators. When interpreting a series of operations, APPLPy follows the order of operations in the expected manner.

## The + and - operators

### Syntax and Behavior

The `+` and `-` operators are set to perform sums and shifts of random variables. When a random variable is passed on either side of the operator, the `Convolution(X,Y)` command (described below) is called to compute the sum of the two random variables. If a constant is passed one on side of the operator, the random variable will be shifted left or right by the magnitude of the constant. Finally, the `-` operator can be used to compute the negative reflection of the random variable across the y-axis.

### Examples

```python
In [4]: X=ExponentialRV(Rational(1,2))

In [5]: Y=ExponentialRV(Rational(1,3))

In [6]: # Compute the sum of two random variables

In [7]: Z=X+Y

In [8]: Z.display()
continuous pdf
for 0 <= x <= oo
---------------------------
       ______            
      ╱  -x    -x     -x 
     ╱   ───   ───    ───
  3 ╱     2     3      3 
- ╲╱    ℯ    ⋅ℯ    + ℯ   
---------------------------
 

In [9]: # Shift a random variable left

In [10]: Z=X-4

In [11]: Z.display()
continuous pdf
for -4 <= x <= oo
---------------------------
   x    
 - ─ - 2
   2    
ℯ       
────────
   2    
---------------------------
 

In [12]: # Compute the reflection of a random variable

In [13]: Z=-Y

In [14]: Z.display()
continuous pdf
for -oo <= x <= 0
---------------------------
 x
 ─
 3
ℯ 
──
3 
---------------------------
```

## The * and / operators

### Syntax and Behavior

The `*` and `/` operators are set to perform products and scaling of random variables. When a random variable is passed on either side of the operator, the `Product(X,Y)` command (described below) is called to compute the product of the two random variables. If a constant is passed one on side of the operator, the random variable will be scaled by the magnitude of the constant. Additionally, the `**` operator can be used to compute the product of n IID random variables.

### Examples

```python
In [23]: U=UniformRV(Rational(1),Rational(3))

In [24]: U2=UniformRV(Rational(4),Rational(5))

In [25]: # Compute the product of two random variables

In [26]: Z=U*U2

In [27]: Z.display()
continuous pdf
for 4 <= x <= 5
---------------------------
log(x)         
────── - log(2)
  2            
---------------------------
 
 
for 5 <= x <= 12
---------------------------
          log(5)
-log(2) + ──────
            2   
---------------------------
 
 
for 12 <= x <= 15
---------------------------
  log(x)   log(15)
- ────── + ───────
    2         2   
---------------------------
 

In [28]: # Scale a random variable

In [29]: Z=U/4

In [30]: Z.display()
continuous pdf
for 1/4 <= x <= 3/4
---------------------------
2
---------------------------

In [31]: # Compute the product of 3 IID random variables

In [32]: Z=U**3

In [33]: Z.display()
continuous pdf
for 1 <= x <= 3
---------------------------
   2   
log (x)
───────
   16  
---------------------------
 
 
for 3 <= x <= 9
---------------------------
     2                             2   
  log (x)   3⋅log(3)⋅log(x)   3⋅log (3)
- ─────── + ─────────────── - ─────────
     8             8              16   
---------------------------
 
 
for 9 <= x <= 27
---------------------------
   2                             2   
log (x)   3⋅log(3)⋅log(x)   9⋅log (3)
─────── - ─────────────── + ─────────
   16            8              16   
---------------------------

```

## Maximum and Minimum

### Syntax and Behavior

The `Maximum` and `Minimum` procedures compute the distribution of the maximum and minimum of a series of random variables. These procedures can accept a variable number of arguments. For instance, `Maximum(X,Y)` can be entered to compute the maximum of two random variables and `Maximum(W,X,Y,Z)` can be enteredto compute the maximum of four random variables. `MaximumIID(X,n)` and `MinimumIID(X,n)` can be used to compute the maximum or minimum of n IID random variables.

### Examples

```python
In [34]: X=TriangularRV(Rational(2),Rational(4),Rational(6))

In [35]: Y=TriangularRV(Rational(3),Rational(5),Rational(7))

In [36]: Z=TriangularRV(Rational(4),Rational(5),Rational(9))

In [37]: # Compute the maximum of two random variables

In [38]: A=Maximum(X,Y)

In [39]: A.display()
continuous pdf
for 3 <= x <= 4
---------------------------
          ⎛ 2          ⎞             ⎛ 2          ⎞
(2⋅x - 6)⋅⎝x  - 4⋅x + 4⎠   (2⋅x - 4)⋅⎝x  - 6⋅x + 9⎠
──────────────────────── + ────────────────────────
           64                         64           
---------------------------
 
 
for 4 <= x <= 5
---------------------------
             ⎛ 2          ⎞             ⎛ 2            ⎞
  (2⋅x - 12)⋅⎝x  - 6⋅x + 9⎠   (2⋅x - 6)⋅⎝x  - 12⋅x + 28⎠
- ───────────────────────── - ──────────────────────────
              64                          64            
---------------------------
 
 
for 5 <= x <= 6
---------------------------
           ⎛ 2            ⎞              ⎛ 2            ⎞
(2⋅x - 14)⋅⎝x  - 12⋅x + 28⎠   (2⋅x - 12)⋅⎝x  - 14⋅x + 41⎠
─────────────────────────── + ───────────────────────────
             64                            64            
---------------------------
 
 
for 6 <= x <= 7
---------------------------
  x   7
- ─ + ─
  4   4
---------------------------
 

In [40]: # Compute the minimum of three random variables 

In [41]: B=Minimum(X,Y,Z)

In [42]: B.display()
continuous pdf
for 2 <= x <= 3
---------------------------
x   1
─ - ─
4   2
---------------------------
 
 
for 3 <= x <= 4
---------------------------
x   1
─ - ─
4   2
---------------------------
 
 
for 4 <= x <= 5
---------------------------
          ⎛ 4       3       2           ⎞   ⎛ 2           ⎞ ⎛   3       2     
(2⋅x - 8)⋅⎝x  - 10⋅x  + 21⋅x  + 20⋅x - 4⎠   ⎝x  - 8⋅x + 11⎠⋅⎝4⋅x  - 30⋅x  + 42
───────────────────────────────────────── + ──────────────────────────────────
                   320                                         320            

       ⎞
⋅x + 20⎠
────────
        
---------------------------
 
 
for 5 <= x <= 6
---------------------------
             ⎛ 4       3       2           ⎞   ⎛ 2            ⎞ ⎛   3       2 
  (2⋅x - 18)⋅⎝x  - 10⋅x  + 21⋅x  + 20⋅x - 4⎠   ⎝x  - 18⋅x + 81⎠⋅⎝4⋅x  - 30⋅x  
- ────────────────────────────────────────── - ───────────────────────────────
                     1280                                          1280       

           ⎞
+ 42⋅x + 20⎠
────────────
            
---------------------------
 

In [43]: # Compute the maximum of 3 IID random variables

In [44]: C=MaximumIID(X,3)

In [45]: C.display()
continuous pdf
for 2 <= x <= 4
---------------------------
          ⎛ 4      3       2            ⎞   ⎛ 2          ⎞ ⎛   3       2      
(2⋅x - 4)⋅⎝x  - 8⋅x  + 24⋅x  - 32⋅x + 16⎠   ⎝x  - 4⋅x + 4⎠⋅⎝4⋅x  - 24⋅x  + 48⋅
───────────────────────────────────────── + ──────────────────────────────────
                   512                                         512            

      ⎞
x - 32⎠
───────
       
---------------------------
 
 
for 4 <= x <= 6
---------------------------
             ⎛ 4       3        2              ⎞   ⎛ 2            ⎞ ⎛   3     
  (2⋅x - 12)⋅⎝x  - 24⋅x  + 200⋅x  - 672⋅x + 784⎠   ⎝x  - 12⋅x + 28⎠⋅⎝4⋅x  - 72
- ────────────────────────────────────────────── - ───────────────────────────
                       512                                              512   

  2              ⎞
⋅x  + 400⋅x - 672⎠
──────────────────
                  
---------------------------
```
