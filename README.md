# Opensees-Avila-2014

# About
This repository is a collection of analysis files for the semester project: Numerical Analysis of Shake-table Building Tests. The building analysed is from Leonardo Avila Velez's shake table building test from 2014, as part of his thesis.

The repository consists of: modelling files and plotting scripts. All modelling files are Opensees .tcl files which were built with MASEF, an OpenSees modelling software for 3D macro-elements developed by Mathias Haindl. 

# Opensees Models
If an installation of MASEF is being used, the Avila____.tcl files (/Models) can be opened directly and run using the th_x.txt and th_y.txt for the X and Y axis respectively (/Models/Input signals). 
A finished analysis for each of the models can be found in /Models, in a format to be opened with MASEF.

If run directly with OpenSees, use the extra analysis .tcl files in /Models/analysis.

# Plotting
The post-processing and plotting files are stored in /Plotting and contain python scripts used to plot all the figures within the semester project paper. If the repository is cloned locally, the python scripts can be run directly. 
