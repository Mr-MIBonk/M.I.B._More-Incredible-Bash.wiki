ℹ️ This bug is fixed on current M.I.B versions and ifs-root-stage2 patches available since April 2020

⚠️ Always get [latest M.I.B](https://mib.mibsolution.one/) version before patching.

# Is my unit effected?<br />
ℹ️ ⚠️**Please note:** This is not limited to M.I.B - many "experts" also use/used this method!<br />
ℹ️ Mainly Audi units seem to be effected, but we also have seen VW.<br />
* Your unit was **patched before April 2020**?
* Most likely EL (ExceptionList.txt) based patch was used.
* It turned out, that especially on Audi units this kind of patch could cause the unit to freeze up during boot.
* Unit does not react to any button or screen inputs and it is rebooting every 60s.

# My unit is frozen, what can I do?
ℹ️ Unit will freeze up after a cold boot - meaning it is stuck on some screen like, RADIO or settings. No response to touch inputs.<br />
ℹ️ Reboot will occur every 60s.<br />
<br />
Good news, this can be fixed "easily"!<br />
Back when the EL Bug was an issue patching with M.I.B was only possible via putty.<br />
Hence, you still should have your D-Link USB-Ethernet adapter flying around!?<br />

Unit is still accessible via [telnet and uart](https://mibwiki.one/share/e54f0d81-7255-4d5b-99dd-6a54f0a5a58d).<br />
Access unit via Putty and run the following command:<br />
`rm /mnt/efs-persist/FEC/mmx_fec_ids.bin`<br />
<br />
ℹ️ **Please note:** After reboot you have about 50s to enter shell and run this command<br />
⚠️ To fix this issue permanently you have to move from EL to FecContainer.fec based patch<br />

# Switch to FecContainer.fec based patch

To permanently fix this issue you have to replace the custom EL with the stock one and edit the FecContainer.fec. Most of the patches available before April 2020 had already a FEC patch included, so applying a new ifs-root-stage2 is not required in most cases.<br />

Use M.I.B and run the following command to replace EL with stock version (BUG free) and edit FecContainer.fec:<br />  
![add_feccontainer](https://user-images.githubusercontent.com/98130152/174430519-f32881bc-3925-474f-8f64-d030b0d16364.png)<br />  
run "Add new FEcs to FecContainer.fec"

