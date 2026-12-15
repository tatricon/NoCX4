# NoCX4
Remove the CX4 dependency from Mega Man X2/3!

<img width="758" height="661" alt="MMX2NoCX4" src="https://github.com/user-attachments/assets/5f17c5f9-ffaa-45e6-a396-5781484855db" />

**Mega Man X2**

This is a version of Mega Man X2 that will run without the need for the CX4 GPU on the cart. Who doesn't want substantially less performance, fewer fps, and more lag than the original?

If you're using an emulator this hack probably doesn't matter, but this allows the game to be burned onto actual EPROMs or flashcarts and still be playable. Sprite handling and all (most) of the math the CX4 does for the game has been simplified and rewritten for the SNES's CPU.

The playable Zero hack by Programer Peru is included as getting to play Zero on actual an SNES/cart was the motivation for creating the NoCX4 hack in the first place. And this lets you do that without having to cannibalize a real MMX2/3 game! You can toggle X/Zero on the start screen by pressing 'SELECT'. The FastROM hack by kandowontu is also incorporated to try to help boost the performance (although it still runs rather slow at some parts). The EarlyExit hack made testing easier but makes a nice quality of life improvement and was left in.

NoCX4 also adds a basic save/load system for PCBs that include a battery or flashcarts that can write out srms. The game actually already saves the pass words after each stage, now it just also writes that to SRAM. Note the ROM size is increased to 4MB so if you are planning to burn an EPROM you'll need something like the 27C320. Also tested (and working) on an [SNES Blaster](https://retrostage.net/?product=snes-blaster) cart. Otherwise the game should be pretty close to the original with only a few minor text changes when playing as Zero. The goal was to keep the gameplay as close as possible to the original so it has not been tested with any other hacks/MSU/etc.

Enjoy!

[NoCX4](https://github.com/tatricon/NoCX4/releases/download/1.01/NoCX4.ips)

MMX2 ROM SHA-1: 637079014421563283CDED6AEAA0604597B2E33C

The hack includes a lot of hard work from other modders too. Credits:

EarlyExit: [Myria and Total](https://github.com/Myriachan/RockmanX2Practice)

FastROM: [kandowontu](https://github.com/kandowontu2/)

Zero Playable: [Programer Peru](https://www.romhacking.net/community/5795/)

Art: [Cerberus-rack](https://www.deviantart.com/cerberus-rack/gallery) and [MaverickBlue](https://www.deviantart.com/maverickblue/art/Zero-X2-extended-sprites-sheet-1-Updated-719876833)

Playable Zero:

<img width="763" height="663" alt="Zero MMX2 Intro" src="https://github.com/user-attachments/assets/f0b30dee-8206-4cc4-b388-f13938f0c52a" />



Scaling:

<img width="763" height="663" alt="MMX2 Overdrive Ostrich" src="https://github.com/user-attachments/assets/cb299704-8330-467e-8d52-f0a4afdb3844" />



Rotation:

<img width="763" height="663" alt="MMX2 Morph Moth" src="https://github.com/user-attachments/assets/b48d92cc-b375-447e-88b2-ec62b404e432" />


Wireframes:

<img width="763" height="663" alt="MMX2 Sword" src="https://github.com/user-attachments/assets/c7243066-a8d1-4dbe-9bdd-36190a187111" />



Beam Geometry:

<img width="763" height="663" alt="MMX2 Sub" src="https://github.com/user-attachments/assets/566e6b26-95c2-49cf-9b12-08095841ac03" />



Physics:

<img width="763" height="663" alt="MMX2 Crystal" src="https://github.com/user-attachments/assets/2a3c87e9-e4ef-470c-9268-0e1e22513dbd" />


**Mega Man X3**
_Coming Soon!_

The hack includes a lot of hard work from other modders too. Credits:

Zero Project: [Justin3009](https://github.com/justin3009/MMX3-ZeroProject)

Buster: Tsuraranoma

Dialogue: ShadowMH

Art: [Metalwario64](https://www.deviantart.com/metalwario64)
