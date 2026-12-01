# Interactive Visualization of Magnetic Fields

MIT Experimental Study Group | UROP, 2023

Faculty Supervisor: Paola Rebusco

## Background

Magnetic fields can be difficult for physics students to visualize because their magnitude and direction vary in three-dimensional space. The Biot–Savart law describes how the magnetic field produced by a current-carrying wire depends on its geometry and the location at which the field is evaluated.

The goal of this project was to develop an interactive activity that allows students to explore this relationship and build physical intuition beyond analytical calculations.

## My Contributions

I developed a numerical model in Python to calculate magnetic fields using the Biot–Savart law, writing most of the code independently. I began with a straight wire, tested the numerical results against analytical solutions, and investigated how the integration step size affected accuracy. I then extended the model to more complex wire geometries.

I used VPython to visualize individual and total magnetic field contributions in three dimensions. To make the activity more intuitive for students, I proposed and implemented an interactive design that allows users to draw their own wire configurations, select a point in space, and visualize the resulting magnetic field.

## Project Outcome

The numerical model showed agreement with analytical solutions for both straight-wire and square-loop test cases. The resulting interactive prototype allowed users to draw wire configurations and explore individual and total magnetic field contributions, although further refinement was needed before classroom use.

See the [notebook](interactive_magnetic_fields.ipynb) for a detailed walkthrough of the numerical model, accuracy tests, and development of the interactive visualization. The numerical calculations can be run without external datasets. The interactive VPython visualizations may require additional setup and may not run reliably across different browsers and Jupyter environments. Video demonstrations are provided below.

## Video Demonstrations

[Interactive magnetic field visualization](https://drive.google.com/file/d/1S1wMURClwI3zMsrm7HJV-QdpFr0HIoIP/view?usp=sharing)

[Full demonstration using the original Jupyter notebook](https://drive.google.com/file/d/1-xjZddWCyANWUu-EiN76nD3jHK4OYu-2/view?usp=sharing)
