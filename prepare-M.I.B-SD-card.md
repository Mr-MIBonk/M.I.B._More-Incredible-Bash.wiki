Extract all files of the M.I.B. download - always get latest version - to the root directory of a clean SD-Card (FAT32 formatted is requirement)
* Make sure that your SD card is not write protected.
* Patched IFS-stage2 images have to be placed on the SD card in the folder /patches
* Pre-patched (CP, FEC and VCRN) ifs-root-stage2 images can be found for all recent MHI2 FW versions: [mib.mibsolution.one](mib.mibsolution.one)
* You only have to copy the folder(s) you need for your car(s) - e.g. /patches/MHI2_ER_SKG13_P4526_MU1440_PATCH
* If you copy all patches to SD card, M.I.B will outomatically select the right one based train, MU and ifs-root-stage2 file checksum.
* All patches are prepared in the right way, so that the tool can use them right away

In case you want to use your own patches (not recommended) - ask us first to help you:  
* For each SW-train a seperate folder is needed e.g. /patches/MHI2_ER_SKG13_P4526_MU1440_PATCH
* The folder has to contain the patched ifs-root-stage2 image with the following naming syntax:
* "MU-version"-ifs-root-part2-"image start address in hex within RCC"-"image length in hex" --> e.g. MU1440-ifs-part2-0x00ba0000-1C06F300.ifs 
* image length is on byte 0x20 position 04-07 in little Endian of the original ifs-root-stage2 image (e.g. fresh from FW update)
* addfec.txt with the FECs you want to add to your FecContainer.fec and stock ExceptionList.txt. Get these from any of the other prepared patch folder.