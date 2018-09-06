# Switch USB HID Document


## 1. Notes on the Arduino USB and Serial

The original Arduino used an ATMEGA8 and had to be connected to a PCs serial
port to be programmed. As the serial ports disappeared from PCs, people had
to use USB to serial converters. The Arduino was redesigned to have a USB
serial converter on board, so that it could be plugged directly in to USB.
This was done using a fixed function USB serial chip made by FTDI. In a later
revision the FTDI chip was replaced by a reprogrammable ATMEGA16u2.

By default the ATMEGA16u2 is programmed to act just like FTDI chip on older
revisions. That is, it is programmed to be a USB serial bridge. However, it
can be reprogrammed to act like any kind of USB device, and that is what the
Switch HID firmware does.

This means that when you run the Switch side firmware you are not using the
main Arduino chip at all. You are only using the chip which is designed to be
the programming interface. This has some important consequences:

### 1.1 The ATMEGA8 core must remain completey silent on the serial lines.

The ATMEGA16u2 normally acts as a USB to serial converter for the ATMEGA8 so
of course RX is connected to TX and TX is connected to RX on these two chips.
This means the ATMEGA8 must never write to the serial lines or it will
conflict. In order to achieve this you have to program it with the "no op"
firmware, and in order to program the ATMEGA8 you need to have the default
firmware in the ATMEGA16u2 so you can upload a sketch as normal.

### 1.2 The AVR baud rates are not precise.

They depend on the core clock and one specific hardware setting which has
two possible values. For many baud rates either setting will be close enough
to work with a serial port running at the exact rate yet far enough apart
that they won't work with each other.

For this reason it is better to use a standard USB serial cable rather than
the back to back Arduino method, as the former should always be close
enough to work, where as with two Arduinos you can set them both to the
same baud rate and still have it not work.

### 1.3 The markings on the Arduino header are effectively reversed.

The serial pins on the Arduino board are marked expecting that you will talk
to the main ATMEGA8 core using them. We want to talk to the ATMEGA16u2. As
mentioned above RX goes to TX so if we want the 16u2 TX we have to connect
to the ATMEGA8 RX line.

If you use back to back Arduinos you connect TX to RX and RX to TX as both 
ends are reversed. However if you use a standard USB serial cable as
recommended then you must connect RX to RX and TX to TX.


## 2. How to use it

### 2.1 Flashing

1. Connect the Arduino on USB in NOT in DFU mode
1. Upload an empty "no op" sketch to the ATMEGA8
1. Reconnect the Arduino in DFU mode
1. Run "make flash" to reprogram the ATMEGA16u2

### 2.2 Connection procedure

1. Plug the serial end of the USB serial cable in to the Arduino 
             (RX to RX, TX to TX)
1. Plug the USB end of the USB serial cable in to PC
1. Plug the Arduino USB in to the device you wwant to control
             (Switch or PC for testing)

### 2.3 Testing on PC

1. 'sudo apt install jstest-gtk'
1. Run it (it should be added to the menus)
1. Double click on "HORI" controller.
1. Plug in the Arduino to the PC if it isn't already.
1. Plug in some controller to use for user input.
1. Run './bridge.py -l' to list all controllers.
1. Run './bridge.py -c n' where n is the number of the controller you want
       to use for input.

You should now see the controller in jstest-gtk moving whenever you move the
controls on the input controller. If you don't, something is wrong.

### 2.4 Testing on Switch

Once you got it working on PC, just unplug the Arduino USB from the PC and
plug it in to the Switch, then restart bridge.py. The controller numbers
will probably change when you do this so check '-l' again.

Record and play back input with bridge.py:

`./bridge.py -R output.txt` - record all input to output.txt

`./bridge.py -P output.txt` - play back input from output.txt

`./bridge.py --help` - show all options (there are quite a few now)

