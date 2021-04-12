Here is a link to the webinar presentation: [Submission of Computational Results](https://github.com/MaCFP/macfp-db/releases/download/macfp-2.0/Submission_of_Computational_Results.pdf)

This page provides instructions for MaCFP participants to submit their computational results.  Following the guidelines below will help the organizers collect and organize data from a broad community in a timely manner.  We appreciate your help in this effort.

IMPORTANT: Please do *not* submit any specially formatted files.  This includes Word documents (.doc), Excel spreadsheets (.xls), or Matlab (.mat) workbooks.

If you plan to submit a pull request, please make sure you start from an up-to-date version of the repository.  Your work likely cannot be merged into the current repo if your repository is out-of-date.

### Model Questionnaire

To help make reasonable comparisons between modeling results, we ask modelers to fill out the [modeling questionnaire](https://github.com/MaCFP/macfp-db/blob/master/Utilities/model_questionnaire.md) for each case they run.  Please also include the requested information in the presentation (discussed below).  This will be helpful is someone views the presentation after the MaCFP workshop.

### Model Summary and Setup Presentation

Please submit a presentation with a summary of your formulation (submodel choices, etc.) and a slide or image that visually describes your mesh setup and boundary conditions.  Please try to keep the presentation to about 10 slides and _do not_ include movies.  Please **do not** include this in your pull request.  Simply email the slide or images to the team leaders for the case.

### File Format

The results should be organized in simple ASCII comma-delimited files (*.csv files) with clear, **unique** header names.  Almost all the results can be presented in simple X (independent variable) Y (dependent variable) plots.

An example is provided [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/Sandia_He_1m_dx10cm_line.csv).

You may have multiple Y columns in a single computational data file.  As discussed below, this can be done using a configuration file that must be submitted along with your results (see [Dataplot Inputs Configuration File](https://github.com/MaCFP/macfp-db/wiki/Submitting-Computational-Results#dataplot-inputs-configuration-file)).

### Dataplot Inputs Configuration File

Since the experimental and computational filenames may not be perfectly aligned, we ask that you create a spreadsheet file to map one to the other.  Create a comma-delimited (.csv) file with one row for each line plot to be made.  An example may be found [here](https://github.com/MaCFP/macfp-db/blob/master/Buoyant_Plumes/Sandia_Helium_Plume/Computational_Results/2021/NIST/NIST_macfp_config.csv).  For multiple lines on the same plot, use the same plot filename (last column in the example configuration file).  Further details are provided in [Plotting Scripts](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts).

### Units

This may seem like a minor issue, but obviously we must plot the results from all groups in the same units.  The units we will use are those given by the `Experimental_Data` files for the given problem.  See, for example, the units spelled out in the [Extinction/UMD_Line_Burner/Experimental_Data](https://github.com/MaCFP/macfp-db/tree/master/Extinction/UMD_Line_Burner/Experimental_Data) readme page.  If there is ambiguity in the units or you otherwise have questions along these lines, please submit an [Issue](https://github.com/MaCFP/macfp-db/issues).

### File Names and Location

* Files will be stored, for a given problem, in `Computational_Results/YEAR/INSTITUTION/`.  If you are working within Git and plan to submit a pull request, please add your **INSTITUTION** as a separate directory under the **YEAR** for the workshop, put all your *.csv files there, and submit a pull request.  If you are submitting files via email, you do not need to consider this step---the team leaders will handle the subdirectory for you.
* Please make sure you tag your files with your institution or group name.  For example, `ugent_casename_1.csv`, etc.  While the subdirectory structure handles the tag, in theory, adding the tag to the files is an added safeguard in case your files get misplaced.  As mentioned above, make sure you add the data file names to your *institute*_config.csv file so that your data can be linked to the correct experimental data file.
* Do not include spaces or special characters in your filenames.  Use an underscore or hyphen to represent a space.
* Do not start your filenames with numbers.
* If you submit multiple grid resolutions for the same case, please be sure to tag the file names with a reference for the grid resolution.

### Line Endings

Line endings are a perennial problem with integrating text files from multiple sources.  Windows adds `^M` to the end of all lines (CRLF), whereas Unix does not.  Our standard for the MaCFP repo will be Unix.  Usually, a smart editor (Notepad++, Sublime Text, etc.) will allow you to set the line endings to Unix.  If you can do this, it would be helpful.  If not, we will deal with it.  Additional notes on handling line endings can be found [here](https://github.com/firemodels/fds/wiki/Git-Notes-Line-Endings).  The command used to handle line endings from the top level of the repository is:
```
for i in $(grep -IURl --color --exclude={"*.pdf","*.png","*.jpg","*.zip","*.ppt*",".DS_Store","*.mat","*.pyc"} --exclude-dir=".git" "^M" .); do echo $i; dos2unix -o $i; done
```

### Checklist

* Slides of model summary and image of mesh and computational domain (email only, no movies)?
* Institution tagged to all data files?
* Files are ASCII comma-delimited, two-column with clear header names?
* Units are the same as Experimental_Data?
* Convert line endings to Unix?
* Created `institute_config.csv`?

You are ready to submit!

### How to Submit Your Results

It is best to submit a pull request with your results and configuration files ready to go and tested via the [MaCFP Python module](https://github.com/MaCFP/macfp-db/blob/master/Utilities/macfp.py).  However, the next best option is to simply email your results to [Randy McDermott](mailto:randy.mcdermott@gmail.com).  For simplicity, please collect your files in a single folder with your INSTITUTE name and ZIP the folder to create a single file called `INSTITUTE.zip`. The team will review your submission and may ask for changes if required before the results are merged into the MaCFP database.
