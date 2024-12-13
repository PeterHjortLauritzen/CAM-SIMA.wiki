Commands to setup code:

* Create fork for CAM-SIMA:

Steps to Fork a GitHub Repository

1. Navigate to the Repository: https://github.com/ESCOMP/CAM-SIMA/tree/development
2. Click the “Fork” Button
	1.	In the top-right corner of the repository page, you’ll see a “Fork” button.
	2.	Click on the Fork button.

* Create branch and check out externals

```
git clone https://github.com/PeterHjortLauritzen/CAM-SIMA CAM-SIMA-dycore-update
cd CAM-SIMA-dycore-update/
git remote add ESCOMP https://github.com/ESCOMP/CAM-SIMA
git fetch --tags ESCOMP
git checkout --track origin/development
git checkout -b CAM-SIMA-dycore-update
git push -u origin CAM-SIMA-dycore-update

module load lang/python/3.11.5 #Izumi only
./bin/git-fleximod update
```
* Create low resolution test

```
cd cime/scripts
./create_test --output-root /scratch/cluster/pel SMS_D_Ln9.ne5pg3_ne5pg3_mg37.FKESSLER.izumi_gnu.cam-outfrq_se_cslam 
```
Since FKESSLER did not work I used FHS94:
```
./create_test --output-root /scratch/cluster/pel/CAM-SIMA-FHS94 SMS_D_Ln9.ne16pg3_ne16pg3_mg17.FHS94.izumi_gnu.cam-outfrq_se_cslam
```


Altered ```user_nl_cam``` for more debug info:

```

```

I also set up a reference case with cam_development, however, it did not work with ```outfrq_se_cslam``` so I used:

```
./create_test --output-root /scratch/cluster/pel/test2 SMS_D_Ln9.ne5pg3_ne5pg3_mg37.FKESSLER.izumi_gnu.cam-outfrq9s
```
by reviewing supported test configurations:
```
cime_config/testdefs/testlist_cam.xml
```

Since FKESSLER did not work I used:
```
./create_test --output-root /scratch/cluster/pel/cam_development-FHS94 SMS_D_Ln9.ne16pg3_ne16pg3_mg17.FHS94.izumi_gnu.cam-outfrq9s
```


Altered ```user_nl_cam``` for more debug info:

```
mfilt=1,1,1,1,1,1
ndens=1,1,1,1,1,1
nhtfrq=1,1,1,1,1,1
write_nstep0=.true.
inithist='ENDOFRUN'
interpolate_output  =  .true.,  .true., .true., .false., .false., .true.,  .true.,.false.,.false.,.true.
interpolate_nlat    =     192,     192,    192,     192,     192,     192,   192 ,   192 ,   192 ,   192
interpolate_nlon    =     288,     288,    288,     288,     288,     288,   288 ,   288 ,   288 ,   288
se_statefreq        =  1
se_statediag_numtrac = 99
```