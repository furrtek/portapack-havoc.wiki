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
