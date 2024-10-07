* Download and install [Display Driver Uninstaller (DDU)](https://www.guru3d.com/download/display-driver-uninstaller-download/)

It's a tool you use in Safe Mode to completely uninstalling drivers when 
* Upgrading Drivers / Switching
* Switching to a new GPU
 
It removes registry entries and files to make sure there are no conflicts or older settings making a mess of new driver installations. 

So lets run it down on how to do it correctly
  
1. Run Display Driver Uninstaller (DDU) in safe mode
1. Uninstall any old gpu drivers. In this case AMD.
1. Reboot and Install [CRT Emudriver & CRT Tools](http://geedorah.com/eiusdemmodi/forum/viewtopic.php?id=295) using the Setup.exe (Then Reboot)
1. Reboot and then install [Radeon Settings control panel](http://geedorah.com/eiusdemmodi/forum/viewtopic.php?id=295) ccc-next64.msi (Reboot Again)

For newer GCN card I would recommend using the [CRT Emudriver & CRT Tools 2.0 beta 15 (Adrenalin 21.5.2 for GCN* cards) for Windows 10 64-bits (Latest Vulcan Driver)](https://discord.com/channels/1195710306077380668/1200112979610443816/1292564701670146068) 

Credit to [psakhis](https://github.com/psakhis) for the updated drivers

**Do not add any resolutions at all from VMMaker or setup any dummy monitor or anything like that.**

* Only add One and Only one resolution to the VideoAMP

This is the main default resolution Windows should be displayed in.
There is no need to add more.
