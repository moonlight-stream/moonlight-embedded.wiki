Please fill out this table with your limelight-embedded Raspberry Pi setup. When editing this page to add your details, fill out the next row of empty columns below the previous user. Empty columns look like this: |   |   |   |. If there are no empty columns, please just add another row. Instructions for information to put in some of the numbered columns are as follows:

Column 8: For Raspbian version, see [release notes](http://downloads.raspberrypi.org/raspbian/release_notes.txt). Please ensure you have flashed the most recent version and put a new, clean install on your SD card.

Column 9: Output of `vcgencmd get_config int` command. See [Raspberry Pi config](http://elinux.org/RPiconfig)

Column 10: Output of `uname -a` command.

Column 11: Output of `vcgencmd version` command.

Column 13: Please detail which USB devices are attached to the RPi.

|Username|Date tested|PC OS version|NVidia driver version|Geforce Experience version|Limelight version|RPi hardware version|RPi OS & release date|RPi config|RPi kernel|RPi firmware|Network|RPi USB devices|RPi PSU output rating|Limelight experience / Specific game issues|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  1|  2|  3|  4|  5|  6|  7|  8|  9|  10|  11|  12|  13|  14|  15|
|7hunderbug|16/2/15|Win7Pro64|347.52|2.2.2.0|1.2.1|2B|Raspbian 2015-01-31|arm_freq=900 sdram_freq=450 over_voltage_avs=0x1b774 hdmi_drive=2 hdmi_force_hotplug=1 disable_overscan=1 framebuffer_width=1920 framebuffer_height=1080 framebuffer_depth=16 disable_l2cache=1 program_serial_random=1 config_hdmi_boost=4 disable_commandline_tags=2 emmc_pll_core=1 hdmi_ignore_edid=0xa5000080 hdmi_force_cec_address=65535 ignore_lcd=1 framebuffer_ignore_alpha=1 framebuffer_swap=1 disable_splash=1 arm_control=0xa5800010 temp_limit=85 force_pwm_open=1 pause_burst_frames=1 second_boot=1 avoid_fix_ts=1|Linux raspberrypi 3.18.7-v7+ #755 SMP PREEMPT Thu Feb 12 17:20:48 GMT 2015 armv7l GNU/Linux|Feb 12 2015 17:27:39 Copyright (c) 2012 Broadcom version 571f5d2143489e4300d7e2ed5b1a73f33f3b13e5 (clean) (release)|PC=ethernet, RPi=wifi|Xbox 360 wireless receiver, keyboard, mouse, USB hub+wifi dongle|5V@1.2A|1080p@60fps=good but 1-2s video lag. 720@60fps=near perfect. Elite Dangerous crashes before initialising stream|
|aPollO2k|24/10/15| Win10Pro64 | 358.50 | 2.5.15.54 | 2.1.1-1 | 2B | ArchLinuxArm 10/10/15 | arm_freq=900, config_hdmi_boost=5 disable_commandline_tags=2 disable_l2cache=1 emmc_pll_core=1 force_eeprom_read=1 force_pwm_open=1 framebuffer_ignore_alpha=1 framebuffer_swap=1 hdmi_force_cec_address=65535 over_voltage_avs=0x1b774 pause_burst_frames=1 program_serial_random=1 sdram_freq=450 temp_limit=85 | Linux alarmpi 4.1.10-2-ARCH | Oct 10 2015 00:18:33 Copyright (c) 2012 Broadcom version 8231aaab61ad018b24c2f16f9072048d507463bf (clean) (release) | PC=ethernet, Rpi=ethernet | XBox360 Wireless Receiver | 5V 2A | 1080p60fps works perfectly, no lag! |
|rhaleblian|2016-09-03|Windows 10 Enterprise 64 Bit|NVidia driver version|Geforce Experience version|04a7c1d8b24571f2bc7807894c2db8b8096b0c33|3B|debian 8.0 NOOBS 2016-9-3|gpu_mem_256=128 gpu_mem_512=256 gpu_mem_1024=256 overscan_scale=1|Linux raspberrypi 4.4.13-v7+ #894 SMP Mon Jun 13 13:13:27 BST 2016 armv7l GNU/Linux|Jun 20 2016 18:13:27 Copyright (c) 2012 Broadcom version 460b39c674ef2ac89360e15331f97a2cb1388a44 (clean) (release)|100bT|Microsoft Xbox 360 Wireless Controller|5V|operational|
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
