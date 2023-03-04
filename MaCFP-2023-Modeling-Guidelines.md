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

> __NEW__ Please present the information above in a poster to be displayed at the workshop and submitted as a pdf document for archival on the GitHub site.

### Additional Guidelines for Case 1

The NIST pool fires corresponds to 30 cm, 37 cm, and 100 cm diameter pool and gaseous burner flames studied at NIST (see documentation provided [here](https://github.com/MaCFP/macfp-db/tree/master/Liquid_Pool_Fires/NIST_Pool_Fires)).  Evaporating liquid pool fires should be simulated with both prescribed and predicted mass loss rate.

Suggested grid resolution (30 cm pool, 37 cm burner): ∆x from 0.5 cm to 6 cm.

Suggested grid resolution (100 cm pool): ∆x from 1 cm to 20 cm.

Suggested angular resolution: N<sub>Ω</sub> = 100 angles.

Plots of interest include:

* Plots showing the mean and rms centerline temperature as a function of elevation z;

* Plots showing the mean and rms vertical velocity as a function of elevation z;

* Plots showing the mean and rms temperature as a function of radial position r, for different elevations z;

* Plots showing the mean and rms vertical velocity as a function of radial position r, for different elevations z;

* Plotsshowingthemeanandrmsradialvelocityasafunctionofradialpositionr,for different elevations z;

* Plots showing the mean centerline volume fractions of selected gas species as a function of elevation z.

* A plot showing the time variations of the heat release rate;

* Representative plots showing the instantaneous flame shape (e.g., identified as the 200 kW/m3 iso-contour of the volumetric heat release rate, or using some other method to be specified);

* A plot quantifying the puffing frequency of the pool fire;

* Plots showing the radial variations of the total heat flux for gauges oriented horizontally,
facing upwards, and located near the plane defined by the burner rim;

* Plots showing the vertical variations of the radiative heat flux for gauges oriented vertically, facing the centerline of the fire, and located at r = 60 cm and r = 207.5 cm.

### Additional Guidelines for Case 2

The FM Burner corresponds to a 13.7 cm diameter, controlled coflow (a mixture of air and nitrogen), round ethylene diffusion flame experiment currently studied at FM Global (see documentation [here](https://github.com/MaCFP/macfp-db/tree/master/Extinction/FM_Burner)). Case 2 includes global measurements at coflow oxygen mole fractions of 20.9%, 19%, 17% and 15%, and detailed measurements at coflow oxygen mole fraction of 20.9%, 16.8% and 15.2%. Groups interested in simulating Case 2 are invited to predict the changes in flame radiation. Simulations with a prescribed radiant fraction (taken as the measured averaged value) are acceptable as well.

The experimental database includes combustion efficiency as a function of coflow oxygen mole fraction for four different fuels: methane, ethylene, propylene, and propane.  Modelers are invited to predict the limiting oxygen concentration at extinction for each fuel and for a range of grid resolutions.


Suggested grid resolution: ∆x from 0.5 cm to 2 cm.

Suggested angular resolution: N<sub>Ω</sub> = 100 angles.

Plots of interest include (for ethylene only):

* Plots showing the mean and rms temperature as a function of radial position r, for different elevations z;

* Plots showing the probability density function (PDF) of temperature for different radial positions r and elevations z;

* Plots showing the mean and rms soot volume fraction as a function of radial position r, for different elevations z (for comparisons, use the experimental soot data corresponding to Laser Induced Incandescence – LII – measurements);

* Plots showing the probability density function (PDF) of soot volume fraction for different radial positions r and elevations z (for comparisons, use the experimental soot data corre- sponding to Laser Induced Incandescence – LII – measurements);

* A plot showing the time variations of the heat release rate;

* Representative plots showing the instantaneous flame shape (e.g., identified as the 200 kW/m3 iso-contour of the volumetric heat release rate, or using some other method to be specified);

* A plot showing the variations of the predicted global radiant fraction with the coflow oxygen mole fraction;

* Plots showing the vertical variations of the radiative emission power per unit height of the fire (kW/m) (in numerical simulations, this quantity can be estimated by calculating the average of the radiation source term that appears in the energy equation integrated over each horizontal plane and over time).

Plots of interest include (for all fuels):

* A plot of combustion efficiency as a function of coflow oxygen mole fraction

### Additional Guidelines for Case 3

PMMA Gasification corresponds to bench-scale thermal degradation experiments of PMMA conducted at NIST (see validation data for PMMA [here](https://github.com/MaCFP/matl-db/tree/master/PMMA/Validation_Data) and for the NIST gasification apparatus [here](https://github.com/MaCFP/matl-db/tree/master/PMMA/Validation_Data/NIST_Gasification_Apparatus)). Case 3 includes measurements of sample mass and back surface temperature for two values of the radiant heating (25 kW/m<sup>2</sup> and 50 kW/m<sup>2</sup>) and in an anaerobic environment (nitrogen). Additional tests performed with inert materials (copper and Kaowool PM insulation) are also included; these test results may be used to validate the modeling choices made for material thermophysical properties and boundary conditions (e.g., convection
heat transfer).

Participants who submitted pyrolysis models (i.e., material property sets for MaCFP PMMA) to the MaCFP-2 Workshop are asked to use their original model parameters to predict (without adjustment to material properties) the results of the Case 3 validation experiments. These blind predictions should be shared (Github Pull Request) as separate csv files containing time-resolved predictions of sample mass (file name:[Institution Name] Gasification q# Mass.csv) and back surface temperature (file name:[Institution Name] Gasification q# Temp.csv). Please follow the file formatting of template data provided on the Validation Data section of the MaCFP repository.

If sufficient agreement between model predictions and experimental measurements is not observed, pyrolysis modelers are then allowed to adjust and resubmit these parameter sets to obtain better agreement; however, they must (a) [prepare a README file identifying exactly how and why that model was changed] and (b) they CANNOT simply recalibrate their models to match this new validation data set. Adjustments to previously calibrated data sets may arrise for many reasons, including, but not limited to, changes in assumed boundary conditions of model calibration data or incorporation of new calibration data obtained in different test apparatus and/or heating conditions.

New pyrolysis models are also welcomed. Once again, we emphasize the need to use independent model calibration and model validation data sets. For this exercise, pyrolysis models should not be directly calibrated to new validation data for two reasons: (1) this would no longer make simulation results true predictions and (2) this would bias and/or eliminate the ability to objectively quantify their relative accuracy as compared to other models. Aside from this requirement, modelers are not provided limitations or suggestions regarding their pyrolysis model parameterization (i.e., calibration) approach; however, they are required to use either (a) at least one of the milligram-scale data sets (e.g., TGA or DSC) and one gram-scale experiment (e.g., cone calorimetery or controlled atmosphere gasification experiments), or (b) at least two of the gram-scale experiments available in the Calibration Data section of the MaCFP repository. Modelers can supplement MaCFP data with any literature data that they deem necessary.

Table 1 lists all pyrolysis model parameters of interest for this study. Note: degradation kinetics and thermodynamic parameters can be component- or reaction-step-specific. If your model includes multiple reaction steps and/or components, please include all relevant parameters below for each one. Participants should provide a detailed description of the method of determination of each of these parameters as well as a description (written and mathematical) of their proposed decomposition reaction mechanism.

Final submissions (Github pull request) of each new pyrolysis model (i.e., material property set) should include:

* JSON (.json) file containing the model parameters defined in Table 1 and identifying the datasets used for calibration (please follow templates provided on the Material Properties section of the MaCFP repository);

* Markdown (README.md) file describing model calibration approach;

* csv file(s) containing model predictions of material thermal decomposition behavior that demonstrate proof of model calibration accuracy (i.e., if models were calibrated against mass loss rate measured in the TGA or cone calorimeter, please submit similarly formatted predictions of these datasets).

   Table 1: Pyrolysis Model Parameters

   Degradation Kinetics

   | Symbol | Units              | Name                       |
   |:------:|:------------------:|:---------------------------|
   | A      | s<sup>-1</sup>     | Pre-exponential constant   |
   | E      | J mol<sup>-1</sup> | Activation Energy          |
   | n      | [-]                | Reaction Order             |
   | ν      | [-]                | Stoichiometric Coefficient |

   Thermodynamic Properties

   | Symbol | Units              | Name                       |
   |:------:|:------------------:|:---------------------------|
   | c<sub>p</sub>  | J kg<sup>-1</sup> K<sup>-1</sup>  | Heat capacity    |
   | h<sub>r</sub>  | J kg<sup>-1</sup>                 | Heat of reaction |
   | ρ              | kg m<sup>-3</sup>                 | Density          |

   Transport Properties

   | Symbol | Units              | Name                       |
   |:------:|:------------------:|:---------------------------|
   | k      | W m<sup>-1</sup> K<sup>-1</sup>                  | Thermal conductivity    |
   | D      | m<sup>2</sup> s<sup>-1</sup>                     | Mass diffusivity        |
   | α      | m<sup>-1</sup> or m<sup>2</sup> kg<sup>-1</sup>  | Absorption coefficient  |
   | ε      | [-]                                              | Emissivity              |

### Points of contact

* For questions on Case 3a, Beth Weckman [beth.weckman@uwaterloo.ca]

* For questions on Case 3b, Anthony Hamins [anthony.hamins@nist.gov]

* For questions on Case 5, Yi Wang [yi.wang@fmglobal.com]

* For questions on the GitHub MaCFP repository, Randy McDermott [randy.mcdermott@gmail.com]

* For general questions, Bart Merci (Co-Chair,[bart.merci@ugent.be]) and Arnaud Trouvé (Co- Chair, [atrouve@umd.edu])

Please cc Arnaud Trouvé, Bart Merci, and Randy McDermott with questions to help ensure prompt responses.  Thanks!