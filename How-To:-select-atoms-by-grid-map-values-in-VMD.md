1. load psf/pdb into VMD
2. load a grid map file (e.g. dx file) into the same molecule created in the previous step.
3. type "same residue as (vol0 > 0 and vol0 < 1)" in the atom selection input box.
   You will get and atom selection with residues having at least one atom with nearest grid value
   within the specified range.
   Alternatively, you can use **interpvol0** instead of **vol0** to use the interpolated value
   of the nearest grid point values at the atom of interest.
   note: the "0" suffix refers to the first grid map loaded into the molecule. 
   If you have two grids, then refer to the second grid as "vol1".


(Steven(Yuhang) Wang; 09/09/2016)