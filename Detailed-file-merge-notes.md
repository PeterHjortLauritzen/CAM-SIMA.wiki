#  Files with science changes

fvm_mod.F90                 
       
     

 

         
    


control_mod.F90                  
element_mod.F90              
fvm_reconstruction_mod.F90  
interpolate_mod.F90  
prim_advance_mod.F90 # did line-by-line check of vertical_remap (variable name change and remove lcp_moist)    
schedule_mod.F90
coordinate_systems_mod.F90       
fvm_analytic_mod.F90         
gbarrier.c                  
ll_mod.F90           
prim_advection_mod.F90  
spacecurve_mod.F90
cube_mod.F90                     
fv_mapz.F90                  
gbarrier_mod.F90            
mass_matrix_mod.F90  
prim_driver_mod.F90     
thread_mod.F90
derivative_mod.F90               
fvm_consistent_se_cslam.F90  
gbarriertype_mod.F90        
mesh_mod.F90         
prim_init.F90           
time_mod.F90
dimensions_mod.F90               
fvm_control_volume_mod.F90   
global_norms_mod.F90        
metagraph_mod.F90    
prim_state_mod.F90      
vertremap_mod.F90
dof_mod.F90                      
fvm_mapping.F90              
gridgraph_mod.F90           
namelist_mod.F90     
quadrature_mod.F90      
viscosity_mod.F90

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
- still need to rename nu_s -> nu_t

## dp_coupling.F90

- lots of changes need to be merged!
- for now just outcommented ```lcp_moist``` code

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

# Some stuff to be aware of

molecular diffusion is not being tested in CAM-SIMA            