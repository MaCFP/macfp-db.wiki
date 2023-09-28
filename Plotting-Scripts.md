## Introduction

A set of functions has been developed to simplify the generation of plots, which are at the heart of making comparisons between the computation results and the experimental data.  The functions are written in Python (developed in Python 3.7).  If you are new to Python, do not fear, we will go step by step through the process of creating plots.

## Installing Python

The first thing you will need is a functioning version of Python with Matplotlib.  Therefore, unless you otherwise have a preference, I recommend downloading and installing [Anaconda Python 3](https://www.anaconda.com/distribution/).

Once installed you should have a working version of Python.  Confirm this by opening a [command shell](https://github.com/MaCFP/macfp-db/wiki/Command-Shell) and typing:
```
$ python3 --version
Python 3.7.4
```
Note that you may need to add or modify the path in your startup script (Linux, macOS).  Usually, Anaconda does this for you, but if there happens to be a conflict you may need to add `PATH=/Users/<username>/opt/anaconda3/bin:$PATH`.

## Running Python Scripts

There are two easy ways to launch the plotting scripts that I will describe here (there is a third via interactive mode that I will not go into).  The first method is simply to invoke Python from the shell command line as follows.  First, `cd` to the directory where the script lives.  This should be where your computational results are stored.  Then simply type `python3` followed by the name of your plotting script.  We will use `macfp-db/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/` as an example.
```
$ cd <path to macfp-db>/macfp-db/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/
$ python3 NIST_plot_results.py
```
We will go into more detail about writing the plotting script later.  The script will call a function that reads your configuration file and then generates the plots and saves them in the `Plots` directory for the case.

The other option, which I use most of the time, is to run an IPython interactive shell.  To do this, simply type `ipython` at the command line.
```
$ipython
Python 3.7.4 (default, Aug 13 2019, 15:17:50) 
Type 'copyright', 'credits' or 'license' for more information
IPython 7.8.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]:
```
This is very similar to the interactive mode of Python or Matlab, but I find running the scripts to be more intuitive from IPython.  To run the plotting script, again, `cd` to the working directory, then type `run` and the name of the script.
```
In [2]: cd <path to macfp-db>/macfp-db/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST

In [3]: run NIST_plot_results.py                                                     

In [4]:  
```

## Plot Utilities

_Note: You need not use the Python plotting utilities to submit computational results to MaCFP.  It is sufficient to submit the results in a **comma-delimited (*.csv) ACII text file** together with a [**configuration file**](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#configuration-file-parameters) (discussed below) listing the plots to be made (email them to [Randy McDermott](mailto:randy.mcdermott@gmail.com)).  The main purpose behind using the plotting scripts is to test to make sure the results and configuration files are free from errors._

The plotting package is broken up into different levels.  You may use any or all, depending on your comfort level with Python and on what level of flexibility you would like in the final product.

The top level function is called [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs).  This function reads a configuration file, which we will discuss below, to make a series of plots.  An example [configuration file](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#configuration-file-parameters) is given [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/NIST_macfp_config.csv).  Generally, a user will write their own Python script to call [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs).  A simple example wrapper script is provided [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/NIST_plot_results.py).  This script uses [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs) to read the [configuration file](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#configuration-file-parameters).  Then, [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs) uses the low-level function [plot_to_fig](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#plot_to_figx_datay_datakwargs) to plot both the experimental data and computational results, as specified in the [configuration file](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#configuration-file-parameters).

```
wrapper script (for example, plot_results.py)
   |
   |---> loads macfp, matplotlib modules
   |---> sets directory structure
   |---> calls macfp.dataplot
                  |
                  |---> reads configuration file
                  |---> calls plot_to_fig for experimental data
                  |---> calls plot_to_fig for computational results
                  |---> prints figure to a file
```

### Limitations

* The [macfp.plot_to_fig](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#plot_to_figx_datay_datakwargs) utility, at present, only works for linear plots (log plots will be added shortly).

* The general philosophy in setting up the scripts is that you will be comparing computational results against experimental data.  Thus, each line of a the configuration file is set to plot Exp vs. Cmp.  If you wish to include more than one set of experimental data on a given plot, this is possible, but you need to treat the extra sets of data like computational results. That is, pick one data set to be Exp for all the lines of the configuration file (for that particular plot), then extra datasets can be added and customized as Cmp results.  There is an example of this in [NIST_Pool_Fires](https://github.com/MaCFP/macfp-db/tree/master/Liquid_Pool_Fires/NIST_Pool_Fires/Scripts) for _Methanol_30_cm_HF_radial2.pdf_, which plots both the Klassen 1994 and Kim 2019 data on a single plot.

* Note that the directories _expdir_, _cmpdir_, _pltdir_ may be omitted and the paths included in the filenames _Exp_Filename_ and _Cmp_Filename_. This will be necessary, for example, when we want to make comparisons between various results or experimental data series.

* Please _do not_ use commas, `,`,  or quotation marks, `"` or `'`,  for header labels or values in the configuration file.  Given that we are reading a "comma delimited" spreadsheet file, this simplifies parsing of the file.

### macfp.dataplot(config_filename,**kwargs)

| Parameter          | Type  | Description |
| ------------------ | ----- | ----------- |
| _config_filename_  | String | (**required**) comma-delimited ASCII text file with plot parameters; each row represents a separate line plot (x,y), see [Configuration File Parameters](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#configuration-file-parameters); to include more than one line on a single plot, on consecutive rows give the same **Plot_Filename**. |

| Keyword Arguments  | Type  | Description |
| ------------------ | ----- | ----------- |
| _institute_  | String | (optional) [`None`] If present, this string is printed at the top-left of the plot axes |
| _revision_   | String | (optional) [`None`] If present, this string is printed at the top-right of the plot axes |
| _configdir_  | String | (optional) [current directory] Configuration file directory |
| _expdir_     | String | (optional) [current directory] Experimental data directory |
| _cmpdir_     | String | (optional) [current directory] Computational results directory |
| _pltdir_     | String | (optional) [current directory] Plots directory, created if does not exist |
| _close_figs_ | Boolean | (optional) [`False`] Set to `True` will close _all_ open figures after each plot is made.  This can be used to suppress the warning that Python gives for having more than 20 figures open at one time. |
| _verbose_    | Boolean | (optional) [`False`] Set to `True` to print current **Plot_Filename** while processing. |
| _plot_range_  | Range | (optional) [`range(10000)`] A Python [range](https://docs.python.org/3.3/library/stdtypes.html?highlight=range#range) type that can be used to slice the dataframe imported by dataplot for a specific range of rows.  The _start_ and _stop_ for `plot_range` should match the rows in your `*.csv` file, where the header is assumed to be row 1. This is not "Pythonic" but it is much clearer (IMHO) when trying to link dataplot with the configuration file (more of a Matlab philosophy).  Example: `plot_range=range(20,30)`.  Note that `plot_range` is much faster than `plot_list` (next) because it does not have to first read and do string comparisons for the whole configuration file. |
| _plot_list_  | List of Strings | (optional) [`'all'`] A list of **Plot_Filename**'s. Use this to process individual rows of the configuration file. Example: `plot_list=['plot1.pdf','plot2.pdf']` |

Example:
```
macfp.dataplot(config_filename='NIST_macfp_config.csv',
               institute='NIST test',
               revision='MaCFP-3, Tsukuba, 2023',
               expdir='../../../Experimental_Data/',
               pltdir='./Plots/')
```

### Configuration File Parameters

Here we give a description of each of the column headings of the configuration file.  These headings set the keyword arguments (**kwargs) for [plot_to_fig](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#plot_to_figx_datay_datakwargs) called by [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs) for both the experimental data and computational results.  An example configuration file may be found [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/NIST_macfp_config.csv).

Note: some column headers are **required**, while others will take on default values if left out of the configuration file.  Err on the side of being explicit if you want to control the parameters of the plots.

Note: quotes are not needed for strings (including filenames) within the configuration file.  For example, a data label will be given as `Exp`, instead of `"Exp"` or `'Exp'`.  Again, please reference the example [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/NIST_macfp_config.csv) if there is any confusion.

Note: you may **comment** out a line of the configuration file using a hashtag `#`.

| Column heading | Description |
| -------------- | ----------- |
| Exp_Filename   | (**required**) Filename of the ASCII *.csv file for the experimental data (excluding path, if **expdir** is used as a kwarg in dataplot, which is recommended to better organize the config file.) |
| Exp_Header_Row | (optional) [`1`] Integer value of the row used for column headers in the experimental data file.  This may vary (usually 1 or 2) depending on the convention used for placement of units. |
| Exp_Data_Row | (optional) [`Exp_Header_Row+1`] Integer value of the row used for start of experimental data values. |
| Exp_x_Col_Name | (**required**) Column header for experimental independent data (x axis). |
| Exp_y_Col_Name | (**required**) Column header for experimental dependent data (y axis). |
| Exp_y_Error_Col_Name | (optional) [`None`] Column header for experimental data vertical (y axis) uncertainty bands |
| Exp_Data_Markevery | (optional) [`1`] If greater than 1, skip data to make plots more legible. |
| Exp_Error_Absolute | (optional) [`0.`] Absolute data uncertainty range, drawn as transparent band; may be combined with Exp_Error_Relative. `Error_Bound = y_data*(1+/-Exp_Error_Relative)+/-Exp_Error_Absolute`. |
| Exp_Error_Relative | (optional) [`0.`] Relative data uncertainty range, drawn as transparent band; may be combined with Exp_Error_Absolute. `Error_Bound = y_data*(1+/-Exp_Error_Relative)+/-Exp_Error_Absolute`. |
| Exp_Data_Label | (optional) [`Exp`] Label used in legend for experimental data (quotes not needed for strings). |
| Exp_Marker_Style | (optional) [`o`] Experimental data [marker style](https://matplotlib.org/3.3.3/api/markers_api.html#module-matplotlib.markers). Examples: [leave blank], `None`, `o`, `^`, `.`, `+`, `*`, etc.  Note: If you add the Exp_Marker_Style column to your configuration file, then the default will change to whatever you put in that column; a blank will be treated as `None`. |
| Exp_Marker_Edge_Color | (optional) [`black`] Experimental data marker edge color; thickness of edge controlled by Exp_Line_Width below. Examples: `black`, `red`, `blue`, `green` |
| Exp_Marker_Fill_Color | (optional) [`black`] Experimental data marker fill color. Examples: `black`, `red`, `blue`, `green` |
| Exp_Marker_Size | (optional) [`6`] Experimental data marker size. Examples: `0`, `1`, ..., `10` |
| Exp_Line_Style | (optional) [`None`] Experimental data line style. Examples: [leave blank], `None`, `-`, `--`, `-.`, `:` |
| Exp_Line_Color | (optional) [`None`] Experimental data line color. Examples: `black`, `red`, `blue`, `green` |
| Exp_Line_Width | (optional) [`1`] Experimental data line width; also controls marker edge thickness. Examples: `0`, `1`, ..., `10`|
| Cmp_Filename   | (**required**) Filename of the ASCII *.csv file for the computational results |
| Cmp_Header_Row | (optional) [`1`] Integer value of the row used for column headers in the computational results file.  This may vary (usually 1 or 2) depending on the convention used for placement of units. |
| Cmp_Data_Row | (optional) [`Cmp_Header_Row+1`] Integer value of the row used for start of computational results values. |
| Cmp_x_Col_Name | (**required**) Column header for computational independent data (x axis). |
| Cmp_y_Col_Name | (**required**) Column header for computational dependent data (y axis). |
| Cmp_Data_Markevery | (optional) [`1`] If greater than 1, skip data to make plots more legible. |
| Cmp_Data_Label | (optional) [`Cmp`] Label used in legend for computational data (quotes not needed for strings). |
| Cmp_Marker_Style | (optional) [`None`] Computational data [marker style](https://matplotlib.org/3.3.3/api/markers_api.html#module-matplotlib.markers). Examples: [leave blank], `None`, `o`, `^`, `.`, `+`, `*`, etc. |
| Cmp_Marker_Edge_Color | (optional) [`None`] Computational data marker edge color; thickness of edge controlled by Cmp_Line_Width below. Examples: `black`, `red`, `blue`, `green` |
| Cmp_Marker_Fill_Color | (optional) [`None`] Computational data fill marker color. Examples: `black`, `red`, `blue`, `green` |
| Cmp_Marker_Size | (optional) [`0`] Computational data marker size. Examples: `0`, `1`, ..., `10` |
| Cmp_Line_Style | (optional) [`-`] Computational data line style. Examples: [leave blank], `None`, `-`, `--`, `-.`, `:` |
| Cmp_Line_Color | (optional) [`black`] Computational data line color. Examples: `black`, `red`, `blue`, `green` |
| Cmp_Line_Width | (optional) [`1`] Computational data line width; also controls marker edge thickness. Examples: `0`, `1`, ..., `10` |
| Plot_Title | (optional) [` `] Title of the plot, upper-left corner |
| Plot_Subtitle | (optional) [` `] Subtitle of the plot, below title |
| Plot_x_Label | (optional) [`x`] x axis label |
| Plot_y_Label | (optional) [`y`] y axis label |
| Plot_x_Min | (optional) [min(x_data)-5%] Minimum value on x axis |
| Plot_x_Max | (optional) [max(x_data)+5%] Maximum value on x axis |
| Plot_x_Tick | (optional) Tick mark spacing on x axis |
| Plot_x_Nticks | (optional) Number of ticks on x axis (instead of **Plot_x_Tick**) |
| Plot_y_Min | (optional) [min(y_data)-5%] Minimum value on y axis |
| Plot_y_Max | (optional) [max(y_data)+5%] Maximum value on y axis |
| Plot_y_Tick | (optional) Tick mark spacing on y axis |
| Plot_y_Nticks | (optional) Number of ticks on y axis (instead of **Plot_y_Tick**) |
| Plot_Left_Adjust | (optional) Float between 0. and 0.95 used to adjust left side of plot if y axis or tick labels are cutoff; suggest about 0.15, if needed |
| Plot_Bottom_Adjust | (optional) Float between 0. and 0.95 used to adjust bottom side of plot if x axis or tick labels are cutoff; suggest about 0.15, if needed |
| Plot_Right_Adjust | (optional) Float between 0. and 0.95 used to adjust right side of plot if when needed for `outside` legend; suggest about 0.68, if needed |
| Plot_Top_Adjust | (optional) Float between 0. and 0.95 used to adjust top side of plot if when needed |
| Plot_Figure_Width | (optional) [`8`] Usually only needed for **Plot_Legend_Location** `outside`; suggest 12 if needed |
| Plot_Figure_Height | (optional) [`6`] |
| Plot_Flip_Axis | (optional) boolean: `True` or [`False`]; set to `True` to transpose x and y axes data and labels |
| Plot_Show_Legend | (optional) boolean: [`True`] or `False` |
| Plot_Legend_Location | (optional) [`best`] See [matplotlib.pyplot.legend](https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.pyplot.legend.html).  Examples: `best`, `upper right`, `upper left`, `lower right`, `lower left`, `right`, `center left`, `center right`, `lower center`, `upper center`, `center`,`outside`. Note: when using `outside` see **Plot_Right_Adjust** and **Plot_Figure_Width** |
| Plot_Filename | (**required**) Plot filename (excluding path, if **pltdir** is used as a kwarg in dataplot, which is recommended to better organize the config file); equivalent to _fname_ in [matplotlib.pyplot.savefig](https://matplotlib.org/3.3.3/api/_as_gen/matplotlib.pyplot.savefig.html); include filename extension. Examples: `myplot.pdf`, `myplot.png` |

### plot_to_fig(x_data,y_data,**kwargs)

This function is a lower level function that uses [Matplotlib Pyplot](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.html) to generate a simple *x,y* plot and then returns the figure handle.  You can then use [plt.show()](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.show.html) to view the figure and/or [plt.save_fig()](https://matplotlib.org/api/_as_gen/matplotlib.pyplot.savefig.html) to save the figure (this is done automatically by [dataplot](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts#macfpdataplotconfig_filenamekwargs)).

| Parameter          | Type    | Description |
| ------------------ | ------- | ----------- |
| _x_data_           | Numeric | (required) x data read from csv file using [pandas.read_csv()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html) |
| _y_data_           | Numeric | (required) y data (same size as x data) read from csv file |

| Keyword Arguments  | Type  | Description |
| ------------------ | ----- | ----------- |
| _data_markevery_   | Integer | (optional) [`1`] Skip this number of points when plotting.  |
| _data_label_       | String  | (optional) [`None`] Label for data in legend. |
| _y_error_absolute_ | Numeric | (optional) [`0.`] Absolute error |
| _y_error_relative_ | Numeric | (optional) [`0.`] Relative error, may be used in place of absolute error |
| _y_error_vector_ | Numeric | (optional) [`0.`] y data error, must be same size as _y_data_ |
| _x_label_       | String  | (optional) [`None`] Label for x axis  |
| _y_label_       | String  | (optional) [`None`] Label for y axis |
| _marker_style_       | String  | (optional) [`None`] Examples: `o`, `*`, `+`, `>`, `<`, `^`, `v`, `.`, `s` (square), [etc.](https://matplotlib.org/3.3.3/api/markers_api.html#module-matplotlib.markers)  |
| _marker_edge_color_       | String  | (optional) [`black`] Examples: `black`, `red`, `blue`, `green`  |
| _marker_fill_color_       | String  | (optional) [`None`] Examples: `black`, `red`, `blue`, `green`  |
| _marker_size_       | Integer  | (optional) [`6`] `0`, `1`, etc.  |
| _line_style_       | String  | (optional) [`None`] Examples: `-`, `--`, `-.`, `:`  |
| _line_color_       | String  | (optional) [`None`] Examples: `black`, `red`, `blue`, `green`  |
| _line_width_       | Integer | (optional) [`1`] `0`, `1`, etc. |
| _x_min_       | Numeric  | (optional) [`None`] Minimum value on x axis |
| _x_max_       | Numeric  | (optional) [`None`] Maximum value on x axis |
| _n_xticks_       | Integer  | (optional) [`None`] Number of ticks on x axis |
| _y_min_       | Numeric  | (optional) [`None`] Minimum value on y axis |
| _y_max_       | Numeric  | (optional) [`None`] Maximum value on y axis |
| _n_yticks_       | Integer  | (optional) [`None`] Number of ticks on y axis |
| _show_legend_       | String  | (optional) [`None`] boolean: True or [False] |
| _legend_location_       | String  | (optional) [`None`] Examples: `best`, `upper right`, `upper left`,`outside` (only outside right available; see _figure_right_adjust_; apply to all calls to _plot_to_fig_ with the same figure handle) |
| _legend_framealpha_       | Numeric  | (optional) [`0.8`] Alpha (opposite of transparency) of legend background. Change to 1.0 for no transpency. |
| _ticklabel_fontsize_       | Integer  | (optional) [`16`], `24`, etc. |
| _axeslabel_fontsize_       | Integer  | (optional) [`18`], `24`, etc. |
| _title_fontsize_       | Integer  | (optional) [`18`], `24`, etc. |
| _subtitle_fontsize_       | Integer  | (optional) [`16`], `24`, etc. |
| _legend_fontsize_       | Integer  | (optional) [`16`], `24`, etc. |
| _plot_title_       | String  | (optional) [`None`] Plot title upper left |
| _plot_subtitle_       | String  | (optional) [`None`] Plot subtitle below title |
| _institute_label_       | String  | (optional) [`None`] Stamp upper left above axes |
| _figure_size_       | Numeric Tuple  | (optional) [`(8,6)`] (Width, Height) in inches |
| _figure_handle_       | Integer  | (optional) plot to a specific figure |
| _figure_left_adjust_  | Numeric  | (optional) 0<x<0.95; use to adjust left if y axis or tick labels are cut off |
| _figure_bottom_adjust_ | Numeric  | (optional) 0<x<0.95; use to adjust bottom if x axis or tick labels are cut off |
| _figure_right_adjust_  | Numeric  | (optional) 0<x<0.95; use to adjust right with using `legend_location='outside'` |
| _figure_top_adjust_   | Numeric  | (optional) 0<x<0.95; use to adjust top |






