# Mayflash GameCube Controller Adapter Bay

## About

This project is a rebuild/modification of [this project](https://github.com/forana/gamecube-5.25-bay-adapter/tree/main). This project allows one to 3D Print an enclosure that let's you mount a disassembled [Mayflash GameCube controller Adapter](https://www.amazon.com/Mayflash-GameCube-Controller-Adapter-Switch/dp/B00RSXRLUE) inside of it, which in turn can be mounted into a standard 5-1/4" **half-height** PC disc drive bay. 

This build is currently UNTESTED, I will include pictures once I have done so. As of now, **USE AT YOUR OWN RISK!**

![model](./model.png)

## Improvements
This version also includes a many extra features/improvements from forana's project:

### Implemented 

* Converted from OpenSCAD to SolidCraft, an easier-to-use software for hobbyists 
* Mounting posts for a [StarTech USBMBADAPT2](https://media.startech.com/cms/pdfs/usbmbadapt2_datasheet.pdf) included on the part
* Modified to fit a more-common half-height (1-5/8") drive bay size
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
8. plug in your 10-pin header cable to the adapter, and the femal end to your appropriate USB ports of your motherboard. Consult your motherboard's manual

## Bill of Materials
* [Mayflash GameCube controller Adapter](https://www.amazon.com/Mayflash-GameCube-Controller-Adapter-Switch/dp/B00RSXRLUE)
* [StarTech USBMBADAPT2](https://media.startech.com/cms/pdfs/usbmbadapt2_datasheet.pdf)
* 10-pin male to female motherboard header cable
* 2-6 cable ties
* 2 x M3/#6-32 twin helix or self-tapping screws for mounting in plastic bosses
* 8 x M3/#6-32 machine screws - for drive bay mounting with nuts --OR-- self tapping screws if not using nuts
* (optional) 8 x M3/#6-32 hex nuts - if you want extra security and think you can get your hand/tool in the bay to tighten in 
* (optional) 8 x M3/#6 washers - to prevent material cracking from overtightening if using nuts instead of relying on self-tapping