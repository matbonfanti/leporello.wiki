An increasing amount of output is written, depending on the input variable PrintType.

The procedure to implement new average values in the code is described [[here|Implement new energy averages in the scattering simulations]].

# **PrintType = 1** - minimal output

# **PrintType = 2** - full output output

In the **AvEnergy_Channel_N.dat** files the averages of the expectation values of various energy components are printed every 0.5 fs during the propagation. The averages are computed over the number of trajectories in a specific channel at a specific time. The possible channels (N) are:
* channel_000: interaction channel;
* channel_001: reflection channel:
* channel_002: reaction channel;
* channel_003: CID channel.

The energy components reported are (in order):
* the kinetic energy of the incident H atom;
* the kinetic energy of the target H atom;
* the kinetic energy of the binding C atom;
* the kinetic energy of the bath;
* the full potential energy of the subSystem;
* the potential energy of the bath;
* the coupling energy;
* the internal kinetic energy of H2;
* the potential energy of the binding C atom with NO interactions with H2;
* the potential energy of H2 with NO interactions with C;
* the potential energy of the CH fragment with NO interaction with the incident atom.

# **PrintType = 3** - debug output

The expectation values of the same energy components are reported in the **Rho_xxx_Traj_Nt_Energy.dat** file, which is printed for each trajectory (Nt) and reports the expectation values for that specific trajectory.