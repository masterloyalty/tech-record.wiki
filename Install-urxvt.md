Install urxvt is simple, but find a beautiful config is hard. The best practive is recorded as follows:  
1. Install urxvt: `sudo apt-get install rxvt-unicode`  
2. Edit ~/.Xdefaults, put the following contents in it. 
 
    !! RXVT setting
    Rxvt.background:black
    Rxvt.foreground:gray60
    Rxvt.colorBD:yellow
    Rxvt.colorUL:green
    Rxvt.cursorColor:red3
    Rxvt.color0:black
    Rxvt.color1:red3
    Rxvt.color2:springgreen
    Rxvt.color3:wheat3
    Rxvt.color4:navy
    Rxvt.color5:magenta4
    Rxvt.color6:steelblue1
    Rxvt.color7:gray85
    Rxvt.color8:gray10
    Rxvt.color9:orangered2
    Rxvt.color10:chartreuse3
    Rxvt.color11:lightgoldenrod2
    Rxvt.color12:skyblue1
    Rxvt.color13:pink1
    Rxvt.color14:lightblue1
    Rxvt.scrollBar:False
    Rxvt.saveLines:3000
    Rxvt.font:xft:DejaVu Sans Mono-14,xft:,WenQuanYi Zen Hei-14
    Rxvt.boldFont:xft:DejaVu Sans Mono-14:Bold,xft:,WenQuanYi Zen Hei-14:Bold
    Rxvt.menu:/etc/X11/rxvt.menu
    Rxvt.preeditType:Root