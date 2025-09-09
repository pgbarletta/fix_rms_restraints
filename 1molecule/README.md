# notes

These dir was created to have a comparable test to `2molecules`, since when I parametrized that system with 2 WCNs I ended up with
47 atoms per molecule, instead of 51, and a different atom ordering. # Note: the original molecule from Ryan wasn't WCN, duh.

The goal is to assert than having multiple RMSD groups doesn't alter the alignment of each other.

`param/start.rst7` is discarded. For `novelcrd.rst7` and `crd.rst7` we use `2molecules/crd.rst7` and removed the 2nd wcn.

# 1 molecule in 1 group, 1 atom displaced

mpirun -np 6 /home/pb777/amber_dev/debug_ti_rmsd_fix2/src/pmemd/src/pmemd.cuda_SPFP.MPI -rem 3 -remlog ./remt2.log -ng 6 -groupfile ./2inputs/t2_ti.groupfile


#### debug with:
cuda-gdb -x cgdb --pid 3887521
