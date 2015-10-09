The MaCFP database is organized around specific phenomena or unit problems in fire physics.  Each problem has a directory at the root level of the database.  And each problem is assigned task leaders to gather and present the available target experimental data.  The database structure for a given problem is ultimately the choice of the task leaders.  But below we provide a suggested structure, which we followed in setting up the Extinction benchmarks.

Unit Problem (root level directory)
   |
   --- Experiment 1
   |      |
   |      --- Computational_Results (empty directory to store submitted computations)
   |      |
   |      --- Documentation (sketches and description of the experiment, everything a modeler needs)
   |      |
   |      --- Experimental_Data (comma-delimited, ascii text files, columns with clear headers)
   |      |
   |      --- Plots (empty directory to hold plots of data)
   |      |
   |      --- Processing_Scripts (Matlab or Python scripts to read and plot exp data and results)
   |
   --- Experiment 2
   |      |
   etc.   --- etc.

