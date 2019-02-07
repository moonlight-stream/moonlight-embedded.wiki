A lot of people are having problems in "compiling" and installing moonlight-embedded from source, that's why i decided to document the whole process here. Prerequisites: Y have already installed latest Raspbian/OSMC image.

1) First of all make sure you uninstall previous moonlight-embedded version (if) installed to keep things clear (if you have a new raspbian/osmc image omit this and go directly to step 2):

_sudo apt-get purge moonlight-embedded_

2) Then you have to:

_sudo apt-get update_

_sudo apt-get install git libopus0 libexpat1 libasound2 libudev1 libavahi-client3 libcurl3 libevdev2 libenet7 libssl-dev libopus-dev libasound2-dev libudev-dev libavahi-client-dev libcurl4-openssl-dev libevdev-dev libexpat1-dev libpulse-dev uuid-dev libenet-dev cmake gcc g++ fakeroot debhelper_

3) Afterwards use the below command (if y have OSMC)

_sudo apt-get install rbp-userland-dev-osmc_

Or if you have Raspbian image:

_sudo apt-get install libraspberrypi-dev_

4) Then donwload the moonlight-embedded sources, compile and install it with these commands:

_git clone https://github.com/irtimmer/moonlight-embedded.git_
_cd moonlight-embedded_
_git submodule update --init_
_mkdir build_
_cd build/_
_cmake ../_
_make_
_sudo make install_
_sudo ldconfig_

5) Lastly, reboot your machine:

_sudo shutdown -r now_


Hope this helps:)

*Kudos to @lukamilosevic from here https://github.com/irtimmer/moonlight-embedded/issues/716#issuecomment-449522990