## Picking the electronics

The first step was to do research and find all the needed electronics.

To maximize the weight available for the weapon, I chose Sobotz N20 1000 RPM motors for the drive system. Their high stall current is important because shuffler drive systems have a lot of resistance.

For the drive ESC, I am using a Malenki Nano because it is compact, has a built-in receiver, and supports 4S batteries.

For the weapon system, I am using a Repeat Robotics 2812 Hub Motor with a Flycolor X-Cross 50A BLHeli_32 ESC because they can provide the power needed for a large weapon disk.

For the battery and radio, I am using a Tattu 450mAh 4S LiPo battery and a FlySky FS-i6 transmitter, which I already own.

## Shufflers

I researched how shuffler drive systems work and how to design them. After looking at several designs, I decided to use single-cam shufflers because they are compact and relatively simple to build.

I found a great tutorial explaining how they work:

https://www.youtube.com/watch?v=BihBq9Li8uY

After understanding the mechanism, I proceeded to design my own shuffler system.

## The weapon

Today I researched weapon designs and settled on a design optimized for rotational inertia, with most of the weight concentrated around the outer edge of the disk. After that, I designed the weapon.

I also started working on the chassis, made further improvements to the shuffler mechanism, and continued refining the overall design. I added mounting pockets for components and improved the internal layout of the robot.

## Chassis

I continued working on the chassis and added several pockets for reducing weight where possible.

I also researched what materials to use for the robot and settled on fiberglass for the top and bottom plates, with hard TPU used for the middle section. I chose these materials because they are readily available to me and provide a good balance of strength and manufacturability.

## Feet and chassis

During this session, I added more details to the chassis, including clearance for the weapon and a way to securely mount the battery.

I also made significant progress on the shuffler system. I looked at how other robots improve traction; some use silicone while others use spikes. Since the arena will have a wooden floor, I decided to use spikes for better grip.

## Additional touches

During this session, I mounted the weapon motor, reinforced the top and bottom plates, and smoothed out the overall design.

I rounded several sharp edges because they could allow opponents to get better weapon engagements against my robot. I also added the electronics to the CAD model and finalized their placement within the chassis.

## The weapon – changes

I discovered that manufacturing my custom designed weapon would be approximately five times more expensive than purchasing the weapon that is sold together with the hub motor. Because of this, I decided that using the pre-made weapon would be the more practical and cost-effective option. Another bonus is that the pre-made weapon is made from a better suited metal.

With this, I consider Version 1 of the robot complete. However, I will almost certainly build a Version 2 or even Version 3 in the future, as testing will likely reveal weaknesses in the design. It should be relatively easy to improve and upgrade the robot while reusing the same components.

## Belt drive

Most modern horizontal spinners use some form of belt drive, and for good reasons. A belt drive helps absorb shocks and impacts, reducing the load transferred to the motor. It is also simpler to manufacture and often cheaper.

For these reasons, I decided to switch to a belt-driven weapon system.

I also added mounting holes for the weapon.

## Arranging the electronics

Since I decided to switch to a belt drive, I needed to completely rearrange the electronics layout.

For the weapon motor, I chose the T-Motor F90. It can produce over 1000 W of power and is available in a high-KV variant, which is uncommon for motors of this size. This makes it well suited for driving the weapon.

## Pulleys

The motor uses a 60T pulley, while the weapon uses a 70T pulley, giving a slight reduction. With this setup, the theoretical weapon speed is about 26,742 RPM, which is very high.

I also designed the motor pulley to act as a small fan. As it spins, it should help cool the motor, allowing it to maintain high power throughout the fight.

## Changes

I switched the weapon motor to an A2212 because I already have one available, and it should provide enough power for this robot.

I also redesigned the weapon to make it cheaper to manufacture. The new design is estimated to cost around €30 to produce, compared to about €60 for the previous version, cutting the manufacturing cost in half.

### Details

I angled the main body armor so that opponent weapons are more likely to glance off instead of hitting it directly. The angled sides also reduce the chance of the robot getting stuck on its flat side if it is tipped over.

I also added a small removable cover so I can change the battery without removing the entire top plate or undoing all of the screws.

I also updated the weapon pulley by adding a bearing seat and pockets for M3 nuts. This allows the pulley to be securely bolted to the weapon.

## Pockets

This session, I added more pockets to the robot's top and bottom plates to reduce weight.

I also added slotted mounting holes so the motor position can be adjusted to properly tension the belt.

## Downsizing

I wanted to make the robot smaller because some of my local competitions have a 20 × 20 cm size limit.

First, I made the shufflers smaller and changed them to use silicone for traction instead of spikes, since the arenas have metal floors where spikes would not work.

**[INSERT SHUFFLER DESIGN PHOTOS HERE]**

To reduce the robot's height, I also switched to a 2207 brushless motor for the weapon. Any 2207 motor should provide enough power while keeping the design low profile.

**[INSERT MOTOR PHOTO HERE]**

Next, I arranged all of the components.

**[INSERT ELECTRONICS LAYOUT PHOTO HERE]**

After that, I designed the first version of the main body.

**[INSERT MAIN BODY PHOTO HERE]**

I then designed the top and bottom plates.

**[INSERT TOP AND BOTTOM PLATES PHOTOS HERE]**

I added pockets to create enough space for the battery.

**[INSERT BATTERY POCKET PHOTO HERE]**

Finally, I added angled armor so that opponent weapons are more likely to glance off instead of hitting directly.

**[INSERT ARMOR PHOTO HERE]**

And now it is finished.

**[INSERT FINAL CAD PHOTOS HERE]**

Then I proceeded to write my GitHub and BOM.

## The motor

After some more thought, I decided to switch back to the larger 2212 motor for the weapon. I already have this motor, and it provides significantly more power, which is needed for this design.

## Repository and electronics update

I added the required files to the repository and updated everything that needed to be changed.

I decided that I will buy the weapon myself and will use the money for the remote, weapon and drive ESC, and receivers. I found out that it is very crucial to have 2 receivers for reliability so the bot does not lose control.

I will use the RadioMaster Pocket as it was recommended to me by a lot of builders.

For the receivers, I will use XR2 Nano 2.4GHz ExpressLRS Receivers and reprogram them to PWM.
