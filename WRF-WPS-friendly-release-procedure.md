```
git clone https://wrf-model@github.com/wrf-model/WRF WRFV3/
cd WRFV3
git tag -a V3.9_friendly_1 -m "Version 3.9 Friendly Release 1"
git push --tags
cd ..
git clone https://wrf-model@github.com/wrf-model/WPS
cd WPS/
git tag -a V3.9_friendly_1 -m "Version 3.9 Friendly Release 1"
git push --tags
cd ..
tar -cf WRFV3_V3.9_friendly_1.tar WRFV3/
gzip WRFV3_V3.9_friendly_1.tar
tar -cf WPS_V3.9_friendly_1.tar WPS/
gzip WPS_V3.9_friendly_1.tar
scp *friendly* kavulich@galaxy.mmm.ucar.edu:/web/htdocs/wrf/tmp/friendly/
```

Notes:

 - The "-a" in the git tag message makes this an "annotated" tag, which means it has a descriptive message attached to it. In this case, I just made the message "Version 3.9 Friendly Release 1" for both.
 - I checked these out as "wrf-model", so it wouldn't have my name attached to it.
 - If people, but some miracle, actually contribute back changes on top of this code, let me know and I can pretty easily transfer it properly to a branch. We don't want to create a branch now in case multiple people contribute code back; we would want these on separate branches anyway.
