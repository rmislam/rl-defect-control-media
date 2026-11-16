# Media for RL Control of Active Nematic Defects

This repo contains movies of controller-generated trajectories of active nematic defects for the paper:

"Controlling Defects and Probing Dynamics for Active Nematics with Deep Reinforcement Learning" by Russ Islam, Kyogo Kawaguchi, and Yuto Ashida (2026).

Movies are organized by microchannel geometry. Geometries include three training geometries (the free geometry, the T-junction, and the cross junction), and one test geometry (the cross maze). Controllers based on deep reinforcement learning (RL) are compared against two baseline controllers: the static controller (which only applies the same pattern over the entire episode) and an original rule-based controller (see the above paper for pseudocode). RL controllers outperform baseline controllers on all training geometries, and trained RL controllers can be combined without any additional training into one meta-controller. This meta-controller can successfully steer a defect in a clockwise circuit around the cross maze test geometry.

In each subfolder, `orientation.mp4` movies display the evolution of the orientation (director) field based on the nematic Q-tensor order parameter, while `velocity.mp4` movies show the evolution of the fluid velocity field. +1\2 defects (the controlled defects) are shown as red circles, -1/2 defects are shown as blue circles, and the goal region is shown as a green ring. Yellow regions denote applied activity patterns (e.g., applied light). The cross maze folder also includes Landau-de Gennes free energy visualizations for the clockwise circuit, where the free energy is shown in a logarithmic color scale (deeper purple corresponds to higher energy).

The underlying fluid simulations are based on the 2D hybrid lattice Boltzmann method (LBM).