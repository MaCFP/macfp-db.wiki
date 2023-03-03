## Guidelines for Participation in the Third Workshop Organized by the MaCFP Working Group – 21 October 2023, Tsukuba, Japan

### Introduction

The general objective of the “IAFSS Working Group on Measurement and Computation of Fire Phenomena” (abbreviated as the “MaCFP Working Group”) is to establish a structured effort in the fire research community to make significant and systematic progress in fire modeling, based on a fundamental understanding of fire phenomena. This is to be achieved as a joint effort between experimentalists and modelers, identifying key research topics of interest as well as knowledge gaps, and thereby establishing a common framework for fire modeling research. The MaCFP Working Group is intended as an open, community-wide, international collaboration between fire scientists. It is also intended to be a regular series of workshops. The first MaCFP workshop was held on June 10-11, 2017, as a pre-event to the 12th IAFSS Symposium in Lund, Sweden. The second MaCFP workshop was held on April 22-23, 2021, as a pre-event to the 13th IAFSS Symposium. Details on the content and outcomes of the first and second MaCFP workshops (called MaCFP- 1 and MaCFP-2) can be found on the [MaCFP website](https://iafss.org/macfp/) and [MaCFP repository](https://github.com/MaCFP).

### Third MaCFP Workshop ("MaCFP-3")

MaCFP-3 will take place on October 22, 2023, as an (in-person) pre-event to the [14th IAFSS Symposium](https://iafss2023.com) in Tsukuba, Japan. The workshop will feature activities organized by the Gas Phase Phenomena subgroup, the Condensed Phase Phenomena subgroup, as well as the recently created Radiative Heat Transfer Phenomena subgroup. We focus here on activities of the Gas Phase and Condensed Phase Phenomena subgroups.

As previously announced, the third MaCFP workshop will feature comparisons of experimental data and computational results obtained in separate, decoupled, condensed-phase and gas-phase fire configurations as well as in fully coupled cases corresponding to flame spread over a combustible solid. The Gas Phase and Condensed Phase Phenomena subgroups are planning to hold discussions corresponding to the following target experiments:

* Case 1 [NIST Pool Fires](https://github.com/MaCFP/macfp-db/tree/master/Liquid_Pool_Fires/NIST_Pool_Fires/Documentation): 30 cm, 37 cm, and 100 cm diameter liquid pool and gaseous burners studied at NIST and featuring multiple fuels;

* Case 2 [FM Burner](https://github.com/MaCFP/macfp-db/tree/master/Extinction/FM_Burner/Documentation): 13.7 cm diameter ethylene diffusion flames studied at FM Global and featuring a controlled co-flow oxygen-nitrogen oxidizer;

* Case 3 [PMMA Gasification](https://github.com/MaCFP/matl-db/tree/master/PMMA/Validation_Data): bench-scale thermal degradation experiments conducted in the NIST gasification apparatus, providing validation data for PMMA pyrolysis models;

* Case 4 [UMD SBI](https://github.com/MaCFP/macfp-db/tree/master/Fire_Growth/UMD_SBI/Documentation): Flame spread experiments in a 1.5 m corner wall configuration (single burning item) studied at the University of Maryland with MaCFP PMMA;

* Case 5 [NIST parallel panel](https://github.com/MaCFP/macfp-db/tree/master/Fire_Growth/NIST_Parallel_Panel/Documentation): Flame spread experiments in a 2.45 m parallel panel configuration studied at NIST with MaCFP PMMA.

The [MaCFP repository](https://github.com/MaCFP) hosted on GitHub contains all available experimental data corresponding to these different configurations. Note that the repository is continuously updated, and users are expected to consult the repository regularly on possible additions and/or corrections. These data are available to computational groups for model validation. For MaCFP-3, Python-based post-processing tools are available [here](https://github.com/MaCFP/macfp-db/wiki/Plotting-Scripts). However, contributors need only to submit comma-delimited (\*.csv) files with their computational results together with another comma-delimited configuration file listing the plots to be made (see [Submitting Computation Results](https://github.com/MaCFP/macfp-db/wiki/Submitting-Computational-Results)). An example is provided in the wiki. Please contact [Randy McDermott](mailto:randall.mcdermott@nist.gov) if you have any questions regarding submission of results or post-processing.

MaCFP-3 will present detailed comparisons between experimental data and computational results obtained by participating modeling groups with the intent to review progress, summarize accomplishments, identify knowledge gaps, and provide guidance with clear objectives for the next workshop. The spirit in which discussions will be conducted is collaborative and collegial.

Interested modeling groups should inform the Gas Phase and Condensed Phase Phenomena subgroups of their plans to participate in MaCFP-3 by contacting the following Co-Chairs:

* Morgan Bruns, mbruns@stmarytx.edu (Co-Chair of the Condensed Phase Phenomena subgroup) (Cases 3, 4, 5)

* Isaac Leventon, isaac.leventon@nist.gov (Co-Chair of the Condensed Phase Phenomena subgroup) (Cases 3, 4, 5)

* Bart Merci, Bart.Merci@ugent.be (Co-Chair of the Gas Phase Phenomena subgroup) (Cases 1, 2, 4, 5)

* Arnaud Trouvé, atrouve@umd.edu (Co-Chair of the Gas Phase Phenomena subgroup) (Cases 1, 2, 4, 5)

Approximately 6 weeks before the Workshop (i.e., by the end of August 2023), participating modeling groups will be asked to submit an electronic copy of their computational results organized in simple comma-delimited ASCII files. All results will be uploaded on the MaCFP GitHub repository and detailed comparisons between experimental data and computational results will be compiled by the MaCFP organizers in collaboration with experimentalists and modelers.

We present below guidelines for submission of computational data by participating modeling groups.

### General Guidelines

Similar to MaCFP-2, we ask that in MaCFP-3 submitted computational results for any gas phase or coupled simulations (i.e., Cases 1, 2, 4, 5) comply with the following series of requirements:

* We ask that for each simulated target experiment, the submission includes a grid convergence study in which the effect of changing spatial resolution in the flow and combustion solver (as opposed to the radiation solver, discussed next) is quantified;

* Similarly, we ask that for certain simulated target experiments, the submission includes an angular convergence study in which the effect of changing angular resolution in the radiation solver is quantified;

* We ask that modeling groups explain their modeling choices for the treatment of the turbulent flow, combustion and radiation transport; we encourage modeling groups to define a baseline model and apply that model to all simulated cases considered by the group; we ask that variations in modeling choices be justified.

We believe that these requirements will improve the quality and depth of the comparisons between results obtained by different modeling groups.

Furthermore, we encourage modeling groups to consider performing fine-grained simulations under the high-resolution conditions that are often the preferred choice made by CFD researchers, and also to consider performing coarse-grained simulations under the moderate-to- marginal resolution conditions (sometimes called VLES) that are more representative of the choices made by CFD practitioners.

> __NEW__ Please gather the information above into a poster a poster presentation to be displayed at the workshop and submitted as pdf document for archival on the GitHub site.

### Additional Guidelines for Case 1

The NIST pool fires corresponds to 30 cm, 37 cm, and 100 cm diameter pool and gaseous burner flames studied at NIST (see documentation provided [here](https://github.com/MaCFP/macfp-db/tree/master/Liquid_Pool_Fires/NIST_Pool_ Fires). The MaCFP experimental database also considers a 30-cm-diameter acetone pool fire, a 30-cm-diameter ethanol pool fire, a 37-cm diameter methane fire, and a 37-cm diameter propane fire. Groups interested in simulating several of these configurations are invited to focus on the 30-cm and 100-cm methanol cases first. Because of time constraints, discussions at MaCFP-3 may be limited to these methanol pool fire cases.
Also, groups interested in simulating EXPT1 are invited to focus first on simulations with a prescribed liquid evaporation rate (taken as the measured averaged value). Simulations with an evaporation rate that is calculated as a function of the thermal feedback are welcome but should be considered as a second step.
Similarly, groups interested in simulating EXPT1 are invited to focus first on simulations with a prescribed global radiant fraction (taken as the measured averaged value). Simulations that sim- ulate rather than prescribe the radiant fraction are welcome but should be considered as a second step.
Suggested grid resolution (30 cm pool): ∆x from 0.5 cm to 6 cm. Suggested grid resolution (100 cm pool): ∆x from 1 cm to 20 cm. Suggested angular resolution: NΩ = 100 angles.
Plots of interest include:
• Plots showing the mean and rms centerline temperature as a function of elevation z;
• Plots showing the mean and rms vertical velocity as a function of elevation z;
• Plots showing the mean and rms temperature as a function of radial position r, for different
elevations z;
• Plots showing the mean and rms vertical velocity as a function of radial position r, for dif-
ferent elevations z;
• Plotsshowingthemeanandrmsradialvelocityasafunctionofradialpositionr,fordifferent
elevations z;
• Plots showing the mean centerline volume fractions of selected gas species as a function of elevation z.
• A plot showing the time variations of the heat release rate;
• Representative plots showing the instantaneous flame shape (e.g., identified as the 200-
kW/m3 iso-contour of the volumetric heat release rate, or using some other method to be
specified);
• A plot quantifying the puffing frequency of the pool fire;
• Plots showing the radial variations of the total heat flux for gauges oriented horizontally,
facing upwards, and located near the plane defined by the burner rim;
• Plots showing the vertical variations of the radiative heat flux for gauges oriented vertically,
facing the centerline of the fire, and located at r = 60 cm and r = 207.5 cm.
The data required to generate these plots should be provided as ASCII files organized in simple
comma-delimited format.

### Additional Guidelines for Case 3a and Case 3b

Case 3b corresponds to a 30 cm diameter methanol pool fire studied at NIST and is a configuration that is similar to Case 3a previously studied at the University of Waterloo. Case 3b features a database that includes heat flux measurements. An acceptable approximation is to consider that the configurations in Cases 3a and 3b are identical.

The [experimental database developed at NIST](https://github.com/MaCFP/macfp-db/tree/master/Liquid_Pool_Fires/NIST_Pool_Fires) also considers a 100-cm-diameter methanol pool fire, a 30-cm-diameter acetone pool fire, a 30-cm- diameter ethanol pool fire, and a 37-cm diameter methane fire. Groups interested in simulating several of these configurations are invited to focus on the 30-cm and 100-cm methanol cases first. Because of time constraints, discussions at the second MaCFP Workshop may be limited to the 30-cm-diameter methanol pool fire configuration (Cases 3a and 3b).

Also, groups interested in simulating Cases 3a and 3b are invited to focus first on simulations with a prescribed liquid evaporation rate (taken as the measured averaged value). Simulations with an evaporation rate that is calculated as a function of the thermal feedback are welcome but should be considered as a second step.

Similarly, groups interested in simulating Cases 3a and 3b are invited to focus first on simulations with a prescribed global radiant fraction (taken as the measured averaged value). Simulations that simulate rather than prescribe the radiant fraction are welcome but should be considered as a second step.

Groups interested in simulating Case 3 are invited to consult the [presentation made at the first MaCFP workshop](https://iafss.org/wp-content/uploads/MaCFP-Case3.pdf) as well as the [presentation published in the Proceedings](https://doi.org/10.1016/j.firesaf.2018.08.009).

Suggested grid resolution (30 cm pool): <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\Delta&space;x" title="\Delta x" /></a>
 from 0.5 cm to 6 cm.

Suggested grid resolution (100 cm pool): <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\Delta&space;x" title="\Delta x" /></a>
 from 1 cm to 20 cm.

Suggested angular resolution: <a href="https://www.codecogs.com/eqnedit.php?latex=N_\Omega" target="_blank"><img src="https://latex.codecogs.com/svg.latex?N_\Omega" title="N_\Omega" /></a> = 50 angles, 100 angles, 200 angles. Plots of interest include:

* The mean temperature as a function of radial position r, for different elevations z; the rms temperature as a function of radial position r, for different elevations z;

* The mean vertical velocity as a function of radial position r, for different elevations z; the rms vertical velocity as a function of radial position r, for different elevations z;

* The mean radial velocity as a function of radial position r, for different elevations z; the rms radial velocity as a function of radial position r, for different elevations z.

* The correlation between fluctuating vertical velocity and fluctuating temperature as a function of radial position r, for different elevations z.

* The correlation between fluctuating radial velocity and fluctuating temperature as a function of radial position r, for different elevations z.

* The correlation between fluctuating vertical velocity and fluctuating radial velocity as a function of radial position r, for different elevations z.

* A plot showing the time variations of the heat release rate;

* Representative plots showing the instantaneous flame shape (e.g., identified as the 200 kW/m3 iso-contour of the volumetric heat release rate, or using some other method to be specified);

* A plot quantifying the puffing frequency of the pool fire;

* Plots showing the centerline variations of the mean temperature, the rms temperature, the mean vertical velocity, the rms vertical velocity, the correlation between fluctuating vertical velocity and fluctuating temperature, the correlation between fluctuating vertical velocity and fluctuating radial velocity, as a function of elevation z.

* Plots showing the radial variations of the total heat flux for gauges oriented horizontally, facing upwards, and located near the plane defined by the burner rim;

* Plots showing the vertical variations of the radiative heat flux for gauges oriented vertically, facing the centerline of the fire, and located at r = 60 cm and r = 83 cm;

* Plots showing the centerline variations of mean mole fractions of species of interest, as a function of elevation z.

The data required to generate these plots should be provided as ASCII files organized in simple comma-delimited format.

### Additional Guidelines for Case 5

Case 5 corresponds to a 13.7 cm diameter, controlled co-flow (a mixture of air and nitrogen), round ethylene diffusion flame experiment currently studied at FM Global. Case 5 includes global measurements at coflow oxygen molar fractions of 20.9%, 19%, 17% and 15%, and detailed measurements at coflow oxygen mole fraction of 20.9%, 16.8% and 15.2%. Note that the current experimental database does not include the oxygen extinction limit of the flame and focuses instead on the change in the flame radiation observed as this limit is approached.

_Note that the ethylene mass flow rate was incorrectly specified in the initial MaCFP documentation and that the value has been corrected in January 2021 (the ethylene mass flow rate for all detailed measurements is equal to 0.318 g/s, corresponding to a 15 kW flame)._

Groups interested in simulating Cases 5 are invited to predict the changes in flame radiation. Simulations with a prescribed radiant fraction (taken as the measured averaged value) are acceptable as well.

Suggested grid resolution: <a href="https://www.codecogs.com/eqnedit.php?latex=\Delta&space;x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\Delta&space;x" title="\Delta x" /></a>
 from 0.5 cm to 2 cm.

Suggested angular resolution: <a href="https://www.codecogs.com/eqnedit.php?latex=N_\Omega" target="_blank"><img src="https://latex.codecogs.com/svg.latex?N_\Omega" title="N_\Omega" /></a> >= 50 angles.

Plots of interest include (for coflow oxygen 20.9%, 16.8%, and 15.2%):

* The mean temperature as a function of radial position r, for different elevations z; the rms temperature as a function of radial position r, for different elevations z; the probability density function (PDF) of temperature for different radial positions r and elevations z;

* The mean soot volume fraction as a function of radial position r, for different elevations z; the rms soot volume fraction as a function of radial position r, for different elevations z; the probability density function (PDF) of soot volume fraction for different radial positions r and elevations z (for comparisons, use the experimental soot data corresponding to Laser Induced Incandescence - LII - measurements);

* Representative plots showing the instantaneous flame shape (e.g., identified as the 200 kW/m3 iso-contour of the volumetric heat release rate, or using some other method to be specified);

* A plot showing the time variations of the heat release rate;

* A plot showing the combustion efficiency with the coflow oxygen mole fraction;

* A plot showing the variations of the predicted global radiant fraction with the coflow oxygen mole fraction;

* Plots showing the vertical variations of the radiative emission power per unit height of the fire (kW/m) (in numerical simulations, this quantity can be estimated by calculating the average of the radiation source term that appears in the energy equation integrated over each horizontal plane and over time).

### Points of contact

* For questions on Case 3a, Beth Weckman [beth.weckman@uwaterloo.ca]

* For questions on Case 3b, Anthony Hamins [anthony.hamins@nist.gov]

* For questions on Case 5, Yi Wang [yi.wang@fmglobal.com]

* For questions on the GitHub MaCFP repository, Randy McDermott [randy.mcdermott@gmail.com]

* For general questions, Bart Merci (Co-Chair,[bart.merci@ugent.be]) and Arnaud Trouvé (Co- Chair, [atrouve@umd.edu])

Please cc Arnaud Trouvé, Bart Merci, and Randy McDermott with questions to help ensure prompt responses.  Thanks!