:information_source: **All MHI2(Q) - MIB2 Harman High units are supported by M.I.B**

Naming of MIB2 hardware is different between the VAG brands:

# MIB2 versions

Brand | VW | SKODA | SEAT | AUDI | PORSCHE | BENTLEY 
:--: | :--: | :--: | :--: | :--: | :--: | :--: 
Model | Discovery Pro | Columbus | Navi System Plus | MMI Navigation Plus | Navigation Plus | ❓
Type | MIB2<br />MIB2.5 | MIB2<br />MIB2.5 | MIB2 | MIB2 | PCM4<br />PCM4.1 | ❓
Train  | MHI2_VWG11<br />MHI2_VWG13 | MHI2_SKG11<br />MHI2_SKG13  | MHI2_SEG11 | MHI2_AU<br />MHI2Q_AU | MHI2_POG11<br />MHI2_POG24 | MHI2_BYSUV<br />MHI2_BYG24 

## How to check your train version?

The so called train of your MIB2 unit is required to identify the specific software installed on your unit and provides a couple of basic information about the unit.

![grafik](https://user-images.githubusercontent.com/98130152/173676116-f9cd2602-8e74-4441-b4e2-93c3789a2f83.png)

**Use [key combinations](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/%22hidden-menus%22---key-combinations) to enter Engineering Menu** on your unit and check your train version.

![grafik](https://user-images.githubusercontent.com/98130152/173677109-633cc78e-32e1-408b-836a-ea3a536a5126.png)


# Hardware MHI2

:information_source: FW can be flashed between all markets, with obvious limitations to hardware (e.g. Sirius will not work in EU, DAB not in the US).

Even though MHI2 units are used by various VAG brands and run slightly different versions of software with the main differente being the GUI.
The hardware itself is [absolut identical](https://mibwiki.one/share/93cb3593-256e-44c7-91b8-3b6a68701d6b).

![image](https://user-images.githubusercontent.com/98130152/173668606-0250fd53-ed8e-4057-910a-476283de5a4e.png)<br />
2x SD card slots are standard, the SIM card tray in the middle is optional.<br />
Same goes for DAB as an option on EU market.<br />
US market does have SIRIUS based radio.<br />

## MHI2Q

AUDI has so called MHI2Q units for some of their car models: A4-A5-Q5-Q7<br />
They are widely based on the MHI2 hardware and also build by HARMAN.<br />
ℹ️ **Fully supported by M.I.B**<br />

## HARMAN
Most of the units are directly built by HARMAN.

Label on Harman MIB2 looks like this:
![image](https://user-images.githubusercontent.com/98130152/173669867-3f8dbb49-1462-40c5-aebb-24a6c4239d2a.png)<br />
PN and other numbers are related to brand, car model and FW version.

## AISIN

In ASIA - KT, TW, JP, CN most if not all units are built by AISIN.<br />
Which is not a problem, as they are 1:1 identical hardware and compatible. <br />
EU/US FW can be flashed on them with a slight modification of NAND partitions.

Label on AISIN units is much smaller and differs quite a bit from Harman:<br />
![image](https://user-images.githubusercontent.com/98130152/173671469-e18fe675-d7a2-4641-bd19-9ed37283b298.png)





























































































































































































































































