You can update the firmware of the EzTemp from your Raspberry Pi.

To do that, you will need:

* A Raspberry Pi with internet connection.
* The EzTemp, obviously.
* Female wires to connect the EzTemp to the Pi.
* A jumper to short-circuit pins (or an extra F-F wire).

(1) Connect your EzTemp and turn on the Pi.

(2) Open the shell. Download and run the updater script in a folder you have write permission:

`wget https://github.com/fabricadigital/EzTemp-for-Raspberry-Pi/raw/master/software/ezupdate.py`

`python ezupdate.py`

It will download the files needed for upgrading the EzTemp.

(3) When prompted, you need to remove power from your EzTemp, short-circuit pins EN and 3.3V on P2 using a jumper, and power it again. Press any key.

Now your EzTemp is being updated. Depending on your firmware version, it might trigger an error. If this happens, the script will try to recover from it downloading a new firmware image and reprogramming it, and you will need to repeat the step (3).

If everything went well, you now have your EzTemp up-to-date! :)