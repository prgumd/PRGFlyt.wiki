# Hardware Setup for the PRGHusky

## Table of Contents


## What is PRG Husky?
PRGHusky is a modified Bebop 2 quadrotor mated to a down-facing stereo camera with an IMU, a front facing monocular camera and an Intel Up computing board. It was originally designed for use in ENAE 788M: Hands-on autonomous aerial robotics course at University of Maryland, College Park. 

## Bill of Materials
| Item     		|      Qty        |  Cost (USD) |  Sourcing Link(s) |
|----------|-------------  |------ | ------ |
| Parrot Bebop 2 Refurbished |  1 | 220 | |
| Tara Stereo Camera |  1 | 299 | |
| Leopard Imaging Mono Camera |  1 | 229 | |
| Intel Up Board |  1 | 159 | |
| Carbon Fiber |  1 | 30 | |
| Pololu 5V 5A regulator |  1 | 15 | |
| WiFi Dongle |  1 | 14 | |
| USB Cables |  2 | 30 | |
| Bolts, Nuts and Standoffs  |  - | 25 | |


### Details on required Bolts, Nuts and Standoffs
| Item     		|      Qty        |  
|----------|-------------  |
| 6 mm M2 Bolts  |  4 | 
| 12 mm M2 Bolts  |  4 | 
| 16 mm M2 Bolts  |  8 | 
| 20 mm M2 Bolts  |  4 | 
| M2 Nuts  |  36 | 
| 6 mm Nylon M3 F-F Standoff  |  4 | 
| 12 mm M3 Bolts  |  8 | 
| 20 mm Nylon M3 M-F Standoff  |  12 | 
| M3 Nuts  |  4 |

### Tools and Miscellaneous Items Required
- M2 and M3 Allen keys 
- T5 Screwdriver
- Electrical Tape
- Kapton High Heat Insulation Tape
- Hot Glue Gun with sticks
- Soldering Iron with Solder 
- 22 AWG Wire
- Liquid Electrical Tape

## Where to get watercut and 3D printing done?


## Assembly Instructions

Note that doing this to your Bebop 2 will void all it's warranty!

1. Gather all your tools and the Parrot Bebop 2.
<img src="Images/PRGHusky/PRGHuskyAssembly/1.png" width="480">

2. Remove the battery.
<img src="Images/PRGHusky/PRGHuskyAssembly/2.png" width="480">

3. Remove the screws holding the nose cone.
<img src="Images/PRGHusky/PRGHuskyAssembly/3.png" width="480">

4.  Pop the nose cone out. Be gentle as the nose cone houses the GPS and IMU assembly which is quite sensitive.
<img src="Images/PRGHusky/PRGHuskyAssembly/4.png" width="480">

5. Remove the screws holding the GPS assembly in place and bend the assembly over. Again be very very gently. 
<img src="Images/PRGHusky/PRGHuskyAssembly/5.png" width="480">

The ribbon cable shown below is very very sensitive and hard to source. The bebop won't arm if this cable is damaged or broken. 
<img src="Images/PRGHusky/PRGHuskyAssembly/6.png" width="480">

6. Remove the screws shown, remove the clip holding the camera cable in place (like a LEGO) and finally remove the camera. 
<img src="Images/PRGHusky/PRGHuskyAssembly/7.png" width="480">

Now, you should have the camera module separated from the Bebop 2 (we won't use this).  

<img src="Images/PRGHusky/PRGHuskyAssembly/8.png" width="480">

7. Re-mount the GPS unit by putting back the screws we removed in the last step. (Don't forget to put the screws which hold the metal bracket to the base before mounting the GPS unit).
<img src="Images/PRGHusky/PRGHuskyAssembly/9.png" width="480">

7. Remove the screws shown on all four legs.
<img src="Images/PRGHusky/PRGHuskyAssembly/10.png" width="480">

Remove the landing legs of rear motors first.
<img src="Images/PRGHusky/PRGHuskyAssembly/11.png" width="480">

The front legs house the WiFi antenna, be gentle and slide the antenna out. Then remove the landing legs.
<img src="Images/PRGHusky/PRGHuskyAssembly/12.png" width="480">

8. Remove the screws which hold the molex connector in place, then pull the molex connector out and bend the molex connector out.
<img src="Images/PRGHusky/PRGHuskyAssembly/13.png" width="480">

9. Remove the motor mounting screws as shown below.
<img src="Images/PRGHusky/PRGHuskyAssembly/14.png" width="480">

10. Once all the motors have been removed, you'll have two motors labelled A (anti-clockwise) and two labelled C (clock-wise).
<img src="Images/PRGHusky/PRGHuskyAssembly/15.png" width="480">

11. Now remove the bottom bushings by unscrewing the four black disk like screws shown below.
<img src="Images/PRGHusky/PRGHuskyAssembly/16.png" width="480">

12. Don't worry if the whole thread is out. Just remove the black disk part and re-screw the thread back in.
<img src="Images/PRGHusky/PRGHuskyAssembly/17.png" width="480">

13. Disconnect the WiFi anetenna like a LEGO from it's wire. The terminal on the end of the cable is sensitive so be gentle.
<img src="Images/PRGHusky/PRGHuskyAssembly/18.png" width="480">

14. Now, you should have the Bebop motorboard free of all the compomnents we don't need.
<img src="Images/PRGHusky/PRGHuskyAssembly/19.png" width="480">

15. Pop the bushings out. We'll need these soon.
<img src="Images/PRGHusky/PRGHuskyAssembly/20.png" width="480">

16. Assuming that you've downloaded these CAD files and got them water cut following the instructions given here, let's proceed to the next step. Assemble the PRG Husky frame. You'll need a 12 mm M3 screw, 3 x 20 mm M3 M-F Nylon stand offs per arm. 
<img src="Images/PRGHusky/PRGHuskyAssembly/21.png" width="480">

The assembled frame should look like this (place the arms on top, the side where stand offs will be used):
<img src="Images/PRGHusky/PRGHuskyAssembly/22.png" width="480">

17. Insert the bushings into the big holes in the Husky frame and screw the Bebop motherboard to the Husky frame. Note that the holes closer to the edge indicate the rear side.
<img src="Images/PRGHusky/PRGHuskyAssembly/23.png" width="480">

18. Mount the bebop 2 motors onto the Husky. Note that the orientation of motors is the same as that of the bebop 2 which is opposite of the convention. When looking from the top (not shown in image) top right and bottom left motors are clockwise and vice-versa. You'll need 3 x 6 mm M2 screws and 3 x 2 nuts for each motor. Feel free to use a 4 mm M2 screw if you have one (you won't need the scews in this case). Also, note that when you connect the motor cables back, the back side motors are criss crossed in connection, i.e., right side connection goes to the left side motor and so on. However, the front side motots are direct, i.e.,  right side connection goes to the right side motor. 
<img src="Images/PRGHusky/PRGHuskyAssembly/24.png" width="480">

19. Now, let's mount the mono camera to the base. Download this CAD file and get it 3D printed in any material of your liking, we suggest ONYX. You'll need 2 x 16 mm M3 screws and 2 M3 nuts.
<img src="Images/PRGHusky/PRGHuskyAssembly/25.png" width="480">

Once the camera is mounted, it should look something like this:
<img src="Images/PRGHusky/PRGHuskyAssembly/26.png" width="480">

20. Now, let's mount the stereo camera. Start by removing the Tara stereo camera from it's base. Note that THIS WILL VOID YOUR TARA'S WARRANTY. Now, download this CAD file and get it 3D printed in any material of your liking, we suggest ONYX. 
<img src="Images/PRGHusky/PRGHuskyAssembly/27.png" width="480">

21. Now, add mounting screwws to the 3D printed Tara mount. You'll need 3 x 12 mm M2 screws and 3 nuts (1 per screw). 
<img src="Images/PRGHusky/PRGHuskyAssembly/28.png" width="480">

22. Attach the Tara camera onto it's 3D printed mount. Then add M3 screws to attach the mount to Husky frame ( We'll use 4 x 16 mm M3 screws for this).
<img src="Images/PRGHusky/PRGHuskyAssembly/29.png" width="480">

23. Use 2 M3 nuts as spacers on back side for each top screw. This is needed since the bottom part is lifted by the black discs used for bushings.   
<img src="Images/PRGHusky/PRGHuskyAssembly/30.png" width="480">

24. Mount the Tara to base plate with M3 nuts as necessary.
<img src="Images/PRGHusky/PRGHuskyAssembly/31.png" width="480">

25. Use electrical tape to secure motor cables to the base.
<img src="Images/PRGHusky/PRGHuskyAssembly/32.png" width="480">

26. Attach the antenna and secure the antenna to the base with electrical tape.
<img src="Images/PRGHusky/PRGHuskyAssembly/33.png" width="480">

26. Download the CAD file from here and get it 3D printed in any material of your liking, we suggest ONYX. Now, mount the Intel Up board to it's 3D printed bracket using 4 x 6 mm M2 screws and nuts. 
<img src="Images/PRGHusky/PRGHuskyAssembly/34.png" width="480">

27. Secure the bracket onto the M3 nylon spacers on the PRG Husky and secure them with 4 x 6 mm M3 F-F Nylon standoffs.
<img src="Images/PRGHusky/PRGHuskyAssembly/35.png" width="480">

28. Remove the original brass spacers and screws from the leopard imaging camera. The download this CAD file and get it 3D printed in any material of your liking, we suggest ONYX. Now, use 4 x 20 mm M2 screws to attach the mono camera casing to the camera. 
<img src="Images/PRGHusky/PRGHuskyAssembly/36.png" width="480">

29. Screw the camera to the base. Be careful and tighten each screw a few turns and rotate the sequence. Do not try to tighten one screw at a time completetly, this will break the camera PCB and the mount. 
<img src="Images/PRGHusky/PRGHuskyAssembly/37.png" width="480">

30. Now, let's do a flight test of our "almost" complete PRG Husky. 
<img src="Images/PRGHusky/PRGHuskyAssembly/38.png" width="480">

31. Go to your app store (apple store for iOS or google play store for andoroid) on your phone and download the Parrot Free Flight Pro app. 
<img src="Images/PRGHusky/PRGHuskyAssembly/39.png" width="480">

Now, switch on your PRG Husky in a netted area, connect to the parrot's WiFi on your phone and open the free flight app. Fly the PRG Husky around in Video mode (don't use sport mode just yet as it can make the quadrotor unstable due to all the added weight). Test for movement in all axes (front and back, up and down, left and right). Make sure all the movement work as expected. PRG Husky will not be as stable as bebop was because we haven't tuned the gains yet. Do not worry as long as it's not crashing. 

A sample flight test video is shown below:

ADD VIDEO!!!!

32. Now, let's add the power supply for our Intel Up Board. Before proceeding, disconnect the battery (THIS IS IMPORTANT!). Start by removing the screws which connects the GPS unit to the bebop motherboard. Again be gentle as the ribbon cable connecting the GPS unit is very very sensitive and hard to source.
<img src="Images/PRGHusky/PRGHuskyAssembly/40.png" width="480">

33. We need to solder 22 AWG wires for the battery terminals. Be careful and solder quickly as the terminals tend to melt if exposed to heat for a long time. Here, we use a red wire for positive terminal and a black wire for negative terminal for better color coding. Intertwine the battery wires to reduce capacitance. Knot the wires onto the metal bracket for reducing stress on wires in-case of a crash. Use liquid electical tape to insulate the terminals.
<img src="Images/PRGHusky/PRGHuskyAssembly/41.png" width="480"> 

Now, put the GPS unit back on.

34. The pololu 5V 5A regulator takes in the battery voltage and gives out regulated 5V at a maximum of 5A. Solder the wires from the battery to the Vin ports. Be careful of the polarity. 
<img src="Images/PRGHusky/PRGHuskyAssembly/42.png" width="480"> 

35. Now, use the barrel jack connector and connect it to the Vout ports. The positive of the barrel jack is the inside part and the jacket of the barrel jack is the negative/ground.
 <img src="Images/PRGHusky/PRGHuskyAssembly/43.png" width="480"> 

36. Insulate the bottom part of the pololu regulator with Kapton tape (usage of regular electrical tape here is NOT recommended if you are planning to run computationally heavy stuff on the Up board). Use liquid electical tape to insulate the solder joints.   
<img src="Images/PRGHusky/PRGHuskyAssembly/44.png" width="480"> 

37. Secure the pololu regulator to the Husky frame using electrical tape. 
<img src="Images/PRGHusky/PRGHuskyAssembly/45.png" width="480"> 

38. Plug in a charged battery back in and then plug the barrel jack to the Intel Up board. The blue light should light up and the fan should spin if everything was done correctly. 
<img src="Images/PRGHusky/PRGHuskyAssembly/46.png" width="480"> 

39. Now plug in the USB cables to the cameras and the WiFi module. 
<img src="Images/PRGHusky/PRGHuskyAssembly/47.png" width="480"> 

40. Congratulations! the hardware setup for the PRGHusky is now complete. Now proceed to the software setup. 
<img src="Images/PRGHusky/PRGHuskyAssembly/48.png" width="480"> 