# Technical details on how the EDID emulator works

When you plug the VideoAmp board VGA input to your host computer, the VGA RGB lines of the VideoAmp will pull some current from the host PC, thanks to RGB lines 75ohm impedance, which triggers a plug-and-play event for detection by your computer.
Then, your computer will try to read serial monitor identification data from a serial EEPROM through pin 12 and 15 of the VGA, what is called the DDC bus, which is actually an I2C bus with 100kb maximum speed.

The VideoAmp internal EDID emulator is meant to answer to this monitor idendication data like a standard "VGA monitor", which usually returns a detailled timing descriptor (called **DTD**) of what resolution is supposed to be used for a particular display.

The VideoAmp EDID emulator is not based on a serial I2C EEPROM as most of the cheap solution that exist (like the "soft15kHz" dongle).
It is based on software emulating directly by the onboard micro-controller (MCU) of a true E-DDC Video EEPROM with segment pointer and support for extra-large EDID content.

Internally, the videoamp uses a fast flash memory chip to store the EDID binary blob. When the EDID is read by the host computer given a segment value, the MCU will fetch the right segment page from the memory chip and return the EDID data accordingly. Thanks to this unique property, the EDID binary blob is not limited to 128bytes as most EDID emulators can do, and can by dynamically and quickly modified even without actually performing a slow I2C access. In the case of the VideoAmp, the flash memory can be updated from the USB serial bus in a fraction of a second.

This particular function is usually only found on high-end EDID emulators that costs more than hundred of euros, and can serve multiple purposes. One usage can be to perform "EDID" overload for a monitor that has a bad internal data, or even to "fake" a monitor presence with whatever monitor identification is needed.

In our particular Retro-Gaming usage, this can be exploited to fake what a "old schoold" 15kHz monitor would return back to your host computer when you plugged it into a VGA port. This is what SailorSat made with her Soft15kHz dongle around 2010. While this can still be used today, one of the problem is that if a user want to reprogram the dongle, either it has to reflash the onboard EDID eprom with another board, or by chance he has a GPU that allows bi-rectional I2C communication and use specific tools to reprogram it. Nowadays, such GPU are very rare. Furthermore, this technique cannot be used to set extended EDID segments because accessing the EPROM is performed using a standard EPROM protocol where adressing cannot be more than 256, thus it limits the maximum size of the EDID blob to 2x128bytes.

This is where the difference appears with the VideoAmp: the reprogramming of the EDID data is not performed any more on the same I2C bus (meaning it is faster), and the size is not limited by the I2C EEPROM protocol as it uses a USB serial communication to set the data.

# General guideline to make EDID emulation working

First, you need either a native VGA port on your computer (one that has E-DDC pins 12&15), or a special DisplayPort or HDMI converter that allows what is called "EDID passthrough". The "EDID passthrough" function means that EDID data is not processed or converted by the converter, it is directly forwarded to the VideoAmp E-DDC bus.

Sadly, this function is not very common on most converters, even on those where it is advertised as being implemented. Specifically for DisplayPort the E-DDC bus must be converted to AUX bus by master/slave I2C components, which means some processing is done by the adapter, which can ruin the "EDID passthrough" function completly.

As of today, here are my tests results for 2 usually recommended DisplayPort adapters:
- the StarTech DP2VGA2: only 384 bytes of EDID can be returned by the converter (up to 3+2x6=15 DTD using 2x CIA-861 extension blocks)
- the CableDeconn DP to HDMI/VGA/DVI (not 4k): only 128 bytes EDID can be returned (maximum 3 DTD).

My preference goes to HDMI2VGA adapters that you can modify yourself to get full EDID passthrough because the HDMI standard uses actually exactly the same E-DDC protocol has VGA, only pins are mapped differently (to 17 and 18).
