If you want the project to be accessible in your LAN, let'say IP: 192.168.X.Y, you need to change the constant.js file

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/constant_file.png?raw=true)
![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/constant_js.png?raw=true)

Change the IP from localhost (127.0.0.1) to your server address in the LAN

Now build and start the container as described in the installation guide.

After the starting of the container the web app should be accessible in your LAN.

The problem is that the context is insecure and thus the login/registration process will not work

You can fix that in Google Chrome by going to "chrome://flags", search for "Insecure origins treated as secure", enable the flag and write in the field your LAN address as described below

![](https://github.com/gio-del/BattistonDeLuciaCurro-swe2/blob/main/.github/wiki/insecure_origins.png?raw=true)

Now everything should work fine.


