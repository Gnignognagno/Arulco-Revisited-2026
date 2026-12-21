# Arulco-Revisited-2026
An update for the Jagged Alliance 2 1.13 mod Arulco Revisited by JAsmine and Beka. 
The mod has been patched to work with the V6 1.13 release (https://github.com/1dot13/source/releases#release-v6), please report any bug found.

link to the original version thread:
https://thepit.ja-galaxy-forum.com/index.php?t=msg&th=19441&start=0&

Included are AR variants with items mods
- AR-AIM uses the AIMNAS items from https://github.com/tais/aimnas-items/
- AR-SDO uses the Stock Data Overhaul from https://github.com/LatZee/SDO 
AR-SDO is an early release and needs more testing

HOW TO INSTALL:

- paste files to folder with JA2 1.13 installed
- open ja2.ini and scroll to the vfs_config section
- paste the following:

VFS_CONFIG_INI = vfs_config.AR.ini

- add a ";" before this line:

VFS_CONFIG_INI = vfs_config.JA2113.ini

KNOWN ISSUES:
- sometimes unloading guns looted from sectors will produce wrong items such as heads
- the "hunt down or help Angel and Maria flee Arulco" quest (introduced by 1.13) has been disabled because I can't be arsed to fix it
- AR-AIM has some placeholder items here and there
