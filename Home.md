# eNATL60-BLB000 set up

## [namelist Review]

## [namelist_oce](CONFIGS/EXP000/namelist_oce_all.f90) review
 **namrun**
 * automatisation of nn_no, ln_rstart
 * use cn_ocerst_indir and cn_ocerst_outdir  individual segments.
 * ln_clobber = .true. 

 **namdom**
 * rn_hmin = -3. : means 3 model levels as minimum. With partial cell this may be as small as 0.6 to 0.8 m. When tides
will be on, it is likely as this will produce 'drying' of some model cells ( Is it important ? Jerome, Nicolas ?)


 **namsplit**
 * ln_bt_fw : ask information to Jerome ? 
 * ln_bt_nn_auto = .true. ! ==> nn_baro will be chosen automatically, no matter the value in the namelist.
 * rn_bt_cmax = 0.7 ! sound reasonable.
 * nn_bt_flt = 2  ! recommended values for vvl ( Julien Jouanno). It seems that the model blows up with other value


 **namcrs**
 * worth to give a try ??

 **namtsd** 
 * no damping so far, but might be usefull for buffer zones near the BDY's. 
 * Drakkar version allow different files for initial conditions and restoring !

 **namsbc**
 * nn_fsbc =2 !   Camille claims that there are long term differences in LIM3 output for nn_fsbc=1 and greater value

## [namelist_ice](CONFIGS/EXP000/namelist_ice_all.f90) review

## xios xml files review
