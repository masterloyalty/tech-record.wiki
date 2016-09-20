I found the best desktop in linux is wmaker, which is a little old but useful. With it, your system can be very light weight but with GUI. You can do all the things in it as in other modern GUIs(Gnome, KDE, eth.) and keep your system clean and save many resources. Then I'll introduce how to build such a system.

# Remote Wmaker With VNC  

Suppose the target system is ubuntu 14.04, I'll do the following steps:  
1. Install the base system without GUI; Install ssh server and open 22 port.   
2. Install wmaker and tightvncserver: `sudo apt-get install wmaker tightvncserver`  
3. Test vncserver for the first time: `vncserver`  
4. Kill vncserver process: `vncserver -kill :1`  
5. Modify xstartup under $HOME/.vnc:   
  `mv ~/.vnc/xstartup ~/.vnc/xstartup.bak`  
  `nano ~/.vnc/xstartup`  
Add the follow content to the file xstartup  
  `#!/bin/bash`  
  `xrdb $HOME/.Xresources`  
  `wmaker &`
6. Make $HOME/.vnc/xstartup executeable: `chmoe +x ~/.vnc/xstartup`  
7. Generate ~/.Xresources: `touch ~/.Xresources`  
8. Recreate vncserver process `vncserver -depth 24 -geometry 1024x768`, and you can use vnc to connect to the vncserver.  
9. You can also make vncserver daemons followed by references.

After base GUI desktop installed, you need to add some tools:  
[[Install urxvt]]

References:  
[[How to Install and Configure VNC on Ubuntu 14.04 | https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-14-04]]  
[[How to Install and Configure VNC on Ubuntu 16.04 | https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-16-04]]

# Native WMaker with WDM XORG
I want to use clean system, so I wont install gdm, xdm or kdm. I'll use xorg and wdm  
First install xorg: `sudo apt-get install wmaker xserver-xorg xfonts-base xdb-data`  
Then: `sudo apt-get install wdm`  
At last, you can input `startx` to start wmaker.  

References:  
[[WindowMaker clone de l'interface de NeXT Step basé sur GNUStep | https://doc.ubuntu-fr.org/windowmaker]]