During the scattering simulation (RunType=4), some time-resolved averages (over the trajectory ensamble) are computed and printed in file **AvEnergy_Channel_XXX.dat**, one file per reaction channels.
Each of these files contain as many tables as the number of impact parameter values of the calculation. Each table has the time step in the first column and the averages in the other columns.

It is possible to add a new column to these output files, computing a new average during the dynamics simulations.
In order to do so, please follow the steps described below:

***

### 1) Increase the number of average values which are computed
In subroutine __Scattering_Initialize()__ (approx line 258) there is the definition of the number of average values which are computed during the trajectories and then printed at the end. This number is stored in the integer variable NrEnAverages. Increase NrEnAverages by the number of additional values you want to compute.

### 2) Add the istantaneous values to the subroutine _ExpectationValues_ in _ScatteringSimulation.f90_
The function _ExpectationValues_ contains the evaluation of the various istantaneous values which are then averaged and printed as output. At the end of the subroutine (approx line 780) add the additional average values you want to compute, with their formula in terms of system positions (array X) and momenta (array P). Store the result in the array Expectations (which is the output of the function).

**IMPORTANT!!!** please do not change the order of the first elements of the array Expectations, instead add the new averages **at the end** of the array.

***

As a result of the changes above, the new average values are computed at each step and printed in the debug output (file _Rho_XXX_Traj_XXX_Energy.dat_). They are used to increment the array EnergyAverstored which in the end of execution is normalized and printed to the files __AvEnergy_Channel_XXX.dat__.

