#### Table of contents
<!--
[Introduction](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Academic-research#quantum-darwinism)  
[Articles](#articles)  
-->

# Introduction

Camera calibration is, together with an appropriate CAD-design of optical infra-red (IR) sensors (trackers), of fundamental importance for the capability of  nexonar (previously known as soft2tec GmbH) to satisfy customer's demands of providing a reliable environment for measuring and reconstructing movements of rigid bodies. However, compared to the process of designing and calibrating trackers, camera
calibration definitely involves the highest amount of automatization which should even grow and become the prevalent aspect of the entire camera calibration procedure in the near future.  

So far, the automatization of camera calibration includes a robot-driven photoshooting session necessary for gathering data (photos of a standard black \& white chessboard pattern) with an IR camera from different positions and distances. All photos of the chessboard pattern gathered in this way are then used as an input for an OpenCV-based GML-software which is (at the moment) still manually triggered and yields an xml-file containing all computed parameters of a calibrated camera. As a final step, nexonar's Camera license Tool generates a license file associated with an 8-digit serial number (SN) of a specific calibrated camera from its xml-file of GML-estimated parameters.  

All three steps of the camera calibration process are intended to be automatized in the near future - from the already automatized photoshooting-session, followed by the actual calibration performed with respect to a set of collected photos of the chessboard pattern up to the final generation of a license file with respect to the specific camera's SN.  

Even the process of validating cameras should become robot driven (supported by corresponding MATLAB-, python and C\# routines for statistical inference and data analysis) in the near future. This validation process of IR cameras is necessary in order to obtain a fast and approximate description (i.e. validation) of the quality and reliability of distance measurements associated with an IR-camera that has undergone the entire automatized calibration cycle. Currently, it amounts to performing a manual measurement of distance errors attributed to measurements of distances between a
given IR-camera and an IR-tracker (a Hard Probe-tracker (HP) with a tip) along the camera's Cartesian z-axis.  

In particular, such distance measurements need to take into account translational and rotational movements of the HP along the camera's x- and y-axes at a fixed camera-tracker test distance z, with the value of z > 0 depending on the focal length of the camera's lens in question. These translational and rotational movements of the HP will all take place along the large LAB-caliper and its horizontal edge, which indicates that the afore-mentioned z-value also measures the real distance between an IR-camera and the LAB-caliper.  

In the following all research projects that I am currently working on will be presented. These research topics are directly or indirectly connected with a full automation of currently utilized calibration and validation procedures all nexonar IR hardware components (in particular cameras and trackers) have to undergo before being shipped to customers.

