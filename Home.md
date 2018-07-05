# eNATL60-BLB000 set up

## [namelist_oce](CONFIGS/EXP000/namelist_oce_all.f90) review
 **namrun**
 * automatisation of nn_no, ln_rstart
 * use cn_ocerst_indir and cn_ocerst_outdir  individual segments.
 * ln_clobber = .true. 

 **namsplit**
 * ln_bt_fw : ask information to Jerome ? 

 **namcrs**
 * worth to give a try ??

 **namtsd** 
 * no damping so far, but might be usefull for buffer zones near the BDY's. 

## [namelist_ice](CONFIGS/EXP000/namelist_ice_all.f90) review

## xios xml files review
