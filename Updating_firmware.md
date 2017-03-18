Required:

* A recent version of [GCC-ARM-Embedded](https://launchpad.net/gcc-arm-embedded)
* [CMake 2.8.9 or newer](https://cmake.org/download/)
* [dfu-util 0.7 or 0.8](http://dfu-util.sourceforge.net)

Make the binary image (or use the one already made):

    git clone https://github.com/furrtek/portapack-havoc.git
    cd portapack-havoc
    mkdir build
    cd build
    cmake ..
    make firmware

Put the HackRF in DFU mode (keep the reset button pressed and click on the DFU button). From the firmware/ directory, run:

    dfu-util --device 1fc9:000c --download hackrf_one_usb_ram.dfu --reset

Then run:

    make program

After updating your PortaPack, the [[play dead mode]] may be enabled; this is indicated by a firmware error, such as the following:

    Firmware error 0x14008000

To exit this, press: up - down - left - right - center button. You can disable this by editing: settings -> disable login. The setting will be saved for next time.