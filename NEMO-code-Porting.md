# DRAKKAR NEMO: from 3.6 to 4.0beta
## list of f90 files in NEMODRAK_3.6:
| Module | comment | status |
|:-------|:--------|:------:|
| ./OPA_SRC/DOM/domzgr.F90 | Treat particular case of ORCA2.L31 and ORCA2.L46. In NEMO4 this patch for ORCA2 disappear and must be reported in the `domain_cfg.nc` file |domain_cfg |     
| ./OPA_SRC/DOM/dtatsd.F90 |  Separate ts for initial condition and restoring. Replace namtsd by namtsd_drk. Check compilation with agrif (checked OK!)  | OK|     
| ./OPA_SRC/DOM/domain.F90 | Read namdom_drk for `cn_dirout`, differenciate restartdir in and out, linked with the drakkar restart strategy. Remove useless key_agrif checking. | OK |     
| ./OPA_SRC/DOM/dommsk.F90 | Allow for shlat2D. Add namlbc_drk namelist block.  Remove useless key_agrif testing. Report changes for specific config  in usrdef_fmask.F90 | OK|   
| ==> *OCE/USR/usrdef_fmask.F90* | Add mask modification for ORCA025 configuration | OK|    
| ./OPA_SRC/DOM/domhgr.F90 |Reduce Torres strait to 10 km for ORCA025. This change should be reported in `domain_cfg.nc` |domain_cfg |     
| ./OPA_SRC/ZDF/zdftke.F90 | (1) change background under ice. (2) Change surface bdy condition under ice (decrease rn_ebb).. |?? |     
| ./OPA_SRC/ZDF/zdftmx.F90 |improved management of the input files. (remove hard coded name and replace by sn_xx in namelist). This module and parameterization dissapear in NEMO4, and is replaced by Delavergne param in `zdfiwm.F90` |KO |     
| ./OPA_SRC/IOM/in_out_manager.F90 |declare `cn_dirout` variable for model output directory | OK|     
| ./OPA_SRC/IOM/iom_rstdimg.F90 |no more dimg in NEMO4 |KO |     
| ./OPA_SRC/IOM/iom.F90 | Allow for file id with 4 digit in xios xml files. Also add new ids related to sections and intermember occiput output | OK|     
| ./OPA_SRC/IOM/restart.F90 | Change name of restart_oce files (in order to be ready for next segment) | OK|     
| ./OPA_SRC/TRA/trabbl.F90 |Implement ln_kriteria for the activation of bbl. In NEMO4, additional test on gdept ?? |OK |     
| ./OPA_SRC/TRA/tradmp.F90 |Drakkar customization (AABW mask, local patch for restoring etc...). In NEMO4, all is setup in resto.nc  |resto.nc |     
| ./OPA_SRC/DIA/diadimg.F90 |No more dimg in NEMO4 |KO |     
| ./OPA_SRC/DIA/diawri.F90 | | |     
| ./OPA_SRC/DIA/diawri_dimg.h90 |no more dimg in NEMO ! |KO |     
| ./OPA_SRC/LBC/mppini.F90 | | |     
| ./OPA_SRC/LBC/mppini_2.h90 | | |     
| ./OPA_SRC/LBC/lib_mpp.F90 | | |     
| ./OPA_SRC/SBC/shapiro.F90 |New module used for smoothing fields in ssr procedure. | |     
| ./OPA_SRC/SBC/sbcblk_core.F90 | | |     
| ./OPA_SRC/SBC/sbcrnf.F90 | | |     
| ./OPA_SRC/SBC/sbcssr.F90 |(1) Use of filtered model fields in the relaxation term, need shapiro (2) fade out relaxation in the vicinity of the coast. (3) local modification of ssr  |Porting |     
| ./OPA_SRC/SBC/sbcice_lim.F90 | | |     
| ./OPA_SRC/BDY/bdyini.F90 | | |     
| ./OPA_SRC/nemogcm.F90 | print step timing, change error flag and end message | OK|     
| ./OPA_SRC/timing.F90 |increase one digit in output format (f12.3 --> f13.3) |OK |     
| ./OPA_SRC/stpctl.F90 |Format i8 ( Ok in nemo4), print every 10 instead of nwrite. Back to std version. nwrite used for this in the namelist |OK |     
| ./LIM_SRC_2/limdmp_2.F90 | | |     
| ./LIM_SRC_2/limwri_dimg_2.h90 |no more dimg in NEMO |KO |     
| ./LIM_SRC_2/limrst_2.F90 | | |     
| ./LIM_SRC_2/iceini_2.F90 | | |     
| ./TOP_SRC/trcrst.F90 | | |     
| ./TOP_SRC/trcnam.F90 | | |     
| ./LIM_SRC_3/limwri_dimg.h90 | | |     
| ./LIM_SRC_3/limrst.F90 | | |     
| ./SAS_SRC/nemogcm.F90 | | |     
| ./SAS_SRC/diawri.F90 | | | 



