### before updating this firmware, don't forget to update the screen firmware. Also to update the screen firmware the sd card must but formatted to 4K (4096) block size else the screen cannot read it. 

## Things I changed
increased the BAUDRATE to 25000 (speed of communication between the computer and your controller board when connected via USB {octoprint})

CUSTOM_MACHINE_NAME (to my name for my machine )

USE_PROBE_FOR_Z_HOMING ( uncomment as using BL Touch)

NOZZLE_TO_PROBE_OFFSET { -44, -6, -2.75 } (this is offset for the BL Touch with default bracket)

MULTIPLE_PROBING 2 (updating to probe twice for better accuracy )

X_BED_SIZE 230 ( increase bed size slightly )
Y_BED_SIZE 230