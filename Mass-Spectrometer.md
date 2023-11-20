The Mass Spectrometer (MS) is a multiblock introduced in v1.3-beta of QMD. Its purpose is to split various minerals, chemicals and compounds into their components. It also doubles up as a x4 ore processing multiblock.

# Construction
The MS is constructed by making a frame of Accelerator Casing blocks that is exactly 7 blocks tall and 7 blocks wide. The length has to be a minimum of 5 blocks, but it can be more, to allow for faster processing. In this wiki page, we'll be building a minimum size MS (ie. 5 long, 7 wide and 7 tall).

![min_size_ms_frame](https://github.com/Lach01298/QMD/assets/63863162/dd22722c-6dfc-4110-b815-497e154b925f)

_A minimum size MS frame_

Afterwards, a 5x5 ring of BSCCO Magnets is placed inside the multiblock, with a 3x3 core of Accelerator Electromagnet Yoke blocks, then a 5x5 square of Accelerator Beam Blocks, and then another BSCCO Magnet and Yoke structure. The multiblock should now look like this:

![ms_with_bscco_sandwich](https://github.com/Lach01298/QMD/assets/63863162/acd2b330-0a78-4b2b-85d9-c9d39a85db15)

_The MS with the magnets and beam blocks_

Then we need to place ion sources and ion collectors. One Laser Ion Source block is required for every beam block structure in the MS, placed on the bottom block and then four Ion Collector blocks must be placed above the source, as seen in the image below:

![ms_with_ion_source_and_collectors](https://github.com/Lach01298/QMD/assets/63863162/bbba27a6-ac60-443b-8307-64f92ab41a3e)

_The MS with ion source and collectors_

Lastly, place the controller, energy port and coolant vents anywhere in the casing, just like with other Accelerator-type multiblocks, and fill the rest of the casing with glass or casing blocks.

![ms_formed](https://github.com/Lach01298/QMD/assets/63863162/aff003a2-2aa5-4c1c-90c0-1f626b19d34f)

_The complete multiblock_

The MS can be expanded to allow for faster processing, this is done by adding another beam square and BSCCO magnet structure. Every "sandwich" of BSCCO rings with a beam square in the middle, increases processing speed linearly (2 sandwiches = 2x faster, 7 sandwiches = 7x faster, etc). Image below shows an MS with 3 sandwiches, ie. 3x faster processing vs minimum size.

![ms_with_3_sandwiches](https://github.com/Lach01298/QMD/assets/63863162/321078d8-be65-4a10-9009-a2f2c6dd0df1)

_An MS with 3 sandwich structures_


# Operation
The MS takes in items or fluids to be split, through the Laser Ion Source block, and the components can be retrieved via the Ion Collector blocks. Feed it energy and coolant to prevent explosions!




