1.Download linux zip package.  
2.Copy it to /usr/local/xxx  
3.unzip it.  
4.Install libnotify-bin  
5.Change directory to /usr/lib/x86_64-linux-gnu, and do the following things:  
* sudo cp libxcb.so.1 libxcb.so.1.bak
* sudo sed -i 's/BIG-REQUESTS/_IG-REQUESTS/' /usr/lib/x86_64-linux-gnu/libxcb.so.1

That's OK