# Plotting Random Variables

## Plot Dist

PlotDist is called to display a two-dimensional plot of a random variable. The first argument is the random variable to be plotted, and the second argument is an optional argument that defines the limits of the plots. If not limits are given, the supports of the random variable are used as the default. For distributions with infinite supports, the 1st and 99th percentile are used instead. The color arguments takes a string as input and allows the user to specify the color of the plot. Display is a boolean variable that determines whether the plot will be displayed immediately. The default value is `True`, meaning that the plot will be display when the command is executed. If display is set to `False`, the plot will wait to be displayed until prompted by the user.

### Syntax

```python
PlotDist(X,[support],opt=None,color='red',display=True)
```

### Examples:

```python
In [4]: X=TriangularRV(2,4,6)

In [5]: Y=TriangularRV(3,5,7)

In [6]: Z=Mixture([.4,.6],[X,Y])

In [7]: PlotDist(Z)

In [8]: PlotDist(Z,color='green')
```

![Plot Dist Example](https://github.com/MthwRobinson/APPLPy/blob/master/docs/pdf_graph.png)

```python
In [9]: X=ExponentialRV(1/3)

In [10]: Y=ExponentialRV(1/2)

In [11]: xplot=PlotDist(X,color='red',display=False)

In [12]: yplot=PlotDist(Y,color='blue',display=False)

In [13]: PlotDisplay([xplot,yplot])
```

![Multiple Plots](https://github.com/MthwRobinson/APPLPy/blob/master/docs/plot_overlay.png)


