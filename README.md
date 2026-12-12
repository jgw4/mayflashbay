# Mayflash GameCube Controller Adapter Bay

## About

This project is a rebuild/modification of [this project](https://github.com/forana/gamecube-5.25-bay-adapter/tree/main). This project allows one to 3D Print an enclosure that let's you mount a disassembled [Mayflash GameCube controller Adapter](https://www.amazon.com/Mayflash-GameCube-Controller-Adapter-Switch/dp/B00RSXRLUE) inside of it, which in turn can be mounted into a standard 5-1/4" **half-height** PC disc drive bay. 


![model](./model.png)

## Improvements
This version also includes a many extra features/improvements from forana's project:

### Implemented 

* Converted from OpenSCAD to SolidCraft, an easier-to-use software for hobbyists 
* Mounting posts for a [StarTech USBMBADAPT2](https://media.startech.com/cms/pdfs/usbmbadapt2_datasheet.pdf) included on the part
* Extended to make room for the extra long USB cabling included with the Mayflash adapter, as well as the complete set of drive bay side mounting holes to make it more secure in the case
* Stiffening ribs along the front and side panels and mounting bosses for better stability
* includes mounting loops for cable ties, for better cable management without need for support material

### To Do

* (WIP) Dimensional drawing showing important dimensions for replication


## How to Build

1. Disassemble your Mayflash adapter by removing the plastic chassis from the PCB.
2. Unscrew the PCB from the bottom enclosure. Save these screws!
3. Insert the PCB into the adapter's PCB holding fingers, flexing the front panel out slightly
4. Screw the PCB in place using the screws saved from step 2
5. Mount your StarTech adapter to the back 2 posts, using M3 screws
6. snake the extra cable through the bay and tighten down with cable ties through the provided loops
7. mount in your drive bay using the side panel holes
8. plug in your 10-pin header cable to the adapter (you will have to bend a pin as one corner pin is blank), and the female end to your appropriate USB ports of your motherboard. Consult your motherboard's manual.

## Bill of Materials
* [Mayflash GameCube controller Adapter](https://www.amazon.com/Mayflash-GameCube-Controller-Adapter-Switch/dp/B00RSXRLUE)
* [StarTech USBMBADAPT2](https://media.startech.com/cms/pdfs/usbmbadapt2_datasheet.pdf)
* 10-pin male to female motherboard header cable
* a couple twist ties or cable ties
* 10 x M3/#6-32 x .63in/16mm twin self-threading screws for mounting in plastic bosses (#6 can be a little tight on the startech bosses, you may want to pilot them out more with a 3mm/close pilot bit)

## Build

Everything went together smooth.

here it is assembled, next to the other project

![](./img/assembled.JPEG)

I had preconnected the USB connectors to the startech adaptor before screwing it down, 

installed in the tower:

![](./img/installed.JPEG)

I realized at this point that my side bay holes were not to spec. However I did manage to get one hole lined up and that was enough to secure it I think. I have since modified the file to have the correct spacing

after booting up, installing the mayflash firmware, I couldn't get the controller to be recognized by windows. I noticed then that I had a broken pin on the 10-pin cable inside the mayflash bay. Luckily i was able to fish it out with a pair of fine tweezers, and I ordered another cable.

After that everything went smooth! Dolphin recognized it as 4 separate controllers but after trial and error it was mapped and the rumble works!