# This page is deprecated
# Framebuffer
SDL enabled.

    sudo apt-get install libsdl-image1.2-dev
    ./configure --enable-debug --target-list=arm-softmmu --enable-sdl


Raspberry Pi do not have text mode.
Using Framebuffer to display text on screen.
Framebuffer need to be accessed by 'mailbox' in raspberry Pi.

