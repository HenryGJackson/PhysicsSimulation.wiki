Welcome to the PhysicsSimulation wiki!

# Aim and Progress
With this project I aim to develop a fully functioning physical simulation application. The primary focus has been on producing N-body simulations that include the gravitational force - since this is dominant over great distances - and the electromagnetic force since this is the other dominant fundamental interaction at scales of interest in this project. Future ambitions with this project are to develop a graphical user interface, build a number of macros for interesting simulations (SHM using external force on box) and include other types of simulation such as hydrodynamic simulations. Use uncertainties on forces, velocities etc? Quantum Mechanics? Relativity? 

The bare bones have been laid out such that many different simulations can be produced using the classes and functions already provided.  
Interactions include gravity and electromagnetism.  
In built boundary conditions currently include bouncing boundaries and absorbing boundaries.  

I try to maintain a working command line app (for the moment) on the master thread with a makefile included to compile the project. 

# Theory
These simulations are in the process of being made as accurate as possible so here are listed the wikipedia pages of useful equations and theory.

## Interactions
### Gravity: 
**Newton's law of Gravitation** https://en.wikipedia.org/wiki/Newton%27s_law_of_universal_gravitation  
### Electromagnetism: 
**Coulomb's Law** https://en.wikipedia.org/wiki/Coulomb%27s_law  
**Lorentz' Force Law** https://en.wikipedia.org/wiki/Lorentz_force

## Movement
The movement of particles is calculated from the force on the particle. Using Newton's 2nd law of motion, the acceleration is calculated and finally, using the method of finite differences, the change in velocity can be calculated.  
**Newton's 2nd Law** https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion#Newton.27s_first_law  
**Finite Difference Method** https://en.wikipedia.org/wiki/Finite_difference_method
