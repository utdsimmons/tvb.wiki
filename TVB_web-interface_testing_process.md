## About running simulation on TVB web-interface

A test run on TVB web-interface is pretty easy. Generally it includes two steps to run a simulation: 

* 1) upload the data
* 2) Simulation

A detailed illustration of the three steps will be given in the following content.

### 1. <u>Upload the data</u>

I have uploaded the data set into this repo [link](https://github.com/utdsimmons/tvb/blob/main/testing_data/connectivity_66.zip), which is the data set we need to upload to the tvb system. For this step we assume that you have already created an account in your machine. Make sure you have enough disk space, all the projects add up to 2 GB.
* 1.	Go to Projects > List of all projects.
* 2.	Create a new project: Add a personalized tag to this newly created datatype (e.g. Case 1). Save the changes.
* 3.	Importing data: On the right column, bottom corner, click on Import project structure.
* 4.	Select one of the .zip projects (Connectivity_66.zip). Click on Upload
* 5.	Be patient.
* 6.	You can now see the project on the List of all projects.

The graphic workflow are presented below:

![step1.1](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.1.1.png)

![step1.2](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.1.2.png)

![step1.3](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.1.3.png)

![step1.4](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.1.4.png)

### 2. <u>Simuation</u>

In the simulation part, the most important part is to set up all the parameters correctly in tvb **simulator** panel. I highlighted all the parameters that needs to change in the graphs below:

* 1 choose Simulator at the bottom of the panel
* 2 **New simulation core** (session name): conn_66
* 3 **long-range connectivity**: Connectivity 66
* 4 **α**: 0.001
* 5 **conduction speed**: 10
* 6 **local dynamic model**: stefanescu-Jirsa 3D model
* 7 **Integration scheme**: stochastic Heun
* 8 **d**: 0.00001
* 9 **Monitor**: Raw Recording
* 10 run the simulation

![step2.1](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.2.1.png)

![step2.2](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.2.2.png)

![step2.3](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step.2.3.png)

### 3. <u>Visualization and Time Usage</u>

After simulation, generally we will see a green sign in the left panel, which indicates that all the simulation process are successfully done. Besides, we can also check the right panel, which will display the simulated time-series signals from each brain region. We can also check the processing time by click the simulation history on the left side of the panel. 

![step3](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step3.png)

![step3add](https://raw.githubusercontent.com/yilewang/ML_biomarkers/master/step3add.png)
