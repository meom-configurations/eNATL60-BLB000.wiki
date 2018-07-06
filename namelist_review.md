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
 * ln_apr_dyn = .false. !  Do we want atmospheric pressure gradient effect
 * nn_ice_embd = 1 ! I think it is ok with vvl 
 * ln_dm2dc =.true.  ! Yes because we have high vertical resolution near the surface ~ 1m. With no diurnal cycle we miss the night convection and ends up with too warm (and buoyant) surface layers.
 * nn_fwb = 2 ! Check in details the impact ... I use to use 0 here

 **namtra_qsr**
 * ln_traqsr = **.TRUE.** ! I think that we need light penetration. If not, all the solar flux heats the surface layer only and produce a far to warm SST. 
 * ln_qsr_2bd  : 2 band Jerlov law for light penetration. It assumes a constant (space/time) attenuation depth corresponding to clear water for the first band and and an exponential decay for the second band.
 * ln_qsr_rgb : again a 2 band penetration law. First band is the same than in Jerlov law (penetration depth of 0.35 m, constant) But for the second band, the attenuation is computed differently for Red Green and Blue (RGB) as a function of the surface chlorophyll  concentration. (Hence the need for an external file for chlorophyll climatology).

    Although  more realistic, this parametrisation tends to give a warm bias on the SST in period of bloom. Mercator proposed a mix of the 2 schemes (2bd and rgb), mainly based on 2bd, but in which the 2nd band attenuation depth is computed from the chlorophyll concentration (Murtugudde xxxx).  This is already implemented in some ORCA12 drakkar runs, and gave better results.

 **namsbc_rnf**
 * ln_rnf_mouth = **.true.**  ! In general we add and extra vertical mixing where the runoff is applied (as a precip) on the first layer of the model. ==>
 * rn_hrnf = 15 ! we use to have 10m but 15m is OK.
 * rn_avt_rnf = 1.e-3  ! We use to have 2.e-3 [ I think it is better ! ]


## [namelist_ice](CONFIGS/EXP000/namelist_ice_all.f90) review
