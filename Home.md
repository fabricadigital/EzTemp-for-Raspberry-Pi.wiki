Air temperature and relative humidity are very common parameters that need to be measured. We've been using the well-known DHT22 but we find it very innacurate as well as unstable.

Also, Raspberry Pi doesn't come with a built-in ADC, and using analog sensors isn't easy.

That's why we've created EzTemp! :)

With EzTemp you get a professional relative humidity sensor by Honeywell and an accurate thermistor that you can read using your UART pins on Raspberry Pi, your PC or any other serial-capable device.

![EzTemp image](http://fabricadigital.org/wp-content/uploads/SENS-015-021.jpg)

You just send a 1-byte command to the EzTemp and it will take readings of humidity, temperature and an external signal you connect. EzTemp will send the data back through the serial port. 

# Features

EzTemp features a professional-grade Honeywell HIH5030, 3% accurate from 11-89% RH (7% at 0-10% and 90-100%), as well as a 10kOhm 1% thermistor. Sensors are read by a precision 12-bit SAR ADC. You can also connect an external sensor to the ADC to use it on Raspberry Pi.

![EzTemp connection](http://fabricadigital.org/wp-content/uploads/SENS-015-031.jpg)

# Open-Hardware

![Open-Source Open-Hardware](http://fabricadigital.org/wp-content/uploads/opensource-openhardware.png)

We're open-hardware fans. EzTemp is open-hardware and all sources are on GitHub. Schematics, Layout, BOM and firmware are available for anyone to see, modify and create their own designs.

# Get one!

You can [get an EzTemp on Tindie](http://fabricadigital.org/productos/eztemp-sensor-de-temperatura-y-humedad-para-raspberry-pi/).

