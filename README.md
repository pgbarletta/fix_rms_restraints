### checking 

In`src/testing/ipynb` you can find the coordinates of the displaced atoms plots.
To be able to check these trajectories, you have to turn off the removal of the TI CoM translation.
This is done at `gti_f95.cpp` in the function `gti_finalize_force_virial_()`. You have to comment this section:



// if ((*net_force > 0) && (!useMPI || gpu->bCalculateReciprocalSum)) {
  //   ik_RemoveTINetForce(gpu, -1);
  // }
  // if ((gpu->sim.ntp > 0) && (gpu->sim.barostat == 1)) {
  //   if (!useMPI || gpu->gpuID == 0) {
  //     kCalculateCOMKineticEnergy(gpu);
  //     kReduceCOMKineticEnergy(gpu);
  //   }
  // }
