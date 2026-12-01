# Powell–Eyring Flow Past a Circular Cylinder

This repository contains a FreeFEM++ implementation of unsteady two-dimensional incompressible Navier–Stokes flow of a Powell–Eyring non-Newtonian fluid past a circular cylinder.

The simulation uses a finite-element method to investigate the flow and wake dynamics and generate numerical reference data for Physics-Informed Neural Networks (PINNs).

The code includes the computational geometry, boundary conditions, Powell–Eyring viscosity model, time-dependent solver, and data-export routines.

## Main Parameters

- Reynolds number (Re): 100
- Powell–Eyring parameter (alpha): 0.5
- Rheological parameter (lambda): 3.0
- Time step (dt): 0.02
- Number of snapshots: 200

## Software

- FreeFEM++

## Source Code

`Powell-Eyring-Cylinder-Wake/PE_Cylinder_Wake.edp`

## Author

Razi Khan
