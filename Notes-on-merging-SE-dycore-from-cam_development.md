Commands to setup code made:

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

./bin/git-fleximod update #Izumi only
./bin/git-fleximod update
```
* Create low resolution test


```
cd cime/scripts
./create_test --output-root /scratch/cluster/pel ERP_Ln9.ne5pg3_ne5pg3_mg37.QPC6.izumi_nag.cam-outfrq9s_se_cslam 
```
