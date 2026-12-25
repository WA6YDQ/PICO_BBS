Pico BBS is a bulletin board system for the Raspberry Pi Pico 2. 

Pico BBS is a physically small, lightweight BBS that can be deployed anywhere
you need a message mailbox and file server connected to a serial port
device such as a radio tnc, LoRa transceiver, ethernet to serial port
adapter or other serial device. Messages and files are saved to the SD card.

Connecting a serial port device to the Pico's uart pins allows 
users to upload and download files saved to a connected SD card,
send messages to other users and a user 'all' which everyone can
read. There is a Message of the Day file that is displayed every time
a user logs in. Currently there is a limit of 250 users on the system,
although with just one serial port used, only one user at a time can
be supported.

The password file is encrypted and user's passwords are hashed. No
plain text passwords are saved. The password file is saved encrypted in the 
Pico's flash memory. In addition, all messages are encrypted
based on the users credentials.

Uploads and downloads use the YMODEM transfer protocol. The only limit
to file sizes are the size of the SD card and serial port transmission speed.

There are two files here describing BBS operation: pico_bbs.readme for the end
user, and pico_bbs.admin for the bbs system administrator.

The executable is PICO_BBS.uf2. Uploading to the Pi Pico is standard: connect
a usb cable to the Pico, press and hold the BOOT button while plugging the usb
cable to your PC, release the boot button then drag/drop the PICO_BBS.uf2 file
to the window that popped up. 
