# How to build and flash

Required:

* [GCC-ARM-Embedded](https://launchpad.net/gcc-arm-embedded)
* [CMake 2.8.9 or newer](https://cmake.org/download/)
* [dfu-util 0.7 or 0.8](http://dfu-util.sourceforge.net)

Put the HackRF in DFU mode and:

    git clone https://github.com/furrtek/portapack-havoc.git
    cd portapack-havoc
    mkdir build
    cd build
    cmake ..
    make program

Upon reboot, _play dead_ may be enabled; this is indicated by a firmware error, such as the following:

    Firmware error 0x14008000

To exit this, press: up - down - left - right - center button.  (You can disable this by editing: settings -> disable login )




# How to use

![PortaPack-Havoc main menu screenshot](https://github.com/furrtek/portapack-havoc/blob/master/doc/mainmenu.png)

* [[PWM RSSI output]]
* [[Play Dead mode]]
* [[Stealth mode]]
* [[Unistroke text entry]]
* [[POCSAG receiver]]
* [[POCSAG transmitter]]
* [[Morse transmitter]]
* [[Xy/Ep transmitter]]
* [[LCR transmitter]]
* [[RDS transmitter]]
