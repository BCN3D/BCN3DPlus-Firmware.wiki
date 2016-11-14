## Welcome to the BCN3DPlus Firmware wiki!


### Known Issues

Some people is having trouble compiling the source code. As the repo is a little bit outdated, the U8gLib library needed for the graphic display has dropped support (The new library is called U8g2). 

So in order to compile the firmware you need to manually install the U8gLib v1.14. It can be downloaded here:

[U8gLib older versions](https://code.google.com/archive/p/u8glib/downloads)

Just download `u8glib_arduino_v1.14.zip` and go to:

+ Arduino -> Program -> Include Library -> Add .ZIP Library
+ Search in your Downloads folder and select the `.zip` package
+ Try and compile

If you find yourself in trouble, please summit an [issue](https://github.com/BCN3D/BCN3DPlus-Firmware/issues).
