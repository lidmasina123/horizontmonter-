## Picking the electronics

The first step was to do research and find all the needed electronics.
<img width="1093" height="508" alt="Screenshot 2026-06-15 031915" src="https://github.com/user-attachments/assets/c393c927-bae0-4ab9-9f32-960b55d1b663" />

To maximize the weight available for the weapon, I chose Sobotz N20 1000 RPM motors for the drive system. Their high stall current is important because shuffler drive systems have a lot of resistance.

For the drive ESC, I am using a Malenki Nano because it is compact, has a built-in receiver, and supports 4S batteries.

For the weapon system, I am using a Repeat Robotics 2812 Hub Motor with a Flycolor X-Cross 50A BLHeli_32 ESC because they can provide the power needed for a large weapon disk.

For the battery and radio, I am using a Tattu 450mAh 4S LiPo battery and a FlySky FS-i6 transmitter, which I already own.

## Shufflers

I researched how shuffler drive systems work and how to design them. After looking at several designs, I decided to use single-cam shufflers because they are compact and relatively simple to build.
<img width="438" height="513" alt="Screenshot 2026-06-10 143425" src="https://github.com/user-attachments/assets/697ea063-53f0-43c0-af22-a74c8dad9267" />

I found a great tutorial explaining how they work:

https://www.youtube.com/watch?v=BihBq9Li8uY

After understanding the mechanism, I proceeded to design my own shuffler system.

## The weapon

Today I researched weapon designs and settled on a design optimized for rotational inertia, with most of the weight concentrated around the outer edge of the disk. After that, I designed the weapon.
<img width="616" height="655" alt="Screenshot 2026-06-11 125626" src="https://github.com/user-attachments/assets/addd1cbf-9c8a-49b4-a981-cf4ec3a678bb" />

I also started working on the chassis, made further improvements to the shuffler mechanism, and continued refining the overall design. I added mounting pockets for components and improved the internal layout of the robot.

## Chassis

I continued working on the chassis and added several pockets for reducing weight where possible.
<img width="909" height="645" alt="Screenshot 2026-06-11 133314" src="https://github.com/user-attachments/assets/d6eecf7e-8ca3-428a-98b0-1e9f252ad947" />
<img width="1035" height="652" alt="Screenshot 2026-06-15 034126" src="https://github.com/user-attachments/assets/9b1762a6-28b9-4288-bd58-d7209ef13b71" />

I also researched what materials to use for the robot and settled on fiberglass for the top and bottom plates, with hard TPU used for the middle section. I chose these materials because they are readily available to me and provide a good balance of strength and manufacturability.

## Feet and chassis

During this session, I added more details to the chassis, including clearance for the weapon and a way to securely mount the battery.
<img width="540" height="637" alt="Screenshot 2026-06-11 161651" src="https://github.com/user-attachments/assets/11280921-e94f-461b-8b89-74701003242b" />
<img width="857" height="671" alt="Screenshot 2026-06-15 034429" src="https://github.com/user-attachments/assets/c3d2ee6d-23a7-4159-8cc6-b7a4fc1190da" />

I also made significant progress on the shuffler system. I looked at how other robots improve traction; some use silicone while others use spikes. Since the arena will have a wooden floor, I decided to use spikes for better grip.

## Additional touches

During this session, I mounted the weapon motor, reinforced the top and bottom plates, and smoothed out the overall design.
<img width="506" height="461" alt="Screenshot 2026-06-15 040601" src="https://github.com/user-attachments/assets/c96fde0f-3ff9-4659-aa38-3e52ea4370a5" />

I rounded several sharp edges because they could allow opponents to get better weapon engagements against my robot. I also added the electronics to the CAD model and finalized their placement within the chassis.
<img width="527" height="205" alt="Screenshot 2026-06-15 040548 (1)" src="https://github.com/user-attachments/assets/e0f9227d-0d08-47ed-951b-1f0b0886cd36" />

## The weapon – changes

I discovered that manufacturing my custom designed weapon would be approximately five times more expensive than purchasing the weapon that is sold together with the hub motor. Because of this, I decided that using the pre-made weapon would be the more practical and cost-effective option. Another bonus is that the pre-made weapon is made from a better suited metal.
<img width="760" height="522" alt="Screenshot 2026-06-15 043116" src="https://github.com/user-attachments/assets/a7ad9e88-ebe6-4bc5-9bf3-f4bddf178042" />

With this, I consider Version 1 of the robot complete. However, I will almost certainly build a Version 2 or even Version 3 in the future, as testing will likely reveal weaknesses in the design. It should be relatively easy to improve and upgrade the robot while reusing the same components.

## Belt drive

Most modern horizontal spinners use some form of belt drive, and for good reasons. A belt drive helps absorb shocks and impacts, reducing the load transferred to the motor. It is also simpler to manufacture and often cheaper.

For these reasons, I decided to switch to a belt-driven weapon system.

I also added mounting holes for the weapon.

## Arranging the electronics

Since I decided to switch to a belt drive, I needed to completely rearrange the electronics layout.
<img width="1022" height="658" alt="Screenshot 2026-06-25 194745" src="https://github.com/user-attachments/assets/5623e7d0-b833-441f-a4e9-86732c6381c4" />

For the weapon motor, I chose the T-Motor F90. It can produce over 1000 W of power and is available in a high-KV variant, which is uncommon for motors of this size. This makes it well suited for driving the weapon.

## Pulleys

The motor uses a 60T pulley, while the weapon uses a 70T pulley, giving a slight reduction. With this setup, the theoretical weapon speed is about 26,742 RPM, which is very high.
<img width="355" height="598" alt="Screenshot 2026-06-26 012319" src="https://github.com/user-attachments/assets/708fcd95-2941-458a-a2a9-87e033a86d89" />

I also designed the motor pulley to act as a small fan. As it spins, it should help cool the motor, allowing it to maintain high power throughout the fight.

## Changes

I switched the weapon motor to an A2212 because I already have one available, and it should provide enough power for this robot.
<img width="570" height="498" alt="Screenshot 2026-06-26 022456" src="https://github.com/user-attachments/assets/35492a97-7bc7-4d7f-ae8b-6cd365a7aa85" />


I also redesigned the weapon to make it cheaper to manufacture. The new design is estimated to cost around €30 to produce, compared to about €60 for the previous version, cutting the manufacturing cost in half.
<img width="813" height="302" alt="Screenshot 2026-06-26 021600" src="https://github.com/user-attachments/assets/7f710da4-5a65-4b4c-957f-91e06cf5305c" />

### Details

I angled the main body armor so that opponent weapons are more likely to glance off instead of hitting it directly. The angled sides also reduce the chance of the robot getting stuck on its flat side if it is tipped over.
<img width="638" height="512" alt="Screenshot 2026-06-26 182223" src="https://github.com/user-attachments/assets/368ba152-a833-45ed-be19-e934e6e7b475" />

I also added a small removable cover so I can change the battery without removing the entire top plate or undoing all of the screws.
<img width="595" height="658" alt="Screenshot 2026-06-27 134041" src="https://github.com/user-attachments/assets/29810685-6197-42f6-b9bb-5103e76dedcd" />

I also updated the weapon pulley by adding a bearing seat and pockets for M3 nuts. This allows the pulley to be securely bolted to the weapon.
<img width="938" height="592" alt="Screenshot 2026-06-26 183206" src="https://github.com/user-attachments/assets/a61778cc-9da0-48c9-9d92-f17366149f1e" />


## Pockets

This session, I added more pockets to the robot's top and bottom plates to reduce weight.

I also added slotted mounting holes so the motor position can be adjusted to properly tension the belt.

## Downsizing

I wanted to make the robot smaller because some of my local competitions have a 20 × 20 cm size limit.

First, I made the shufflers smaller and changed them to use silicone for traction instead of spikes, since the arenas have metal floors where spikes would not work.

<img width="923" height="491" alt="Screenshot 2026-06-27 133728" src="https://github.com/user-attachments/assets/8d7f5755-e63b-4a6b-b441-bc4bb8bf7d0b" />
<img width="602" height="630" alt="Screenshot 2026-06-27 133447" src="https://github.com/user-attachments/assets/168e5f24-fc36-4f5c-96b1-91855a018f1b" />
<img width="502" height="620" alt="Screenshot 2026-06-27 131445" src="https://github.com/user-attachments/assets/fb888ec9-6f8a-451f-bc90-00082e30aad5" />
<img width="832" height="561" alt="Screenshot 2026-06-27 135814" src="https://github.com/user-attachments/assets/1fc2fd7a-d232-4fb5-8ccf-aa8c2330491b" />


To reduce the robot's height, I also switched to a 2207 brushless motor for the weapon. Any 2207 motor should provide enough power while keeping the design low profile.



Next, I arranged all of the components.



After that, I designed the first version of the main body.


I then designed the top and bottom plates.



I added pockets to create enough space for the battery.



Finally, I added angled armor so that opponent weapons are more likely to glance off instead of hitting directly.



And now it is finished.


Then I proceeded to write my GitHub and BOM.

## The motor

After some more thought, I decided to switch back to the larger 2212 motor for the weapon. I already have this motor, and it provides significantly more power, which is needed for this design.
<img width="202" height="223" alt="Screenshot 2026-06-27 143858" src="https://github.com/user-attachments/assets/39cc7c5e-8961-4682-8442-b95a0a61c216" />

## Repository and electronics update

I added the required files to the repository and updated everything that needed to be changed.
<img width="1281" height="461" alt="Screenshot 2026-06-27 144711" src="https://github.com/user-attachments/assets/eafa7e94-4ff6-4389-b7fd-078a5a928a68" />

I decided that I will buy the weapon myself and will use the money for the remote, weapon and drive ESC, and receivers. I found out that it is very crucial to have 2 receivers for reliability so the bot does not lose control.

I will use the RadioMaster Pocket as it was recommended to me by a lot of builders.

For the receivers, I will use XR2 Nano 2.4GHz ExpressLRS Receivers and reprogram them to PWM.
