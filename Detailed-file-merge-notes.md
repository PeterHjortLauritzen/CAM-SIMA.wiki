12/13: se_time_mod rename not committed
# namelist

- I did find differences in the namelist (in terms of default or application specific values); double check with cam_development


#  Files with science changes

  

## dp_coupling.F90    

   !this code is NOT in cam_development?
   if (cam_runtime_opts%waccmx_option() == 'ionosphere' .or. &
       cam_runtime_opts%waccmx_option() == 'neutral')  then
       
        
           
## dyn_grid.F90

- lots of differences (not sure if they matter)
- scam code
              
  
        
## stepon.F90

-stepon_init had nothing in it (added) 
- very complicated merge
- aerosol code not moved over 
- scam code ifdef'ed (with aerosol and scam)
                    
## fvm_mapping.F90   

- complex merge!
     
## prim_state_mod.F90

- some constituent stuff from Jesse: 
                 
## global_norms_mod.F90

- lots of changes to global_integral 
- sognificant changes but not too complicated (keep an eye on it though) 
      
## viscosity_mod.F90

- copied over entire module from cam_development

## dimensions_mod.F90 

- lots of differences

## prim_driver_mod.F90

- be aware of SCM code
- prim_step cpoied from cam_development

## prim_advection_mod.F90  

- some merging but not a lot

## prim_advance_mod.F90

- advance_hypervis_dp copied over cam_development version (and outcommneted outfld calls)
- note: pretty extensive merge
## fvm_consistent_se_cslam.F90 

Merged in
```
       ! Intel compiler version 2023.0.0 on derecho had significant slowdown on subroutine interface without
       ! these pointers.  
      fcube => fvm(ie)%c(:,:,:,:)
      spherecentroid => fvm(ie)%spherecentroid(:,1-nhe:nc+nhe,1-nhe:nc+nhe)
```

- note for Jesse
```
<               !fvm(ie)%c(i,j,k,itr) = MAX(fvm(ie)%c(i,j,k,itr),qmin(itr))
< !Remove once constituents are enabled and ucomment above line -JN:
<               fvm(ie)%c(i,j,k,itr) = MAX(fvm(ie)%c(i,j,k,itr), 0._r8)
```

## prim_advance_mod.F90 

- did line-by-line check of vertical_remap (variable name change and remove lcp_moist; no diffs with this subroutine now!)
- note calc_tot_energy not executed and needs merging (waiting for history)
- removed Rayleigh friction and vertical solver
- possible bug in cam_development (molecular_dif>0)

## dyn_comp.F90 

- removed lcp_moist (no line-by-line check yet)
- removed lphys_dyn_cp (also from namelist)
- remove Rayleigh friction code
- added namelist for se_molecular_diff
- frontogenesis stuff not there (check it is elsewhere)
- ifdef'ed cam_thermo_history
-ifdef'ed SCAM code
- scale_dry_air_mass: where to set?
-very complicated code - stil many diffs

Note: also removed lcp_moist from ```namelist_definition_se_dycore.xml```

## fvm_mod.F90 
```
>     call initghostbuffer(hybrid%par,ghostBufQnhc_t1,elem,nlev, nhc,nc,nthreads=1)
506a500
>     call initghostbuffer(hybrid%par,ghostBuf_cslam2gll,elem,nlev*thermodynamic_active_species_num,nhc,nc,nthreads=1)
513c507
<        call initghostbuffer(hybrid%par,ghostBufPG_s,elem,nlev*(3+thermodynamic_active_species_num),nhc_phys,fv_nphys,nthreads=1)
---
>        call initghostbuffer(hybrid%par,ghostBufPG_s,elem,nlev*3,nhc_phys,fv_nphys,nthreads=1)
```

## control_mod.F90

- line by line the same (incl. new namelist variables declared locally here)

## dp_coupling.F90

- lots of changes need to be merged!
- for now just outcommented ```lcp_moist``` code

## element_mod.F90

- removed unused nudging and zeta/div variables (same should be done in cam_development)
- there are many differences between cam_development due to dynamic variable allocation and indentation

## interpolate_mod.F90 and schedule_mod.F90

- lots of differences but I am not seeing anything problematic (check with Jesse/Courtney)

## time_mod.F90

Renamed se_dyn_time_mod.F90

## advect_tend_F90

SCM code outcommented for now!

##

where is restart_dynamics.F90?

## fvm_mod.F90   

- merged for CSLAM only advection

# Files with confirmed no science changes:

hybrid_mod.F90
bndry_mod.F90
edge_mod.F90 
parallel_mod.F90
reduction_mod.F90
comp_ctr_vol_around_gll_pts.F90 
edgetype_mod.F90    
fvm_overlap_mod.F90  
hybvcoord_mod.F90   
schedtype_mod.F90 
params_mod.F90 
coordinate_systems_mod.F90 
gbarrier.c 
ll_mod.F90
spacecurve_mod.F90 [think OK but not understanding code well]
cube_mod.F90  [think OK]  
mesh_mod.F90 [think OK]
fv_mapz.F90
gbarrier_mod.F90
mass_matrix_mod.F90
thread_mod.F90
fvm_analytic_mod.F90  
derivative_mod.F90 [think OK]
gbarriertype_mod.F90 
prim_init.F90 [lots of change - think OK]
gridgraph_mod.F90
quadrature_mod.F90
fvm_reconstruction_mod.F90
fvm_control_volume_mod.F90 !looks like only allocation differences (but many of them)
fvm_control_volume_mod.F90 !looks like only allocation differences (but many of them)
metagraph_mod.F90  !looks like only allocation differences (but many of them)
dof_mod.F90 !looks like only allocation differences (but many of them)
vertremap_mod.F90
namelist_mod.F90 
dp_mapping.F90
advect_tend.F90
native_mapping.F90 
test_fvm_mapping.F90
# Some stuff to be aware of

molecular diffusion is not being tested in CAM-SIMA            