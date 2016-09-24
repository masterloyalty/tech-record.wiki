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

# Fonts
Linux default fonts is ugly. I searched many articles and found the best method at last：  
1. Modify /etc/fonts/conf.d/50-user.conf. Switch `deprecated="no"` for ~/.fonts.conf  
2. Create .fonts.conf at user's home directory and add the following content to it:  
`<fontconfig>`  
`   <match target="pattern">`  
`      <test qual="any" name="family">`  
`         <string>serif</string>`  
`      </test>`  
`      <edit name="family" mode="prepend" binding="strong">`  
`         <string>Ubuntu</string>`  
`         <string>WenQuanYi Micro Hei</string>`  
`         <string>AR PL UMing CN</string>`  
`         <string>AR PL ShanHeiSun Uni</string>`  
`         <string>Bitstream Vera Serif</string>`  
`         <string>DejaVu Serif</string>`  
`         <string>AR PL UKai CN</string>`  
`         <string>AR PL ZenKai Uni</string>`  
`      </edit>`  
`   </match> `  
`   <match target="pattern">`  
`      <test qual="any" name="family">`  
`         <string>sans-serif</string>`  
`      </test>`  
`      <edit name="family" mode="prepend" binding="strong">`  
`         <string>Ubuntu</string>`  
`         <string>WenQuanYi Micro Hei</string>`  
`         <string>Bitstream Vera Sans</string>`  
`         <string>DejaVu Sans</string>`  
`         <string>WenQuanYi Zen Hei</string>`  
`         <string>AR PL UMing CN</string>`  
`         <string>AR PL ShanHeiSun Uni</string>`  
`         <string>AR PL UKai CN</string>`  
`         <string>AR PL ZenKai Uni</string>`  
`      </edit>`  
`   </match> `  
`   <match target="pattern">`  
`      <test qual="any" name="family">`  
`         <string>monospace</string>`  
`      </test>`  
`      <edit name="family" mode="prepend" binding="strong">`  
`         <string>WenQuanYi Micro Hei Mono</string>`  
`         <string>Bitstream Vera Sans Mono</string>`  
`         <string>DejaVu Sans Mono</string>`  
`         <string>WenQuanYi Zen Hei</string>`  
`         <string>AR PL UMing CN</string>`  
`         <string>AR PL ShanHeiSun Uni</string>`  
`         <string>AR PL UKai CN</string>`  
`         <string>AR PL ZenKai Uni</string>`  
`      </edit>`  
`   </match> `  
`</fontconfig>`  

References:  
[[能够让Ubuntu完全显示文泉驿微米黑字体的字体配置文件 | http://bachue.is-programmer.com/posts/21850.html]]