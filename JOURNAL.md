# June 15, 2026

## Picking the Electronics

The first step was to research and identify all the required electronics for the robot.
<img width="1093" height="508" alt="Screenshot 2026-06-15 031915" src="https://github.com/user-attachments/assets/fa8d4fbb-dc53-4a64-b52f-bf727481251f" />


To maximize the weight available for the weapon, I chose Sobotz N20 1000 RPM motors for the drive system. Their high stall current is important because shuffler drive systems have a lot of resistance.

For the drive ESC, I selected a Malenki Nano because it is compact, has a built-in receiver, and supports 4S batteries.

For the weapon system, I initially chose a Repeat Robotics 2812 Hub Motor with a Flycolor X-Cross 50A BLHeli_32 ESC because they could provide the power needed for a large weapon disk.

For the battery and radio, I selected a Tattu 450mAh 4S LiPo battery and a FlySky FS-i6 transmitter, which I already owned.

## Shufflers

I researched how shuffler drive systems work and how to design them. After looking at several designs, I decided to use single-cam shufflers because they are compact and relatively simple to build.
<img width="438" height="513" alt="Screenshot 2026-06-10 143425" src="https://github.com/user-attachments/assets/b009175d-d01a-4dae-b302-197ad5f55ea3" />

I found a tutorial explaining how they work:

https://www.youtube.com/watch?v=BihBq9Li8uY

After understanding the mechanism, I proceeded to design my own shuffler system.

## The Weapon

I researched weapon designs and settled on a design optimized for rotational inertia, with most of the weight concentrated around the outer edge of the disk. After that, I designed the weapon.
<img width="616" height="655" alt="Screenshot 2026-06-11 125626" src="https://github.com/user-attachments/assets/7ded4e88-fbcd-4b6a-a1be-3be024bd5762" />


I also started working on the chassis, made further improvements to the shuffler mechanism, and continued refining the overall design. I added mounting pockets for components and improved the internal layout of the robot.

## Chassis

I continued working on the chassis and added several pockets to reduce weight where possible.
<img width="1035" height="652" alt="Screenshot 2026-06-15 034126" src="https://github.com/user-attachments/assets/0b687d38-9493-4a64-af94-3eebc2804588" />


I also researched suitable materials and settled on fiberglass for the top and bottom plates and hard TPU for the middle section. These materials were readily available and offered a good balance of strength and manufacturability.

## Feet and Chassis

During this session, I added more details to the chassis, including clearance for the weapon and a way to securely mount the battery.

<img width="540" height="637" alt="Screenshot 2026-06-11 161651" src="https://github.com/user-attachments/assets/d720b7ad-4b7c-45fe-a580-20323804dcea" />

I also made significant progress on the shuffler system. After researching traction solutions used by other robots, I decided to use spikes because the arena was expected to have a wooden floor.

## Additional Touches

During this session, I mounted the weapon motor, reinforced the top and bottom plates, and refined the overall design.
<img width="506" height="461" alt="Screenshot 2026-06-15 040601" src="https://github.com/user-attachments/assets/b534a7a2-9d1a-48ef-882a-5d13aedfb944" />


Several sharp edges were rounded because they could allow opponents to achieve better weapon engagements. I also added the electronics to the CAD model and finalized their placement within the chassis.


## Weapon Changes

I discovered that manufacturing my custom-designed weapon would cost approximately five times more than purchasing a pre-made weapon sold with the hub motor.
<img width="813" height="302" alt="Screenshot 2026-06-26 021600" src="https://github.com/user-attachments/assets/b0ee0aa6-f938-405c-9f84-fc248d89f364" />


Because of this, I decided that using the pre-made weapon was the more practical and cost-effective solution. An additional advantage was that the pre-made weapon was manufactured from a more suitable material.

With this, I considered Version 1 of the robot complete. However, I expected that future testing would reveal weaknesses, making further revisions and upgrades necessary.

# June 25, 2026

## Belt Drive

Most modern horizontal spinners use some form of belt drive because it helps absorb shocks and impacts, reducing the load transferred to the motor. It is also simpler to manufacture and often cheaper.
<img width="760" height="522" alt="Screenshot 2026-06-15 043116" src="https://github.com/user-attachments/assets/20d4e23b-ded1-4698-afd3-a31cb400a56b" />

For these reasons, I decided to switch to a belt-driven weapon system.

I also added mounting holes for the weapon.

## Arranging the Electronics

Since I switched to a belt drive, I needed to completely rearrange the electronics layout.
<img width="1022" height="658" alt="Screenshot 2026-06-25 194745" src="https://github.com/user-attachments/assets/0c53132f-c84a-4410-bc7f-2f93af578b78" />

For the weapon motor, I selected a T-Motor F90. It can produce over 1000 W of power and is available in high-KV variants, making it well suited for driving a weapon system.

# June 26, 2026

## Pulleys

The motor uses a 60T pulley while the weapon uses a 70T pulley, providing a slight reduction ratio.
<img width="355" height="598" alt="Screenshot 2026-06-26 012319" src="https://github.com/user-attachments/assets/481cd903-f164-4655-9cd4-978722ee068a" />


With this setup, the theoretical weapon speed was approximately 26,742 RPM.

I also designed the motor pulley to function as a small fan. While spinning, it should help cool the motor and allow it to maintain higher power throughout a match.

## Changes

I switched the weapon motor to an A2212 because I already owned one and it should provide sufficient power for the robot.

I also redesigned the weapon to reduce manufacturing costs. The new design was estimated to cost approximately €30 to produce compared to roughly €60 for the previous design.

<img width="685" height="546" alt="Screenshot 2026-06-26 012502" src="https://github.com/user-attachments/assets/17233c90-fe35-4614-8c52-230f16fb41f5" />


## Details

I angled the main body armor so that incoming weapons would be more likely to glance off rather than hit directly.

<img width="638" height="512" alt="Screenshot 2026-06-26 182223" src="https://github.com/user-attachments/assets/068393ed-acde-4304-899b-d486a2b10d75" />


The angled sides also reduce the chance of the robot becoming stuck on its side after being tipped over.

I added a small removable battery access cover so that the battery could be changed without removing the entire top plate.


I also updated the weapon pulley by adding a bearing seat and pockets for M3 nuts, allowing the pulley to be securely bolted to the weapon.



## Pockets

This session, I added additional pockets to the robot's top and bottom plates to reduce weight.

I also added slotted motor mounting holes so that the motor position could be adjusted to tension the belt properly.
<img width="1188" height="625" alt="Screenshot 2026-06-26 195921" src="https://github.com/user-attachments/assets/73a524f2-9358-4853-a9fe-a2e9fe931fe3" />

# June 27, 2026

## Downsizing

I wanted to make the robot smaller because some local competitions have a 20 × 20 cm size limit.

First, I reduced the size of the shufflers and switched from spikes to silicone traction because the arenas use metal floors where spikes would not be effective.
<img width="602" height="630" alt="Screenshot 2026-06-27 133447" src="https://github.com/user-attachments/assets/da08cb2c-cd94-42fb-b1da-4d0023bcc46c" />
<img width="392" height="380" alt="Screenshot 2026-06-27 132809" src="https://github.com/user-attachments/assets/e7c7f2b0-686e-4367-a7bb-4d7bf30d6278" />
<img width="832" height="561" alt="Screenshot 2026-06-27 135814" src="https://github.com/user-attachments/assets/33c7991c-c6da-4a4d-8b6a-627b21c2b0d7" />
<img width="967" height="408" alt="Screenshot 2026-06-27 135902" src="https://github.com/user-attachments/assets/cd2ac0a4-5fb8-4c3f-9827-d85513914f01" />



To reduce the robot's height, I switched to a 2207 brushless motor for the weapon. A 2207 motor should provide enough power while keeping the design low profile.

Next, I arranged all of the components and designed the first version of the main body.

I then designed the top and bottom plates and added pockets to create sufficient clearance for the battery.

Finally, I added angled armor so that opposing weapons would be more likely to glance off rather than strike directly.

At this point, the design was complete, and I proceeded to create the GitHub repository and bill of materials.

## The Motor

After additional consideration, I decided to switch back to the larger 2212 motor for the weapon.

<img width="202" height="223" alt="Screenshot 2026-06-27 143858" src="https://github.com/user-attachments/assets/e9fa8925-06f2-438d-a73d-560774641c02" />


I already owned this motor, and it provides significantly more power, which is required for this design.

I also decided to use the Sobotz screw switch. Since I could not find a CAD model for it, I planned to create one myself once the switch arrived.

## Repository and Electronics Update

I added the required files to the repository and updated everything that needed to be changed.

<img width="637" height="658" alt="633053864-d25b7a66-8fe4-4360-8cfa-0e0a3bf3526b" src="https://github.com/user-attachments/assets/910fb654-b2fc-45a8-93f6-060df8a5b7b1" />


I decided that I would purchase the weapon myself and use the available funding for the transmitter, weapon ESC, drive ESC, and receivers.

After speaking with other builders, I learned that using two receivers improves reliability and reduces the risk of losing control of the robot.

For the radio system, I chose the RadioMaster Pocket because it came highly recommended by experienced builders.

For the receivers, I selected XR2 Nano 2.4 GHz ExpressLRS receivers and planned to reprogram them for PWM output.
