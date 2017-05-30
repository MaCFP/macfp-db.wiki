This page provides instructions for MaCFP participants to submit their computational results.  Following the guidelines below will help the organizers collect and organize data from a broad community in a timely manner.  We appreciate your help in this effort.

IMPORTANT: Please do *not* submit any specially formatted files.  This includes Word documents (.doc), Excel spreadsheets (.xls), or Matlab (.mat) workbooks.

If you plan to submit a pull request, please make sure you start from an up-to-date version of the repository.  Your work likely cannot be merged into the current repo if your repository is out-of-date.

### Model Questionnaire

Please fill out the [model questionnaire](https://github.com/MaCFP/macfp-db/blob/master/Utilities/model_questionnaire.md) and submit along with your computational results.  Paste the raw Markdown file into a plain text editor (e.g., TextEdit, Notepad, [Sublime](https://www.sublimetext.com/), [Notepad++](https://notepad-plus-plus.org/)) and save the file to `README.md` and submit along with your simulation results.

To see the raw Markdown file, click the "Raw" button at the upper-right of the questionnaire.  Cut and paste the contents of this file to your plain text editor, fill out the form, and save it to be submitted with your computational results.

An example, courtesy of Georgios Maragkos at Ghent University, may be found [here](https://github.com/MaCFP/macfp-db/blob/master/Gaseous_Pool_Fires/Sandia_Flames/Computational_Results/2017/UGent/README.md).

### Model Setup Visual Image

Please also submit one slide or image that visually describes your mesh setup and boundary conditions.  Please **do not** include this in your pull request.  Simply email the slide or images to the team leaders for the case.

### File Format

The results should be organized in simple ASCII comma-delimited files (*.csv files) with clear header names.  Almost all the results can be presented in simple X (independent variable) Y (dependent variable) plots.  Please submit computational results for each X Y line plot in a *separate file*.  If you have questions about how to do this, please follow the instructions for generating a [simple line plot in Matlab](https://www.mathworks.com/help/matlab/ref/plot.html).

Examples of these simple files are provided [here](https://github.com/MaCFP/macfp-db/tree/master/Extinction/UMD_Line_Burner/Computational_Results/Example/).

The reason we ask for separate files for each line is that routines which process spreadsheet files must handle blank cells if the columns are different lengths.  This is possible to do, but often requires special handling of the files.  It is easier to simply assume the files are all independent X Y lines.

Exceptions: It is now possible to add multiple Y columns to a single computational data file.  As discussed below, this can be done using a configuration file that must be submitted along with your results (see Dataplot Inputs).

### Dataplot Inputs

Since the experimental and computational filenames may not be perfectly aligned, we ask that you create a spreadsheet file to map one to the other.  Create a comma-delimited (.csv) file with the following headings:

|Exp_Filename|Exp_x_Col_Name|Exp_y_Col_Name|Cmp_Filename|Cmp_x_Col_Name|Cmp_y_Col_Name|Plot_Style|
|------------|--------------|--------------|------------|--------------|--------------|----------|

Save this to *institute*_dataplot_inputs.csv and include it with your .zip file.  An example may be found [here](https://github.com/MaCFP/macfp-db/blob/master/Gaseous_Pool_Fires/Sandia_Flames/Computational_Results/2017/UGent/UGent_dataplot_inputs.csv). It is fine if the Exp and Cmp column names are identical, but if not then this file allows some flexibility.

### Units

This may seem like a minor issue, but obviously we must plot the results from all groups in the same units.  The units we will use are those given by the `Experimental_Data` files for the given problem.  See, for example, the units spelled out in the [Extinction/UMD_Line_Burner/Experimental_Data](https://github.com/MaCFP/macfp-db/tree/master/Extinction/UMD_Line_Burner/Experimental_Data) readme page.  If there is ambiguity in the units or you otherwise have questions along these lines, please submit an [Issue](https://github.com/MaCFP/macfp-db/issues).

### File Names and Location

* Files will be stored, for a given problem, in `Computational_Results/YEAR/INSTITUTION/`.  If you are working within Git and plan to submit a pull request, please add your **INSTITUTION** as a separate directory under the **YEAR** for the workshop, put all your *.csv files there, and submit a pull request.  If you are submitting files via email, you do not need to consider this step---the team leaders will handle the subdirectory for you.
* Please make sure you tag your files with your institution or group name.  For example, `ugent_casename_1.csv`, etc.  While the subdirectory structure handles the tag, in theory, adding the tag to the files is an added safeguard in case your files get misplaced.  As mentioned above, make sure you add the data file names to your *institute*_dataplot_inputs.csv file so that your data can be linked to the correct experimental data file.
* Do not include spaces or special characters in your filenames.  Use an underscore or hyphen to represent a space.
* Do not start your filenames with numbers.
* If you submit multiple grid resolutions for the same case, please be sure to tag the file names with a reference for the grid resolution.

### Checklist

* Model Questionnaire completed and renamed to `README.md`?
* Slide or image of mesh and computational domain (email only)?
* Institution tagged to all data files?
* Files are ASCII comma-delimited, two-column with clear header names?
* Units are the same as Experimental_Data?
* Created `institute_dataplot_inputs.csv`?

You are ready to submit!

### How to Submit Your Results

For the time being it is best to simply email your results to the team responsible for that set of unit problems.  For simplicity, please collect your files in a single folder with your INSTITUTE name and ZIP the folder to create a single file called `INSTITUTE.zip` and email this file to both team leaders.  Team leaders and emails are listed below.  The team will review your submission and may ask for changes if required before the results are merged into the MaCFP database.

* Buoyant Plumes
  * Alex Brown <[albrown@sandia.gov](albrown@sandia.gov)>
  * Michael Gollner <[mgollner@umd.edu](mgollner@umd.edu)>

* Extinction
  * Andre Marshall <[awmarsh@umd.edu](awmarsh@umd.edu)>
  * Randy McDermott <[randall.mcdermott@nist.gov](randall.mcdermott@nist.gov)>

* Gaseous Pool Fires
  * John Hewson <[jchewso@sandia.gov](jchewso@sandia.gov)>
  * Bart Merci <[bart.merci@ugent.be](bart.merci@ugent.be)>

* Liquid Pool Fires
  * Beth Weckman <[beth.weckman@uwaterloo.ca](beth.weckman@uwaterloo.ca)>
  * Arnaud Trouv&#233; <[atrouve@umd.edu](atrouve@umd.edu)>

* Wall Fires
  * Jose Torero <[j.torero@uq.edu.au](j.torero@uq.edu.au)>
  * Yi Wang <[yi.wang@fmglobal.com](yi.wang@fmglobal.com)>


