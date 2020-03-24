## Introduction

We have developed a set of functions to simplify the generation of plots, which are at the heart of making comparisons between the computation results and the experimental data.  The functions are written in Python.  If you are new to Python, do not fear, we will go step by step through the process of creating plots.

### Installing Python

The first thing you will need is a functioning version of Python with Matplotlib.  Therefore, unless you otherwise have a preference, I recommend downloading and installing [Anaconda Python 3.7](https://www.anaconda.com/distribution/).

Once installed you should have a working version of Python 3.7.  Confirm this by opening a [command shell] and typing:
```
$ python3 --version
Python 3.7.4
```

### dataplot(config_filename,**kwargs)

The plotting package is broken up into different levels.  You may use any or all, depending on your comfort level with Python and on what level of flexibility you would like in the final product.  The top level function is called **dataplot()**.  This function reads a configuration file, which we will discuss below, to make a series of plots.

### plot_to_fig(x,y,**kwargs)

This function is a lower level function that uses [Matplotlib Pyplot](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.html) to generate a simple *x,y* plot and then returns the figure handle.  You can then use [plt.show()](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.show.html) to view the figure and/or [plt.save_fig()](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.savefig.html) to save the figure (this is done automatically by dataplot()).

