The MaCFP database is organized around specific phenomena or unit problems in fire physics.  Each problem has a directory at the root level of the database.  And each problem is assigned task leaders to gather and present the available target experimental data.  The database structure for a given problem is ultimately the choice of the task leaders.  But below we provide a suggested structure, which we followed in setting up the Extinction benchmarks.

```
.
+---Buoyant_Plumes
+---Extinction
|   +---UMD_Line_Burner
|       +---Computational_Results
|       +---Documentation
|       |   +---LaTeX_Source
|       +---Experimental_Data
|       +---Plots
|       +---Processing_Scripts
+---Gaseous_Pool_Fires
+---Liquid_Pool_Fires
+---Utilities
+---Wall_Fires
```

Under a unit problem we have directories for each experiment.  Let's look at the UMD_Line_Burner experiment.

##### Computational_Results

This is an empty directory that will be used to store submissions for computational results locally.  The processing scripts (discussed below) will have relative paths already set up to look in this directory for computational results.

