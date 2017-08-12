Note that the HackRF's DFU mode is a hardware feature and will therefore be always available even if updating goes wrong. You can't brick your HackRF with software.

If something goes wrong, update your HackRF back to a working image or use the [original firmware](https://github.com/sharebrained/portapack-hackrf).

# Flashing procedure

Required:

* The latest version of [GCC-ARM-Embedded](https://launchpad.net/gcc-arm-embedded)
* [CMake 2.8.9 or newer](https://cmake.org/download/)
* [dfu-util 0.7 or 0.8](http://dfu-util.sourceforge.net)

From a new install of Ubuntu:  (This will install the latest ARM-GCC-Embedded and everything you need to build and flash)

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get dist-upgrade
    sudo apt-get remove gcc-arm-none-eabi binutils
    sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
    sudo apt-get update
    sudo apt-get install gcc-arm-embedded
    sudo apt-get install dfu-util
    sudo apt-get install cmake
    sudo apt-get install git

Build the binary image (or use the already built binary [here](https://github.com/furrtek/portapack-havoc/blob/master/firmware/portapack-h1-havoc.bin)):

    git clone https://github.com/furrtek/portapack-havoc.git
    cd portapack-havoc
    mkdir build
    cd build
    cmake ..
    make firmware

Give it some time. Put your HackRF in DFU mode (keep the reset button pressed and click on the DFU button). Then, upload the DFU update program with dfu-util: from the firmware/ directory, run:

    dfu-util --device 1fc9:000c --download hackrf_one_usb.dfu --reset

The HackRF firmware is now running from the microcontroller's RAM. Do not reset the HackRF at this point. Flash the HackRF with the HAVOC firmware:

    make program

Alternatively, the HackRF may be flashed using the pre-built binary of the HAVOC firmware, located [here](https://github.com/furrtek/portapack-havoc/blob/master/firmware/portapack-h1-havoc.bin):

    hackrf_spiflash -w portapack-h1-havoc.bin


# First boot

After updating, the [[play dead mode]] may be enabled; this is indicated by a random firmware error, such as the following:

    Firmware error 0x14008000

To exit this, press: up - down - left - right - center button. You can disable this by editing: settings -> disable login. The setting will be saved for next time.