BEAGLEBOARD-X15 REV C

Quick Start Guide

Rev 0.

July 2017


## CONTENTS


         -
- What’s the in the box
   - TOP EDGE AND BOTTOM SIDE
   - TOP SIDE AND BOTTOM EDGE
   - MAJOR COMPONENTS
- Check It Out
   - WHAT YOU WILL NEED
   - SETUP INSTRUCTIONS
   - PLUG IN YOUR CABLES
      - ETHERNET
      - HDMI
      - eSATA
      - KEYBOARD AND MOUSE
      - AUDIO
      - micro sd card
      - SERIAL DEBUG
      - TERMINAL SETUP
      - PLUG in POWER
      - POWER LEDS
      - Turn on Hd monitor
      - TURN ON X15 POWER..........................................................................................................................................
      - BOOTING
      - USER LEDS
   - TESTING
      - DEBUG:
      - ETHERNET
      - SPEAKERS
      - eSATA
      - POWER ON and RESET
      - FAN
   -
- Figure 1 – X15 Box Contents...................................................................................................................................................... TABLE OF FIGURES
- Figure 3 – X15 Side View of Top Edge
- Figure 4 – Bottom side of X15
- Figure 5 – TOP Side of X15 Major Interfaces
- Figure 6 – X15 Side View Bottom Edge
- Figure 7 - Locations of major ICs on the X15
- Figure 8 - Desktop Configuration
- Figure 9 - ETHERNET PORTS
- Figure 10 – HDMI PORT
- Figure 12 – Keyboard Transmitter
- Figure 13 – AUDIO JACKS
- Figure 14 – micro SD CAGE
- Figure 15 – SERIAL DEBUG PORT
- Figure 16 – TERMINAL WINDOW
- Figure 20 – MONITOR POWER BUTTON
- Figure 21 – POWER LEDs
- Figure 22 – POWER LEDs
- Figure 23 – POWER LEDs
- Figure 24 - Complete X15 system ready for test
- Figure 25 - Terminal activity on the Tera Term
- Figure 26 - Debian Desktop
- Figure 27 - Open Web Browser
- Figure 28 - Browser opens to the home page
- Figure 30 - Media Inserted window
- Figure 31 - Open and Play sound file
- Figure 32 - Debian Volume adjustment
- Figure 33 - Plug in eSATA cable and SSD
- Figure 34 - Attached drives show up in Debian pop-up window
- Figure 35 - Powering OFF using the shutdown command
- Figure 36 - The RESET Button P2
- Figure 37 - Polarity details for Fan connector


##### 3

## What’s the in the box

In the box you will find a BEAGLEBOARD-X15 board inside an ESD bag.

```
Figure 1 – BEAGLEBOARD-X15 Box Contents
```

##### 4

### TOP EDGE AND BOTTOM SIDE

```
Figure 1 – BEAGLEBOARD-X15 Side View of Top Edge
```
```
Figure 2 – Bottom side of BEAGLEBOARD-X
```
```
ENET X2 ESATA HDMI DC JACK PWR ON
```
```
RTC XTAL 5A FUSE
```
```
20pin JTAG μSD CAGE
```
USB CLIENT

##### ENET 0

##### ENET 1


##### 5

### TOP SIDE AND BOTTOM EDGE

```
Figure 5 shows the edge connectors and the on-board headers and optional devices
```
```
Figure 3 – TOP Side of BEAGLEBOARD-X15 Major Interfaces
```
```
Figure 4 – BEAGLEBOARD-X15 Side View Bottom Edge
```
AUDIO OUT

```
AUDIO IN RESET USER LEDs USB3 USB3 x
```
DEBUG HDR

```
Li-ION BATTERY
(OPTIONAL)
```
```
OUT IN RESET USB Port 0 USB Port 2
USB Port 1
```
```
μSD USB CLIENT
```
```
CAUTION!
THIS AREA CAN
GET VERY HOT
```
```
POWER BUTTON DC IN JACK HDMI eSATA ENET x
```
```
FAN SOCKET
```

##### 6

### MAJOR COMPONENTS

```
Figure 5 shows the major IC and components on the BEAGLEBOARD-X15.
```
```
Figure 5 - Locations of major ICs on the BEAGLEBOARD-X
```
U

U

```
U
```
U

U

U

U

U14 U

U

U

AM

```
PMIC
nFBGA
```
```
10/100/
ENET PHY x
```
```
eMMC
4Gx
```
```
USB
HUB
```
```
AUDIO
CODEC
```
## DDR

## Regulator

```
DDR
4Gb x
```
SERDES

CLK GEN


##### 7

## Check It Out

### WHAT YOU WILL NEED

Table 1 shows the accessories needed to test all BEAGLEBOARD-X15 peripherals. Some of these items may need
to be purchased if the user does not already own them. For power supply and serial cables please observe power
requirements when purchasing. The power jack on the BEAGLEBOARD-X15 accepts a 2.5mm barrel to differentiate
it from other board supplies.

Table 1 – LIST OF NEEDED ACCESSORIES

##### DC POWER SUPPLY

```
 12V Supply
 60W (5A min)
 2.5mm x 5.5mm Barrel Plug Size
 Option 1: TRG70A
 Option 2: VEF65US
 Option 3: CENB1060A1203F
 Option 4: TRG70A120-02E
 Option 5: PSAC60M-120 (needs adapter below)
2.5mm ADAPTER
 Needed only for 12V supplies that have 2.1mm plug
 Can be purchased online
 One such source:
http://www.newark.com/multicomp/c4074/2-5mm-dc-
socket-to-2-1mm-dc-plug/dp/71T
```
##### TTL TO USB SERIAL CABLE

```
 3.3V USB to SERIAL
 Can be purchased from various sources
 One such cable can be purchased here:
http://www.digikey.com/product-detail/en/TTL-232R-
3V3/768-1015-ND/
```
##### HDMI AUDIO-VIDEO CABLE

```
 Off the shelf quality Cable
 HDMI-A Male to HDMI-A Male
 Preferably 3ft or longer
```

##### 8

##### ETHERNET CABLE

```
 Two cables needed if both interfaces used
 Use Cat5e cables
 ENET PHYs have Auto MDI/MDI-x
 Crossover or straight cables can be used
```
##### AUDIO CABLE

```
 3.5mm jacks on both ends
 Need two if Speakers do not come with one
```
##### SPEAKERS

```
 Any desktop speaker system
 With 3.5mm cable
```
##### HDMI MONITOR

```
 HD monitor capable of 1080P
 With integrated audio
 Or Output jack for Audio
```
##### MICRO SD CARD

```
 4GB to 16GB
 Class 10
 Standard Adapter
```
eSATA ADAPTER CABLE
 eSATA to SATA cable
 Combo cable

##### SATA DRIVE

```
 SATA HDD - Hard Disk Drive
 SATA SSD - Solid State Drive
```

##### 9

##### USB THUMB DRIVE

```
 USB3.0 thumb drive
 Needed for file storage
 Or to boot from USB
```
##### WIRELESS KEYBOARD/MOUSE

```
 Wireless combo will save USB ports used
 Less wire clutter
```
Besides the accessories mentioned it is assumed the user has a PC or Laptop running Linux or Windows.


##### 10

### SETUP INSTRUCTIONS

Standalone w/Display and Keyboard/Mouse

In this configuration, the board works more like a PC, totally free from any connection to a PC as

shown in Figure 8. It allows you to create your code to make the board do whatever you need it to

do. It will however require certain common PC accessories. These accessories and instructions are

described in the following section

```
Figure 6 - Desktop Configuration
```
Additionally an Ethernet cable can be connected for network access.


##### 11

### PLUG IN YOUR CABLES

#### ETHERNET

There are two ports on the Ethernet connector on
BEAGLEBOARD-X15. Plug cable into either port. Notice the
orientation of cable insertion between the two ports in Figure
9.

```
Figure 7 - ETHERNET PORTS
```
#### HDMI

Plug in HMDI cable into P11 HDMI connector on the top edge
of the BEAGLEBOARD-X15 board.

```
Figure 8 – HDMI PORT
```
#### eSATA

Plug in eSATA cable as shown in Figure 10.

```
Figure 10 –eSATA PORT
```

##### 12

#### KEYBOARD AND MOUSE

To avoid using up multiple USB ports a Wireless keyboard and
mouse combination is preferred. The transceiver can be
installed in either USB port including P6 eSATA connector.

```
Figure 9 – Keyboard Transmitter
```
#### AUDIO

To playback and record audio, insert speaker cable into Audio
OUT jack of the BEAGLEBOARD-X15 and an audio source into
the Audio IN jack.

```
Figure 10 – AUDIO JACKS
```
#### micro sd card

On the bottom edge of the BEAGLEBOARD-X15 board, on the
bottom side is the micro SD card cage. I booting from SD card
the micro SD card is inserted as shown in Figure 14 with the
top side facing up.

```
Figure 11 – micro SD CAGE
```
##### OUT IN


##### 13

#### SERIAL DEBUG

Plug in the USB to Serial cable into the 6 pin header P10.
Observe correct orientation. Pin1 is located at the top side of
the header.

```
PIN NUMBER SIGNAL
1 Ground
4 Receive
5 Transmit
```
```
Figure 125 – SERIAL DEBUG PORT
```
#### TERMINAL SETUP

Plug the USB end into your PC or Laptop
and invoke MINICOM or TERATERM or your
favorite Terminal emulator program. The
settings for serial communications are:

```
Figure 136 – TERMINAL WINDOW
```
#### PLUG in POWER

Once all the needed cables are inserted, plug in the DC power
adapter into the P1 jack. This is a 2.5mm center contact and
requires a supply that comes with a 2.5mm jack or an adapter
to 2.5mm. See Table 1 for more info.

```
Figure 17 – DC IN JACK P
```
Pin

 Pin


##### 14

#### POWER LEDS

Once the power plug is inserted in P1, the Power LED D41 will
light up.

```
Figure 19 – DC 12V LED
```
#### Turn on Hd monitor

Once power is connected, turn on HDMI monitor. Change
input to the HDMI port the BEAGLEBOARD-X15 is connected
to.

```
Figure 14 – MONITOR POWER BUTTON
```
D

```
D41 - 12V Present LED
```

##### 15

##### TURN ON BEAGLEBOARD-X15 POWER

Though power is plugged in and the terminal is connected
there will be no activity observed on the terminal. LED D
will glow.

To turn ON the BEAGLEBOARD-X15 main power press the
blue momentary switch S1. This will cause LED D3 to glow
showing that the board power is ON.

```
Figure 15 – POWER LEDs
```
#### BOOTING

At this point the software present in eMMC
will start to boot and activity can be seen on
the terminal.

```
Figure 16 – POWER LEDs
```
#### USER LEDS

During the botting process the user may notice that the user
LEDs will blink.

```
Figure 17 – POWER LEDs
```
```
D41 - 12V Present LED
```
##### D3 - POWER ON LED

```
D4 D5 D6 D
```
S

D

D


##### 16

Once the BEAGLEBOARD-X15 interfaces are connected your system is ready to test. The next section will go
through what you can test.

```
Figure 18 - Complete BEAGLEBOARD-X15 system ready for test
```

##### 17

### TESTING

#### DEBUG:

The Serial debug port on the processor is UART3 via a single 1x6 pin header. In order to use the interface a USB to
TTL adapter will be required. The header is compatible with the one provided by FTDI and can be purchased from
various sources. Signals supported are TX and RX. None of the handshake signals are supported. On the PC you will
see activity that will take you to login prompt.

```
Figure 19 - Terminal activity on the Tera Term
```
A few seconds after the board power is turned on, the image in eMMC will boot and the Debian desktop will soon
show up on the HDMI monitor.


##### 18

```
Figure 20 - Debian Desktop
```
#### ETHERNET

Assuming the Ethernet cable is connected to one of the ENET ports on the BEAGLEBOARD-X15 a quick test can be
performed by pointing the mouse to the bottom left corner of the Desktop and clicking the Debian menu logo.
From here point to Internet  Chromium Browser.

```
Figure 21 - Open Web Browser
```
The browser window will open and if there is an internet connection, the browser will go to the homepage.


##### 19

```
Figure 22 - Browser opens to the home page
```
The second Ethernet port can be similarly tested by moving the cable from ENET0 to ENET1. See Figure 1

#### SPEAKERS

To test the sound of your BEAGLEBOARD-X15 you can open a sound file or via file and play it back. In the example
below, a simple file is played via the Chromium Web browser. Inserting a USB drive into the USB3.0 ports is one
option.

On the Debian Desktop a window will pop-open and ask you if you want to see the contents of the newly installed
flash drive. Also on the Tera Term console you can also read the logs associated with the insertion of the drive.


##### 20

```
Figure 23 - Media Inserted window
```
Click ‘Open in file Manager’ to see the contents of the flash drive. Proceed to open the sound file. In case there is
no music player installed yet, open the wav file with Chromium Brower. Then click play.

```
Figure 24 - Open and Play sound file
```

##### 21

To adjust volume make sure your speakers are connected and the speaker volume is turned to a nominal volume.
The BEAGLEBOARD-X15 volume can be adjusted by clicking on the lower right hand side left of the clock (icon
missing in this example) and adjusting the volume lever up and down.

```
Figure 25 - Debian Volume adjustment
```
Audio In can be similarly tested by using a 3.5mm to 3.5mm audio cable between a PC playing a sound file and the
BEAGLEBOARD-X15 recording it via connector jack P9.

#### eSATA

To test the eSATA interface you will need a cable and drive as described in Table 1. Simply plug in the cable into
connector P6 and the drive will be detected. The connector also accepts a USB 2.0 flash drive or other USB 2.0
devices.


##### 22

```
Figure 26 - Plug in eSATA cable and SSD
```
When plugged in the eSATA or USB will be listed on the Debian Desktop as shown below:

```
Figure 27 - Attached drives show up in Debian pop-up window
```
#### POWER ON and RESET

To power OFF the board you can Press-and-Hold the power button for 12 seconds.


##### 23

Another way to power off the board is to use the ‘shutdown’ command at the terminal prompt. The board will
then start powering off.

```
Figure 28 - Powering OFF using the shutdown command
```
To RESET the board you can press the RESET button S2. Pressing once should reboot the board.

```
Figure 29 - The RESET Button P2
```
#### FAN


##### 24

The BEAGLEBOARD- X15 is comes does not come with a heatsink or fan installed but they can be added if required.
The heatsink can be applied to the processor prior to sticking it onto the processor. The fan will connect to the
socket located on the top side of the board, on the left edge as shown in Figure 3 6. NOTE, under some conditions
the area close to the processor can get very hot to touch. Observe cautions: SEE Figure 3.

To install a fan you will need the following additional hardware:

```
CTS HEATSINK
```
```
Copal 5VDC FAN
```
```
4 - 40 Screw 5/8” long
```
```
Screws will self-tap into the
space between the heat
sink fins.
```
```
Adhesive tape underside for
mounting to X15 processor
```
```
Molex Contacts - 0500588000
```
```
Moled Housing - 0510210200
+
```
```
_
```

##### 25

Table 2 shows the parts list for the BEAGLEBOARD-X15 Heatsink and Fan Assembly.

```
Table 2 – Heatsink and Fan Bill of Materials
```
```
1 1
FAN COPAL F251R-05LB FAN AXIAL 25X10MM 5VDC WIRE
```
##### 2 4

```
Machine Screw McMaster 96640A059 Box of 100 4-40 Flat head Machine screws 5/8”
Black
```
##### 3 1

```
Connector
Housing
```
##### MOLEX 0510210200 CONN HOUSING 2POS 1.25MM NATURAL

##### 4 2

```
Contact MOLEX 0500588000 CONN TERM FEMALE 28-32AWG TIN
```
```
5 1 Heatsink CTS Thermal
Management
```
##### BDN10-

##### 3CB/A01

```
HEATSINK w/ADHESIVE CPU1.01” SQUARE
```
Figure 6 shows the connection for the fan cable.

Connector Assembly Instructions:

Attention must be paid to the orientation of the crimped contact inside the plastic jacket. Follow insertion
direction shown by the picture on the right. NEG (-) wire as shown on the previous page.

```
Figure 30 - Polarity details for Fan connector
```

