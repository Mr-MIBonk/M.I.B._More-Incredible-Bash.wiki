# 0 - Start reading here if you are completely new to the topic

**M.I.B** stands for - **More Incredible Bash** <br />
A coding and script collection running in [**GEM** - **Green Engineering Menu**](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/GEM---Green-Engineering-Menu) - which enables you to do some fun stuff on your MHI2 unit.<br />
## [Which MIB2 units are supported by M.I.B ](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Which-MIB2-units-are-supported%3F)

## :information_source:**Bricking your unit is impossible while using M.I.B.**:information_source:<br /> <br />
Worst case that can happen while using M.I.B is, that you have a power failure during flashing. <br />
Therefore, **always connect external power while flashing**. <br />

## ⚠️ Trouble shooting ⚠️

### 1. Bad SD card, missing or corrupted files or even damaged file systems
* Make sure your SD card and files are OK.
* Take a 2nd SD card and recreate it if any strange issues pop up. <br />

:information_source: This is out TOP 1 issue. Many SD cards are BAD!<br />

### 2. Provide M.I.B backup and LOG files in case of issues
:warning: ALWAYS be prepared to share a zipped version of your backup and LOG from M.I.B SD card if you have an issue and [need help](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Get-help).<br />
:information_source: Share LOG directly with placing your request for support. Backup on request.<br />
* Backup folder: M.I.B SD /backup/<br />
* LOG folder: M.I.B SD /backup/logs/<br />
![image](https://user-images.githubusercontent.com/98130152/178121656-0919d0b0-59e9-4527-8316-9dc3332ebebc.png)<br />
![image](https://user-images.githubusercontent.com/98130152/178121645-ea5e1615-17a8-4c0d-8dc5-6932dcfd6806.png)<br />

### 3. Unit not responding - black screen - after reboot
* Sadly, a VAG issue. On very rare occasions the unit can get stuck in an undefined state after reboot<br />
* Pull fuse or disconnect car battery to get unit back up and running<br />

### 4. No input possible to screen
* You get some screen, but you are not able to input anything
* this can gave several - not so good - reasons
* follow 2. and [get help](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Get-help)

### 5. No input possible to screen + 60s reboots of unit
* Most likely Unit was patched before early 2021 - EL BUG
* Follow this guide - [Fix ExceptionList BUG](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/ExceptionList-BUG)

### 6. Unit lost power during flash
* Not nice, but also not bad
* Can be recovered
* follow 2. and [get help](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Get-help)

# I - Prepare M.I.B SD card

## Youtube videos

:information_source: Even though these videos are brand specific the general process is very similar.<br />
GUI will differ as well as button combinations for [hidden menus](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations).<br />
:warning: Keep in mind that these videos might be out of date over time with new M.I.B versions coming available. Therefore, always read the text below as well. General installation process will not change.

### AUDI
Video guide for Audi available showing the overall process:<br />
[![image](http://img.youtube.com/vi/eAQgzYlnSrA/0.jpg)](https://www.youtube.com/watch?v=eAQgzYlnSrA)

### Porsche
Video guide for Porsche available showing the overall process:<br />
[![image](http://img.youtube.com/vi/-MBCakNl7Dw/0.jpg)](https://www.youtube.com/watch?v=-MBCakNl7Dw)

## 1. Download latest M.I.B version:

:information_source: Always check for latest M.I.B [release](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/releases)

![grafik](https://user-images.githubusercontent.com/98130152/173429464-dfb4c52d-99cd-4f69-8c7f-62091251067e.png)

### Download latest patch collection:
:information_source: You might also want to get latest [patch collection ](https://mib.mibsolution.one)<br />
![image](https://user-images.githubusercontent.com/98130152/173449188-c3ebf037-d4ed-43e1-a35a-40c42d1811c5.png)<br />
⚠️ mibsolution.one can be very slow - use [this solution](https://mibwiki.one/share/99dda9a7-06e2-4673-a5df-2ea7e0eb18cb) to get faster downloads<br />

## 2. Open zip archive:

![grafik](https://user-images.githubusercontent.com/98130152/173429715-14a8ff4c-eece-4b20-bcb5-cf3e6f775af9.png)

![grafik](https://user-images.githubusercontent.com/98130152/173429637-5e592be6-46a3-4dab-a470-c14ce9b345c6.png)

## 3. Prepare SD card
:information_source: SD card with min. 4GB is required

:warning: **Do not use microSD card**, only full seize.

![grafik](https://user-images.githubusercontent.com/98130152/173999331-cd5ca75e-af2b-4292-8151-f3bd526ca777.png)

:warning: **Format SD with FAT32** - other file systems will not work with M.I.B

![grafik](https://user-images.githubusercontent.com/98130152/173432116-074cfb31-6614-4348-9fd7-57d542429647.png)

:information_source: **Always freshly format SD** and make sure you select a good one. Most issues after this point are related to bad SD cards or broken files/filesystem!

:heavy_exclamation_mark: Do NOT put SD in write protected mode!

## 4. Unpack content to SD card:

:warning: metainfo2.txt has to be copied to root level of SD card

![grafik](https://user-images.githubusercontent.com/98130152/173430365-05bbac51-31eb-4ad0-a6dc-66d3c1337fdb.png)

![grafik](https://user-images.githubusercontent.com/98130152/173430275-c24010ba-07b5-45f4-86b2-2ae13d66d671.png)

### Add patch files:

:information_source: You can unpack all patches or just the one for your specific FW.

M.I.B will **automatically** select the right one!

![image](https://user-images.githubusercontent.com/98130152/173449627-a53777da-7d52-458b-82d9-1b195b3f9a2c.png)

![image](https://user-images.githubusercontent.com/98130152/173450162-0026722e-15ff-46d7-ab31-54e4304fb2e9.png)

## 5. Insert SD card into your MHI2 unit

:information_source: Use SD1 slot - left one on unit

![grafik](https://user-images.githubusercontent.com/98130152/173432527-6a27e8a6-dd5f-4a09-a03f-27eaaf21eda0.png)

# II - Install M.I.B

In detail the installation process is different on all brands due to slightly different design of the graphical user interface.
However, the main steps are always the same and very similar.

:warning: Before continuing make sure your car battery is fully charged and you have external power supply ready <br />
:information_source: You do not have to turn ignition on for operating MIB2 unit and using M.I.B.<br />
Just power MIB2 unit on - press and hold power button. 

Each brand and also certain train versions have their own [key combinations](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations) to enter "hidden" menus.

## Start installation

### Automatic install (recommended)

`Swdlautorun.txt` in root will trigger an automatic installation of M.I.B without further user interaction.<br />
ℹ️ This function is **deactivated** by default.<br />
<br />
To enable automatic install rename `_Swdlautorun.txt` to `Swdlautorun.txt`<br />
![image](https://user-images.githubusercontent.com/98130152/181375963-0778604b-fb78-405a-b7c3-42c05298cfca.png)

ℹ️ Installation will start within 60s after plugging in SD card. Unit will reboot into FW update (SWDL) mode.<br />
The unit might briefly display a message on screen notifying you that the system is not (yet) ready for installation or is preparing installation.<br />
This is normal, just wait for the reboot.<br />
⚠️ Do NOT remove SD card

Screen layout and message will differ between MHI2 brands - on SKODA it looks like this:<br />
![image](https://user-images.githubusercontent.com/98130152/181376555-7d6c7f84-9e48-4fb0-bff5-72887a3cfb81.png)


### Manual install (old)
1. Enter Service Mode Menu/Red Engineering Menu (REM)
2. Select Software Update
3. Select installation source --> SD card (SD1) (--> select Standard) --> select "M.I.B. Launcher V1.0"
4. Only one package will be updated --> Launcher Y
5. **Start Update**

| VW | SKODA | SEAT |
|---|---|---|
| ![grafik](https://user-images.githubusercontent.com/98130152/173442952-b2281d0f-3d84-4ec7-8a55-7ea5e60c9531.png) | ![grafik](https://user-images.githubusercontent.com/98130152/173442976-fdae77b5-5e26-435c-a17e-d8b14851eb13.png) | ![grafik](https://user-images.githubusercontent.com/98130152/173442994-31a0963f-68d3-4a2a-a6f2-0f6e406fc385.png) |
| ![grafik](https://user-images.githubusercontent.com/98130152/173443188-0b95b8de-991d-4237-bfd9-6290e3656ea4.png) | ![grafik](https://user-images.githubusercontent.com/98130152/173443204-5e723776-320d-4cba-a319-60bafcb25f8b.png) | ![grafik](https://user-images.githubusercontent.com/98130152/173443225-74213c84-7ff0-4553-8112-ae0fbb87297b.png) |

| PORSCHE | AUDI | BENTLEY |
|---|---|---|
| ![grafik](https://user-images.githubusercontent.com/98130152/173443789-b84b88db-8c1c-45f9-b57b-d02f7faea59f.png) | ![grafik](https://user-images.githubusercontent.com/98130152/173444540-f9eb6734-0ab8-4f67-bb2e-76e7f6ae83c9.png) |   |
|   |   |   |

## Unit will reboot three times
Screen will go black and you will see the boot screen, as well as some update relates screens for a while. <br />
Overall process will take about 5-10 minutes. <br />
Basic unit backup will already be created during installation of M.I.B. <br />

After installation is finished you will see a summary of the installed packages, all completed will be marked Y(es) (only Launcher in case of M.I.B install).
1. Go back on that screen/exit the screen.
2. The next Screen will present something like this: "Start diagnostic tester: Main unit/version...".
3. **Press CANCEL**

:information_source: You might notice a Software Version Management Error (SVM) in 5F via OBD after M.I.B is installed. Remove it by running ["SVM fix" function](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/GEM---Main-M.I.B-functions#svm-fix) in M.I.B

# III - Enter Green Engineering Menu (GEM) to run M.I.B

After M.I.B installation is finished and the unit has booted up you have to enter GEM.

:information_source: Please note: GEM needs a moment after cold boot of unit to be accessible - up to 5 minutes are normal

Use the GEM [key combinations](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations) valid for your unit to enter GEM.

Depending on your car brand and model navigation in GEM can differ:
* AUDI: Most Audi utilize controls in center console to navigate and selsct
* Touch screens: All cars with touch screen use the screen for navigation<br />
![image](https://user-images.githubusercontent.com/98130152/178123777-8b7d6422-49da-43f6-8219-2d389e9dc6dc.png)

# 1. Select =>m.i.b.<= from GEM menu

![grafik](https://user-images.githubusercontent.com/98130152/173447457-c4174b4a-2fd8-4127-ba17-996f3a3155d6.png)

# 2. Run backup
ℹ️ Basic backup is run during M.I.B installation. This backup function will extend the backup with additional files.
![grafik](https://user-images.githubusercontent.com/98130152/173447593-99c5808a-6ac8-4f65-99b1-4640676b526f.png)

# 3. Do stuff :smirk:

Most likely, you want to patch your unit to enable new FECs or do some fun stuff?!<br />
**Explore M.I.B GEM and use what you need and check M.I.B functions in this Wiki.**

To patch, enable CarPlay and AndroidAuto and add FECs (new maps) go to this screen and run 
![image](https://user-images.githubusercontent.com/98130152/173599378-83555ddf-ff05-40db-ab47-1c3182ab5a48.png)

![grafik](https://user-images.githubusercontent.com/98130152/173447954-d06d66a9-9022-4aa4-87d9-92e125d545c6.png)
