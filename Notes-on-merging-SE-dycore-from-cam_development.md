Commands to setup code made:

* Create fork for CAM-SIMA:

Steps to Fork a GitHub Repository

1. Navigate to the Repository
2. Click the “Fork” Button
	1.	In the top-right corner of the repository page, you’ll see a “Fork” button.
	2.	Click on the Fork button.

* Create branch

```
git clone https://github.com/PeterHjortLauritzen/CAM-SIMA CAM-SIMA-dycore-update
cd CAM-SIMA-dycore-update/
git remote add ESCOMP https://github.com/ESCOMP/CAM-SIMA
git fetch --tags ESCOMP
git checkout --track origin/development
git checkout -b CAM-SIMA-dycore-update
git push -u origin CAM-SIMA-dycore-update
```