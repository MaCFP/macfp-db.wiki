## Guidelines for experimental data files

The MaCFP repository stores both experimental data and computational results.  There are many files to be processed and compared.  In order to make the processing scripts as simple as possible, we ask that experimentalists follow some rules for submitting data.

1. Submit all data is ASCII comma-delimited column format (.csv files).

2. Do put spaces in the filenames.  Use underscore `_` or hyphen `-`.

3. Include a README.md (Markdown format) to briefly describe the files in a given directory.  This file will be automatically interpreted by GitHub as Markdown text and serve as a website for your data.

4. Use unique header names.  For example, the following may seem well organized in an Excel spreadsheet, but it is problematic for script processing.  Please do *not* do this:

   |          |  T (K)|  T(K) | T(K)  |  T(K) |
   |:--------:|:-----:|:-----:|:-----:|:-----:|
   | ht (m)   |  1D   |   2D  |  1D   |   2D  |
   | X O2     |  0.15 |  0.15 |  0.21 |  0.21 |
   | Time (s) |       |       |       |       |
   |   0      | 300   | 300   | 300   |  300  |
   |   1      | 310   | 320   | 330   |  350  |

   Instead, do this:

   |     s    |   K    |  K     |  K     |   K    |
   |:--------:|:------:|:------:|:------:|:------:|
   | Time     | 1D_p15 | 2D_p15 | 1D_p21 | 2D_p21 |
   |   0      | 300    | 300    | 300    |  300   |
   |   1      | 310    | 320    | 330    |  350   |

   It is fine for units to have their own row, but other information needs to be compressed into a single unique header name. The file should be labeled to identify the data, "temperature" in this case.  It is also fine to break the data up into multiple files, so long as the column headers are unique in each file.

5. Be reasonable with the precision of the data that you submit.  If the data are time series, for example, what frequency do you need?  Minimize as much as possible without compromising the utility of the data.