<p align="center" width="100%">
<img width="50%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/3d866e10c9b7bf811f5c1091288d4432dea0134e/IndustrialResearchLogoNEX.png">
</p>   

#### Table of contents

1. [Introduction](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#introduction) 
2. [Projects](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#projects)  
3. [Automation of Camera Calibration](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#i-automation-of-the-camera-calibration-process)  
4. [Error estimation of distance measurements](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#ii-error-estimation-of-distance-measurements)  
5. [GAS-automated camera validation](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#iii-cloud-based-automation-of-camera-validation)  
6. [FEM-modeling of tracker housings](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#iv-fem-modeling-of-external-stress-on-tracker-housings)  
7. [nexonar Calibration Analyzer (nCA)](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#v-pyqt5-camera-pre-calibration-gui-nca---nexonar-calibration-analyzer)  
8. [Random iterated prime number generation](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#vi-iterized-randomized-prime-nuber-generation)  
9. [Design of a new IR tracker form](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#vii-design-of-a-new-infra-red-tracker-form)  
10. [Design of an R&R Gauge Study template in Google Apps Script](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#viii-design-of-an-rr-gauge-study-template-in-google-apps-script)  
11. [The Sense Vojta project - the iterative self-improvement loop algorithm](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#ix-the-sense-vojta-project---the-iterative-self-improvement-loop-algorithm)  
12. [An AI- and ML-Roadmap to a fully automated LAB-production](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#x-an-ai--and-ml-roadmap-to-a-fully-automated-lab-production)
13. [Automation of the robotic image acquisition](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#xi-automation-of-the-robotic-image-acquisition-in-collaboration-with-lennard-schimmer)

<!--
[Automation of Camera Calibration](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29/_edit#1. automation-of-the-camera-calibration-process)  
[Articles](#articles)  
https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-%28nexonar%29#vii-design-of-a-new-infra-red-tracker-form

<p align="center" width="100%">
<img width="33%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/a2e9d393b11cc53f415682c6cfb80a3627f7638b/vol70_image.png">
</p>
https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/56aa2d6dd722d6eb389637def1632f4219117b49/GAS_macro.png

Solarized dark             |  Solarized Ocean
:-------------------------:|:-------------------------:
![](https://...Dark.png)  |  ![](https://...Ocean.png)
-->

# Introduction

Camera calibration is, together with an appropriate CAD-design of optical infra-red (IR) sensors (trackers), of fundamental importance for the capability of  nexonar (previously known as soft2tec GmbH) to satisfy customer's demands of providing a reliable environment for measuring and reconstructing movements of rigid bodies. However, compared to the process of designing and calibrating trackers, camera
calibration definitely involves the highest amount of automatization which should even grow and become the prevalent aspect of the entire camera calibration procedure in the near future.  

So far, the automatization of camera calibration includes a robot-driven photoshooting session necessary for gathering data (photos of a standard black \& white chessboard pattern) with an IR camera from different positions and distances. All photos of the chessboard pattern gathered in this way are then used as an input for an OpenCV-based GML-software which is (at the moment) still manually triggered and yields an xml-file containing all computed parameters of a calibrated camera. As a final step, nexonar's Camera license Tool generates a license file associated with an 8-digit serial number (SN) of a specific calibrated camera from its xml-file of GML-estimated parameters.  

All three steps of the camera calibration process are intended to be automatized in the near future - from the already automatized photoshooting-session, followed by the actual calibration performed with respect to a set of collected photos of the chessboard pattern up to the final generation of a license file with respect to the specific camera's SN.  

Even the process of validating cameras should become robot driven (supported by corresponding MATLAB-, python and C\# routines for statistical inference and data analysis) in the near future. This validation process of IR cameras is necessary in order to obtain a fast and approximate description (i.e. validation) of the quality and reliability of distance measurements associated with an IR-camera that has undergone the entire automatized calibration cycle. Currently, it amounts to performing a manual measurement of distance errors attributed to measurements of distances between a
given IR-camera and an IR-tracker (a Hard Probe-tracker (HP) with a tip) along the camera's Cartesian z-axis.  

In particular, such distance measurements need to take into account translational and rotational movements of the HP along the camera's x- and y-axes at a fixed camera-tracker test distance z, with the value of z > 0 depending on the focal length of the camera's lens in question. These translational and rotational movements of the HP will all take place along the large LAB-caliper and its horizontal edge, which indicates that the afore-mentioned z-value also measures the real distance between an IR-camera and the LAB-caliper.  

In the following all research projects that I am currently working on will be presented. These research topics are directly or indirectly connected with a full automation of currently utilized calibration and validation procedures all nexonar IR hardware components (in particular cameras and trackers) have to undergo before being shipped to customers. [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

***
# Projects

## I) Automation of the camera calibration process

<p align="center" width="100%">
<img width="80%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/da81bef0353077de65d176d4ff3b983512e95336/Robot_frontEnd.png">
</p>   

In order to standardize the camera and tracker calibration processes their main procedural steps need to be fully automatized. This will in turn increase the output of calibrated cameras and trackers and ensure the reliability of their distance measurements and movement tracking capabilities. The main goal remains an automatized, robot-driven system capable of calibrating infra-red (IR) cameras and trackers, as well as validating their performance by means of standardized statistical inference methods. This project introduces new research topics outlined within the task list below:

* Design an appropriate camera calibration procedure and conceptualize its robot-driven implementation;
* Analyze the the ideal placement of electrical components within the robot's control cabinet from the point of view of temperature distribution and ventilation - Python (Qt5, Control), LabView, Simulink; 
* Maintain regularly the robot's frontend web page (Go, HTML, PHP, Flutter/Dart); 
* Parse robot's log files for specific error message types via Python's Natural Language Processing Toolkit (nltk) in order to improve the error response of the robot's frontend from the standpoint of its clarity;
* Store all images of the calibration chess board into a data lake (PySpark, Hadoop, Java, Scala) and maintain a reference data base of all files (xml, licenses, etc) generated during camera and tracker calibration procedures (MySQL, MongoDB);
* Optimize GML's image processing algorithms - Python (OpenCV, Keras, TensorFlow);
* Implement MATLAB- and python-routines for statistical inference and time-series analysis that should aid an automatized validation of calibrated cameras and test them with Wolfram Mathematica and C\# (including performance comparisons with solutions implemented via  R, Excel VBA, SPSS, Google Apps Script, SAS);
* Test the Arduino-code implementing robot's movement trajectories (C++) and time-optimize robot's trajectories by setting up the corresponding movement recipes within the robot's frontend (web page);
* Compare the performance of C++ mathematical libraries with their corresponding Rust implementations (Rust);
* Bug fixing, process documentation (FreeCAD, LaTeX). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## II) Error Estimation of Distance Measurements  

<p align="center" width="100%">
<img width="80%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/266211fce76ecb6da5c1a5c2c7763a220aa9fe77/Z_Dist_Est.png">
</p>   

Each measurement is prone to errors. The same holds for estiamtes of distances between an infra-red (IR) camera and an IR-tracker, whose control and reliable prediction are of essential importance when tracking movements of numerous objects. In order to be tracked objects are usually equipped with an IR-tracker whose position can be calculated from one time instant to the next. The difference between two positions associated with two time-instants can then be regarded as an estimate of position-changes in certain directions. However, how reliable are these position estimates detected by the camera software? Or, to rephrase the question: What is the magnitude of errors associated with measurement's of tracker's position within the Cartesian coordinate system of an IR-camera?  

When providing customer-related service it is of highest importance for soft2tec GmbH to supply each customer with infra-red cameras and trackers suitable for their specific projects. Therefore, an interactive GUI, which should provide reliable estimates of camera-tracker distances and their accuracy with respect to different camera parameters as inquiry inputs, would considerably improve the just-in-time support and interaction between nexonar and its collaborators. Thus, such an interactive GUI should act as an ML-driven advisory interface aiding its users in selecting appropriate camera-lens combinations that adhere to setup requirements (tracker type, desired camera-tracker distance, etc.) specified by customers.  

Additionally, a thorough algorithmic design of data acquisition, preparation and pattern extraction methods should lead to new experimental setups and Gauge studies, especially with respect to dynamic measurements of camera-tracker distances. This project introduces new research topics outlined within the task list below:  

* Design MATLAB- and python modules (via PyQt5, Keras, TensorFlow) generating a GUI that should provide maximum estimates of distance errors along the camera's z-axis measured by IR-cameras (rectangular sensor) and NIR-cameras (square sensor) with respect to lenses of different focal length (8 mm, 12.5 mm and 16 mm) and shutter times (0.5 ms, 1 ms, 1.5 ms and 2 ms) for different z-distances between an infra-red camera and an M-size tracker.
* Analyze the z-dependence of tracker's diode-pixels dected by an infra-red camera with respect different pixel-resolutions of camera sensors and lenses of different focal lengths, as well as by taking into account several increasing values of shutter time.
* Design algorithms for data acquisition with respect to enlarged camera's parameter spaces both within static and dynamic measurements of tracker-camera distances along the camera's z-axis.
* Bug fixing, process documentation (pytest, LaTeX). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## III) Cloud-based Automation of Camera Validation 

<p align="center" width="100%">
<img width="80%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/56aa2d6dd722d6eb389637def1632f4219117b49/GAS_macro.png">
</p>   

Soft2tec's infra-red (IR) cameras are used in numerous customer applications. Therefore, a stable GAS routine should be designed that would parse csv files of camera-tracker distance measurements captured by Motion Visualizer (MV) and calculate static as well as dynamic projections of error interval width with respect to each individual camera (as specified by its corresponding serial number, SN).  

This would allow one to classify and validate a camera without being forced to perform manual translation measurements via 3DAWin (nexonar's internal data visualization software). In addition, the functionality of the GAS routine should also be deployed to Google Cloud. 

Finally, one should also perform data analysis on xml-files (generated by the GML-software) containing camera parameters and their tolerance intervals and infer whether it is possible to correlate different parameter ranges with specific classification types of the camera validation procedure. If successful, this analysis could even eliminate the necessity of an explicit camera validation by replacing it with an implicit validation approach, in accordance with ISO/IEC 17025. This project introduces new research topics outlined within the task list below:  

* Write and deploy a GAS script to Google Cloud that should automate the camera validation procedure and compute dynamic error tolerances of camera tracker distance measurements based on their static counterparts.
* Perform data mining analysis on GML-generated xml files containing parameters of calibrated cameras and study the possible correlations between calculated tolerance ranges of camera parameters and specific classification types of the camera validation procedure (Python).
* Visualization of all results with Python and MATLAB.
* Bug fixing, process documentation (LaTeX, pytest). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## IV) FEM-Modeling of External Stress on Tracker Housings
<!--
for a copyright symbol in MARKDOWN, please type ":copyright:" (without quotations!)
-->
<p align="center" width="100%">
<img width="30%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/0d41fbb231fe59a7ed4630f7e8fbc0064c62c697/TrackerSample2.PNG">
©️ nexonar
</p>

Soft2tec's infra-red (IR) trackers (see image above) are used in numerous customer applications and often have to endure high external forces. Therefore, a thorough FEM-analysis of stress-distribution throughout the entire tracker-housing should lead to valuable insights into robustness of materials currently used in the framework of the tracker manufacturing process. 

In addition, the results of an FEM-analysis should be compared with standard predictions of stress distribution within tracker-housings obtained by utilizing a static rigid rod model. 

This should also allow to assess whether a full-fledged FEM-modeling should be considered as a necessary analytical approach compared to a simpler (and cheaper) static rigid rod modeling with respect to future robustness tests performed on tracker-housings. This project introduces new research topics outlined within the task list below: 

* Perform an FEM-analysis of soft2tec-tracker housings and their robustness when subjected to varying external forces (Python, MATLAB, C\#).
* Compare the FEM-results with robustness predictions obtained from a standard static model of tracker-housings composed of rigid rods.
* Visualization of all results with Python and MATLAB.
* Bug fixing, process documentation (LaTeX, pytest, unittest). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## V) nCA - nexonar Calibration Analyzer (PyQt5 GUI)

<p align="center" width="100%">
<img width="60%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/7c07fb382eb326886ac799f467aa9855438082ce/nCA_mainGUI_v3_0.PNG">
</p>

Soft2tec's infra-red (IR) cameras are used in numerous customer applications. In order to operate they use license files generated via nexonar's Camera License Tool from an xml-file containing a list of estimated intrinsic camera parameters. These estimates of intrinsic camera parameters (such as its focal length or its principal axis) are generated by OpenCV calibration algorithms running over a set of chessboard images collected by a robotic agent with respect to a specific IR-camera.  

s2t's manual camera validation currently uses sophisticated AI-trained internal Google Apps Script (GAS) macros that extract accuracy results from translation and rotation csv-measurements of hard probe movements.

The aim of this project is to design a PythonQt5-GUI (named nCA - nexonar Calibration Analyzer) which should perform a cumulative error-reprojection analysis of an entire set of collected chessboard images associated with a particular IR-camera and extract from them a subset of »appropriate« chessboard images that would lead to optimal estimates of intrinsic camera parameters prior to the final stage of the OpenCV-calibration.  

The GUI should also offer functionality that would accompany the entire camera calibration and validation process - from the calibration of gathered IR chess board images up to the validation and report generation of approved camera-lens combinations.

It is of paramount importance to export the GAS-macro functionality into the pythonic nexonar Calibration Analyzer (nCA) GUI and ensure the availability of our camera validation procedures beyond the possible future shut-down of Google Drive services due to a planned migration to Microsoft Teams. In addition, functionality for forecasting camera accuracy from gathered camera calibration parameters needs to be implemented as well.  

 >  Articles:
> 1) Hagemann, A, et al., "_Inferring bias and uncertainty in camera calibration_", arXiv:2107.13484v1;
> 2) Romanczyk, P.: "_Validation methods for geometric camera calibration_", https://doi.org/10.2352/ISSN.2470-1173.2020.16.AVM-150, (2020), Society for Imaging Science and Technology;
> 3) Semeniuta, O., "_Analysis of camera calibration with respect to measurement accuracy_", Procedia CIRP __41__ (2016) 765 – 770. 

This project introduces new research topics outlined within the task list below: 

* Write a Python Qt5 script which should provide a GUI-driven characterization of chessboard images based on cumulative OpenCV-error reprojection prior to their final calibration. 
* Perform histogram analysis of chessboard images by means of error reprojections with Python, ImageJ and R in order to acquire experimental estimates of a subset of collected chessboard images that may be ignored when performing OpenCV calibrations.
* Visualization of all results with Python, PowerBI and MATLAB. 
* Bug fixing, process documentation (LaTeX, pytest, unittest, PowerBI). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## VI) Iterated Randomized Prime Nuber Generation

<p align="center" width="100%">
<img width="75%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/4c88c2f67f357fb2f0d3e3ec1c75bff5f84abb0e/Seal1.PNG">
</p>  

Numerous encryption algorithms require the user to provide a natural prime number or even a pair of prime numbers (the latter being the case when using the RSA-algorithm in order to commence codifying a given plain text. Certainly, the easiest solution in this context would simply implement a
standard random number generator over a given interval [_a_; _b_] of natural numbers _a_ and _b_ twice.  

However, within this project we intend to design and investigate a more sophisticated method of prime number generation relying on a randomized _n_-fold application of elementary number theoretic functions to a given, randomly generated natural number _c_ within the interval [_a_; _b_] from a specific interval used as a starting point. This will allow us to specify an improved 3-step algorithm for prime number generation whose mathematical advantages and shortcomings should also be addressed. [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## VII) Design of a new infra-red Tracker Form

<p align="center" width="100%">
<img width="60%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/4c88c2f67f357fb2f0d3e3ec1c75bff5f84abb0e/Seal2.PNG">
</p>

Nexonar's infra-red (IR) trackers are central hardware components of
the nexonar motion tracking system and used in numerous customer applications. Their construction (design) therefore follows strictly regulated patterns and specifications associated with appropriate placement of IR diodes along the three Euclidean space axes spanning the rigid tracker body. In order to operate these IR-trackers rely on optimal geometrical placement of IR-diodes along their three rigid body axes.  

Current nexonar IR trackers utilize the so called "cross-like" planar structure of diode placement which deliberately breakes spherical symmetry by
1. requiring their two planar cross-axes to have different lengths,
2. elevating one of the diodes along the vertical tracker-axis (the dome diode) compared to the constant height of all remaining planar tracker diodes and
3. selecting different spacings between subsets of planar IR diodes.

The aim of this project is to design a new form of IR-trackers whose diode placement along its three rigid body axes guarantees robustness of distance measurements with respect to small tracker tilts. [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

## VIII) Design of an R&R Gauge Study template in Google Apps Script

<p align="center" width="100%">
<img width="98%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/62ac025b6aaf61a19ca1b2f023ab96caea453562/GaugeStudy.PNG">
</p>

The purpose of a Gauge Study is to conduct a measurement system capability study that should, utilizing the **ANOVA** (**an**alysis **o**f **va**riance) techniques,  
1. determine the amount of variability in the collected data that may be caused by the measurement system,  
2. isolate the sources of variability in the measurement system and  
3. assess whether the measurement system is suitable for use in the broader application.  

A measurement system is regarded as suitable if it is repeatable and reproducible (R&R). Repeatability is variability of measurement data arising from the same unit (i.e. measurement device). Reproducibility is variability of measurement data arising from different operators (i.e. experimentalists) or devices.  

Soft2tec’s R&R-template aims at providing a fully automated, macro-driven implementation of a balanced one-factor Gauge Study by means of a Google Apps Script (GAS) macro that should allow users to obtain clear conclusions on capability and reliability of a measurement system in question. We discuss the algorithmic structure of GAS-functions implemented within the template’s macro as well as their performance by means of a documented benchmark model.  

<p align="center" width="100%">
<img width="50%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/7bb4e88bebaf5de1f2dc0de73744b7afc54f5118/GaugeStudyArticleFrontPage.PNG">
</p>

>  Literature:
> 1) Burdick R. K., Borror C. M., Montgomery D. C.: »_Design and Analysis of Gauge R&R Studies_«, SIAM (2005);
> 2) Derakhshan S. H., Deutsch C. V.: »_Numerical Integration of Bivariate Gaussian Distribution_«, Paper 405, CCG Anual Report 13 (2011);
> 3) Kockelkorn, U.: »_Statistik für Anwender_«, Springer-Spektrum (2012), s. chapters 7 - 8;
> 4) Chapra S., Canale R.: »_Numerical Methods for Engineers_«, Mcgraw-Hill, 6th Edition (2010). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)  

## IX) The Sense Vojta project - the iterative self-improvement loop algorithm

<p align="center" width="100%">
<img width="98%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/6a5bf939df83d0d9f6146c995c674236de1a7cc9/sense_vojta_total.png">
</p>

Through the therapeutic use of reflex locomotion, attributed to Dr. Vaclav Vojta, elementary movement patterns of patients with damaged central nervous system and musculoskeletal system can be restored (at least regarding some body areas), i.e. these movement patterns may become "accessible" to the patient. Reflex movements are activated with the help of the SenseVojta (SV) therapy: during a therapy session the therapist exerts targeted pressure on certain areas of patient's body.  

A patient usually lies on his stomach, back or side. Pressure stimuli of therapists lead to the activation of spontaneous (unconsciously used) movements of muscles, especially within the spine region, however spontaneous movements of patient's arms, legs, hands and feet - regardless of his/her age - may also occur. Through the use of SV reflex locomotion, performing elementary components of human locomotion, such as  

1. the balance of patient's body during movements ("postural control");
2. maintenance of patient's upright body posture (opposed to the direction of the gravitational force) and
3. targeted gripping and walking movements of the limbs ("phasic mobility")  

becomes feasible again.  

The SenseVojta (SV) project aims at aiding therapists with a software infrastructure that could reliably characterize six possible activity levels (0-5) of a particular patient (level 0 implies no activity, level 5 indicates the highest activity (response) of patient's body part to therapist's impact (pressure)). For details regarding the SV therapy, which we do not intend to address here, please refer to the web site of the pediatric clinic (Kinderklinik) in Siegen  

https://www.vojta.com/en/ (subsection "The Vojta principle").  

Within this project we will mainly focus on mathematical principles of data analysis that is to be performed on sensoric signals recorded during measurements of SV therapy sessions.

More specifically, we will design, implement and discuss a method of combining (un-)supervised machine learning techniques with standard Fourier's frequency analysis of measured signals into an iterative algorithm capable of autonomously re-adjusting its predictions based on past data-streams, the »**H-L-loop-algorithm**«, that could offer a reliable characterization of patient's activity levels during a regular SV therapy session.  

<p align="center" width="100%">
<img width="78%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/a0da04161aa15d0ff6ee9b962c05d7beb2aea30f/LAB_Seal_SenseVojta.png">
</p>

>  Literature:
> 1) Tresilian, J.: »_Sensorimotor Control & Learning - An Introduction to the Behavioral Neuroscience of Action_«, palgrave macmillan (2012).
> 2) v. Grünigen D. Ch.: »_Digitale Signalverarbeitung_«, Hanser-Verlag, 4th Ed. (2014).
> 3) Luhmann, T.: »_Nahbereichsphotogrammetrie_«, Wichmann-Verlag, 3rd Ed. (2010).
> 4) Cashbaugh J., Kitts C.: »_Automatic Calculation of a Transformation Matrix Between Two Frames_«, IEEE 6, 9614- 9622 (2018).  
> 5) Scholz, D.: »_Numerik interaktiv_«, Springer-Spektrum (2016), Chapter 9, p. 221-246.
> 6) Wilmott, P.: »_Machine Learning - an applied mathematics introduction_«, Panda Ohana Publishing (2019).
> 7) Chapra S., Canale R.: »_Numerical Methods for Engineers_«, Mcgraw-Hill, 6th Edition (2010).
> 8) Hartley, R., Zisserman, A.: »_Multiple View Geometry in computer vision_«, Cambridge University Press (2003). [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents) 
 
## X) An AI- and ML-Roadmap to a fully automated LAB-production  

Using ML- and AI-methods in combination with novel as well as standard algorithms of statistical inference, mathematical physics and (non-)linear optimization, has proven itself a crucial component of numerous tasks associated with automating diverse industrial processes. In this report we intend to design a roadmap to the fully automated certication of infra-red cameras calibrated and validated within the LAB-division of s2t GmbH.  

Calibrated infra-red cameras represent one of the main items in s2t's nexonar suite of products used in a variety of motion tracking projects from the aerospace, automobile, medical and agricultural industries. Indeed, a camera, when interpreted and utilized as a visual sensor, may be regarded as an integral and essential part of several industrial domains such as robotics, surveillance, space exploration, social media, automation and, even, entertainment. Within numerous applications it appears essential to know the optimally adjusted (extrinsic and intrinsic) parameters of a camera because only if one knows these optimal sets of adjustment parameters could a camera be reliably used as a visual sensor and a distance measurement aid.  

In this sense a robust, reliable and swift calibration and validation of infra-red cameras remains a paramount goal and, as we hope to convincingly argue in forthcoming chapters, may be regarded as a valuable utility in the process of completely modernizing s2t's production procedures in accord with standard ISO- and DIN-requirements (such as, for instance, the "ISO/IEC 17025"-norm). This overhauling modernization of s2t's production goes hand in hand with a fully automated camera validation within the LAB-division and should be implemented by means of the afore mentioned ML- and AI-driven algorithmic concepts designed to ensure a secure, explainable interface between software and hardware components of the entire LAB-pipeline for product certification, a pipeline that should be responsible for connecting robotic agents, infra-red trackers and cameras as actors of data acquisition with software-implementations of modern algorithms for data extraction, pre-processing, analysis, encryption and interpretation.  

nexonarCalibrationAnalyzer (nCA) is a native software solution intended to act precisely as an appropriate interface between hardware and software components of s2t's product-certication and thereby allow its users (employees) to perform quality management and process control tasks such as performance monitoring of ensembles of ML-models, meta-modeling of robotsoftware feedback loops and Kalman-ltered dynamic steering of robotic-agents in a resource-efficient manner. This report will attempt at reconstructing the basic desired (planned) functionality of the nCA-interface, both from the point of view of its front-end as well as back-end capabilities. [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)

<p align="center" width="100%">
<img width="98%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/b01e04d270da420fa4bcbe67bf26280de80f6501/AI_Report.png">
</p>

## XI) Automation of the robotic image acquisition (in collaboration with Lennard Schimmer)

<p align="center" width="100%">
<img width="58%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/69100c90ca9d4bf16e3d73780b41e84d22b5c9f0/LR_RoboGUI_Article.PNG">
</p>

### Article 1: "Linear Regression and Camera Calibration" (author Nenad Balaneskovic)

In this article we will mainly focus on mathematical principles of data analysis of sensoric signals by means of linear regression algorithms recorded during soft2tec's camera calibration measurements sessions. More specifically, we will design, implement and discuss a method of combining supervised machine learning techniques centered around a Stochastic Gradient Descent (SGD) enhancement of (multiple) linear regression analysis with standard Fourier's frequency decomposition of measured signals into an iterative algorithm capable of autonomously predicting the measurement performance of calibrated cameras during a regular nexonar camera validation session.  

### Article 2: "Automated Robot Control for Camera Calibration" (author Lennard Schimmer) 

In this article we develop an automated control of a gantry robot for the calibration and validation of industrial cameras. The calibration procedure is to be controlled by algorithms in such a way that it fully automatically centers a calibration standard (chessboard pattern) and generates positions for recording images of this same calibration standard. In addition, the calibration results are to be validated automatically. [[<<]](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Industrial-research-(nexonar)#table-of-contents)