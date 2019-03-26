## Problem 1
The problem happened to be that gcphone was in ESX folder with esx_addons_gcphone. Moved gcphone to main resources folder and everything works fine.

## Problem 2
You need to start gcphone and esx_addons_gcphone BEFORE all addons jobs :
gcphone => in "server-data/resources/"
esx_addons_gcphone => in "server-data/resources/[ESX]"

```
start gcphone

###### Jobs ######
start esx_service
start esx_mecanojob
start esx_lscustom
start esx_truckerjob
...
```