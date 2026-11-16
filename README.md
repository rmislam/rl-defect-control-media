# Media for RL Control of Active Nematic Defects

This repo contains movies of controller-generated trajectories of active nematic defects for the paper:

"Controlling Defects and Probing Dynamics for Active Nematics with Deep Reinforcement Learning" by Russ Islam, Kyogo Kawaguchi, and Yuto Ashida (2026) [arXiv:2606.13721](https://arxiv.org/abs/2606.13721).

Movies are organized by microchannel geometry. Geometries include three training geometries (the free geometry, the T-junction, and the cross junction) and one test geometry (the cross maze). Controllers based on deep reinforcement learning (RL) are compared against two simple baseline controllers: a local and a global rule-based controller (see the above paper for descriptions and pseudocode). RL controllers outperform baseline controllers on most training tasks. In some cases the rule-based controllers perform comparably well, and in other cases RL performs significantly better. Trained RL controllers can also be combined without any additional training into one meta-controller, which can successfully steer a defect in a clockwise circuit around the cross maze test geometry.

In each subfolder, `orientation.mp4` movies display the evolution of the orientation (director) field based on the nematic Q-tensor order parameter, while `velocity.mp4` movies show the evolution of the fluid velocity field. +1\2 defects (the controlled defects) are shown as red circles, -1/2 defects are shown as blue circles, and the goal region is shown as a green ring. Yellow regions denote applied activity patterns (e.g., applied light). The cross maze folder also includes Landau-de Gennes free energy visualizations for the clockwise circuit, where the free energy is shown in a logarithmic color scale (deeper purple corresponds to higher energy).

The underlying fluid simulations are based on the 2D hybrid lattice Boltzmann method (LBM).