**Thanks to mrfixpl for creating the AA button:**
https://github.com/mrfixpl/mib2-porsche-androidAuto-icon/tree/main/custom/30

# Install AA button fix
M.I.B will check FW train before copying files over.

![SCREENSHOT_(Sdl_7DD2(Tg;Sgi))_TIME_2000_01_01_00_00_00_GEOCOORD_LAT_48 762_LONG_11 425_4191098_Nr_3](https://user-images.githubusercontent.com/98130152/174076513-626cffba-09f7-49fc-843b-9aa4b07fa289.png)

## Before:

![image](https://user-images.githubusercontent.com/98130152/174076625-797a49ee-c4c3-4d88-8419-9586d92501e3.png)

## After
![image](https://user-images.githubusercontent.com/98130152/174076710-4f1f0f71-e984-4be0-ba44-04272cd16909.png)

# Known limitations
1. There is no "click" animation like on the other buttons
2. On some FW versions the color of the button is slightly off. This is cause by some kind of overlay in GUI.
   This is not cause by the button image itself.

# Behind the scenes

Button image location on unit: `/net/mmx/mnt/app/eso/hmi/lsd/images/30/3000087.png`

Manual copy command:
```
mount -uw /net/mmx/mnt/app
cp -r /net/mmx/fs/sda0/mod/3000087.png /net/mmx/mnt/app/eso/hmi/lsd/images/30/3000087.png
```
![3000087](https://user-images.githubusercontent.com/98130152/174077945-37404943-9e8d-442b-b158-59e3cf8d4344.png)
