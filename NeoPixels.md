# NeoPixel Wiki

### Installation
The Arduino IDE is needed to transfer the code to the Arduino its self
On Linux this can be achieved via the apt-get command.

```sh
$ apt-get install arduino
```
And for all OS it can be downloaded from the [Arduino website](https://www.arduino.cc/en/Main/Software)

Open the IDE and load up the .ino files provided.
Check the PORT and BOARD settings point to the connected Arduino.
Upload the code. If no changes are visible, reset the device.

### Using UNO to Control a NANO Connected to NeoPixels (Filename.ino)
[Wiring Diagram](http://imgur.com/T25BVsu)
The UNO is plugged in via USB and carries power to the NANO and in turn the lights.

The fileMaster.ino needs to be uploaded to the the UNO and the fileSlave.ino for the NANO.

The code will send out 1 byte of data from the master to the slave. On receiving this, this NANO will blink the 1st LED on the NeoPixel Strip.

### Development

### To do
 - Add Support for Raspberry Pi serial connection
