# Hardware and Software Setup for the PRGWhippet

## Table of Contents
Notes about Whippet dog
- [1. PRGWhippet Configuration](#config)
- [2. What Is PRGWhippetAlpha?](#prgwhippetalpha)
	- [2.1. Bill Of Materials](#bomalpha)
		- [2.1.1. Details On Required Bolts, Nuts and Standoffs](#boltsalpha)
		- [2.1.2. Tools And Miscellaneous Items Required](#toolsalpha)
	- [2.2. Where Can I Get Watercutting And 3D Printing Done?](#watercuttingalpha)
	- [2.3. Assembly Instructions](#assemblyalpha)


## 1. PRGWhippet Configuration
<a name="config"/>
PRGWhippet comes in the following configurations (Click on the name for hardware and software setup).

| Config 	|   Autopilot Software        | 
|----------|-------------  | 
| [PRGWhippetAlpha](#prgwhippetalpha) |  [Ardupilot](http://ardupilot.org)  |

## 2. What Is PRGWhippetAlpha?
<a name="prgwhippetalpha"/>

PRGWhippetAlpha is a 110-160 size nano quadrotor built from scratch using the Ardupilot based flight controllers. 


## 2.1. Bill Of Materials
<a name="bomgamma"/>

| Item     		|      Qty        |  Price/Item (USD) | Cost (USD) |  Sourcing Link(s) |
|----------|-------------  |------ | ------ | ------ |
| T-Motor F20-II 3750 KV Motors |  4 | 18 | 72 | [Link](https://www.getfpv.com/tiger-motor-f20ii-1408-3750kv-brushless-motor.html) |
| Lumenier 35A 4In1 ESC |  1 | 60 | 60 | [Link](https://www.getfpv.com/lumenier-blheli-32-35a-4-in-1-esc-2-4s-w-bec-3a-12v-1a-5v-dshot-1200.html) |
| Hobbypower PX4Flow v1.3.1 |  1 | 62 | 62 | [Link](https://www.amazon.com/Hobbypower-PX4FLOW-Optical-PIXHAWK-Control/dp/B01FJVF1QM/ref=asc_df_B01FJVF1QM/?tag=hyprod-20&linkCode=df0&hvadid=309839945011&hvpos=1o5&hvnetw=g&hvrand=3874390054812292320&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9007733&hvtargid=pla-568554353016&psc=1&tag=&ref=&adgrpid=61059095029&hvpone=&hvptwo=&hvadid=309839945011&hvpos=1o5&hvnetw=g&hvrand=3874390054812292320&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9007733&hvtargid=pla-568554353016) |
| TFMini Lidar Module |  1 | 45 | 45 | [Link](https://www.sparkfun.com/products/14588) |
| Carbon Fiber 200mm x 300mm x 2mm |  1 | 26 | 26 | [Link](https://www.amazon.com/dp/B07YD4W4F3/ref=twister_B07YH8RM5V?_encoding=UTF8&psc=1) |
| Tattu 3S Battery 850mAh |  1 | 14.5 | 14.5 | [Link](https://www.amazon.com/TATTU-850mAh-Battery-Racing-Quadcopters/dp/B07218SB7L/ref=sr_1_2_sspa?keywords=tattu+3s+battery+850mah&qid=1570777700&s=toys-and-games&sr=1-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyN003TkZDWVlKWFMmZW5jcnlwdGVkSWQ9QTA0MjA0MzMzOTFYSVg5RzNRVzBPJmVuY3J5cHRlZEFkSWQ9QTAzMDcwODQxN1YwUVgzMkNDMzlOJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==) |
| Spektrum DSMX Reciever |  1 | 23 | 23 | [Link](https://www.amazon.com/Spektrum-DSMX-Quad-Receiver-Diversity/dp/B01ABV7K5A/ref=sr_1_2?crid=1QV0X2YDYY3MP&keywords=spektrum+receiver&qid=1570777802&sprefix=spektrum+%2Caps%2C156&sr=8-2) |
| Holybro Kakute F7 AIO Flight Controller |  1 | 50 | 50 | [Link](https://www.getfpv.com/holybro-kakute-f7-aio-flight-controller.html) |
| Intel Up Core | 1 | 169 | 169 | [Link](https://up-shop.org/up-core/271-up-core.html#/107-up_core-atom_x5_z8350_4gb_ram_64gb_emmc_on_board) |
| Pololu 5V 5A Regulator | 1 | 15 | 15 | [Link](https://www.amazon.com/Pololu-Step-Down-Voltage-Regulator-D24V50F5/dp/B01M659ER2/ref=sr_1_1?keywords=pololu+5A&qid=1571253510&sr=8-1) |
| RayCorp 3030x4 Propeller | 1 | 15 | 15 | [Link](https://www.amazon.com/RAYCorp-4-blades-Propellers-Quadcopter-Multirotor/dp/B01L2596CE/ref=sr_1_10?keywords=3+in+propeller+raycorp&qid=1573925920&sr=8-10) |
| Spektrum DXe Transmitter | 1 | 63 | 63 | [Link](https://www.getfpv.com/dxe-dsmx-2-4ghz-sport-transmitter.html) |

Note that the above table represents the Bill Of Materials for the best performance quadrotor which are tested, i.e., highest thrust to weight ratio, the best reliable components and best computer that can fit in the maximum size of 160 mm. Some alternate motor and ESC choices are given in the following tables. 

| Item     		|      Qty        |  Price/Item (USD) | Cost (USD) |  Sourcing Link(s) | Propeller Pairing |
|----------|-------------  |------ | ------ | ------ | ------ |
| T-Motor F20-II 3750 KV Motors |  4 | 18 | 72 | [Link](https://www.getfpv.com/tiger-motor-f20ii-1408-3750kv-brushless-motor.html) | [3030x4](https://www.amazon.com/RAYCorp-4-blades-Propellers-Quadcopter-Multirotor/dp/B01L2596CE/ref=sr_1_10?keywords=3+in+propeller+raycorp&qid=1573925920&sr=8-10)|
| EMAX RS1306B 4000KV Motors | 4 | 11 | 44 | [Link](https://emaxmodel.com/rs1306-version-2-brushless-racing-motor.html) | [3030x4](https://www.amazon.com/RAYCorp-4-blades-Propellers-Quadcopter-Multirotor/dp/B01L2596CE/ref=sr_1_10?keywords=3+in+propeller+raycorp&qid=1573925920&sr=8-10) |
| T-Motor F15 6000KV Motors | 4 | 15 | 60 | [Link](https://www.getfpv.com/tmotor-f15-1106-6000kv-motor.html) | [2040x3](https://www.amazon.com/GEMFAN-Propellers-Triblade-Compatible-6200-10000KV/dp/B075JFZCH9/ref=sr_1_4?keywords=gemfan+2040&qid=1572851925&sr=8-4) [2540x3](https://www.amazon.com/GEMFAN-Propellers-Triblade-Compatible-6200-10000KV/dp/B0772PBCZJ/ref=sr_1_4?keywords=gemfan%2B2040&qid=1572851925&sr=8-4&th=1) | EMAX RS1104 5250KV Motor Set | 1 | 50 | 50 | [Link](https://emaxmodel.com/emax-rs1104-5250kv-brushless-motors-with-prop-t2345-combo.html) | [2345x3](https://www.amazon.com/RAYCorp-3-Blades-2-3x4-5x3-Propellers-Pieces/dp/B07H1JNVXC/ref=sr_1_1_sspa?keywords=2345+propeller&qid=1573926718&s=toys-and-games&sr=1-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExOUVXSjMyS0haRjU0JmVuY3J5cHRlZElkPUExQzZUNEpOSFpaMFE2JmVuY3J5cHRlZEFkSWQ9QTA1MjcwNjlVNUI2RDEwVEJJMUImd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl) |
| Lumenier RX1306-7 4000KV Motor | 4 | 15 | 60 | [Link](https://www.getfpv.com/lumenier-rx1306-7-4000kv-motor.html) | [3030x4](https://www.amazon.com/RAYCorp-4-blades-Propellers-Quadcopter-Multirotor/dp/B01L2596CE/ref=sr_1_10?keywords=3+in+propeller+raycorp&qid=1573925920&sr=8-10) |


| Item     		|      Qty        |  Price/Item (USD) | Cost (USD) |  Sourcing Link(s) |
|----------|-------------  |------ | ------ | ------ | 
| DYS 4In1 BLHeli_S ESC | 1 | 39 | 39 | [Link](https://www.getfpv.com/dys-f20a-4-in-1-esc-blheli-s-dshot.html) |
| Lumenier 35A 4In1 ESC |  1 | 60 | 60 | [Link](https://www.getfpv.com/lumenier-blheli-32-35a-4-in-1-esc-2-4s-w-bec-3a-12v-1a-5v-dshot-1200.html) |
| T-Motor F45A BLHeli_32 4In1 ESC | 1 | 64 | 64 | [Link](https://www.getfpv.com/t-motor-f45a-3-6s-blheli-32-4-in-1-esc.html) |

A cost effective motor + ESC combo will be to use EMAX RS1306B 4000KV Motors with a DYS 4In1 BLHeli_S ESC (not that this ESC is ot BLHeli_32). The smoothest performance will be obtained using any T-Motor motor with the T-Motor 45A ESC.

```diff
- Also note that, [EMAX Bullet Series of ESCs](https://emaxmodel.com/electronics.html/esc/bullet-series-esc.html) have some problems working with various autopilots and it is highly recommended to avoid them.
```


### 3.1.1. Details On Required Bolts, Nuts and Standoffs
<a name="boltsalpha"/>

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

### 3.1.2. Tools And Miscellaneous Items Required
<a name="toolsalpha"/>

- [M2 and M3 Allen keys](https://www.amazon.com/HORUSDY-Wrench-Metric-30-Piece-0-7mm-10mm/dp/B075BZGJJK/ref=sxin_3_ac_d_rm?ac_md=2-2-YWxsZW4ga2V5IHNldCBtZXRyaWM%3D-ac_d_rm&crid=15U26GHBUJTIE&keywords=allen+key+set&pd_rd_i=B075BZGJJK&pd_rd_r=df5648de-7140-4907-a1c0-219867db27fd&pd_rd_w=J54eg&pd_rd_wg=NKUC8&pf_rd_p=404c4843-2c96-4d0d-a5fe-2b0598693e61&pf_rd_r=G4WWY2AK6JJB4S5A2HFP&qid=1568012010&s=gateway&sprefix=allen+keys%2Caps%2C185) 
- [T5 Screwdriver](https://www.amazon.com/Nanch-Precision-Screwdriver-Smartphone-Electronics/dp/B00QZLV03O/ref=sr_1_23?crid=2TU1ZVB0LVV45&keywords=micro+screwdriver+bit+set&qid=1561587679&s=gateway&sprefix=screwdriver+bit+set+micro%2Caps%2C147&sr=8-23)
- [Electrical Tape](https://www.amazon.com/Cambridge-Electrical-Black-Professional-Listed/dp/B0143LD8QY/ref=sr_1_5?keywords=electrical+tape&qid=1568012098&s=gateway&sr=8-5)
- [Kapton High Heat Insulation Tape](https://www.amazon.com/Heat-Temperature-Resistant-Adhesive-Electric/dp/B00W3FAFP0/ref=sr_1_4?keywords=Kapton+Tape&qid=1565028318&s=gateway&sr=8-4)
- [Hot Glue Gun with sticks](https://www.amazon.com/Gorilla-8401515-Hot-Glue-Sticks/dp/B07K798MK9/ref=sr_1_6?keywords=hot+glue+gun&qid=1561587451&s=gateway&sr=8-6)
- [Soldering Iron with Solder](https://www.amazon.com/Weller-WE1010NA-Digital-Soldering-Station/dp/B077JDGY1J/ref=sr_1_1_sspa?keywords=weller+soldering+station&qid=1568012414&s=gateway&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExQUZPTTUwUURHRlBPJmVuY3J5cHRlZElkPUEwODk2Nzk4MlNCNTlEREdIQVE3MSZlbmNyeXB0ZWRBZElkPUEwNDExNTc1MkpETE1GSURUWVhONSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) 
- [22 AWG Wire](https://www.amazon.com/65-6ft-Extension-JACKYLED-Strips-Single/dp/B00QTCBZ4I/ref=sr_1_6?keywords=22+awg+wire&qid=1568012452&s=gateway&sr=8-6)
- [Liquid Electrical Tape](https://www.amazon.com/Gardner-Bender-07315001126-LTB-400-Electrical/dp/B000FPAN2K/ref=sr_1_3?crid=25BBHDF4HPIDA&keywords=liquid+electrical+tape&qid=1568012474&s=gateway&sprefix=liquid+eletric+%2Caps%2C246&sr=8-3)

## 3.2. Where Can I Get Water-jet Cutting And 3D Printing Done?
<a name="watercuttingalpha"/>

For University of Maryland, College Park students use Terrapin Works service and submit jobs through [Papercut](https://maker.umd.edu/user) server. Others can use an online service such as [this](https://www.3dsystems.com/on-demand-manufacturing?utm_medium=search&utm_source=bing&utm_campaign=70134000001YYzG&utm_term=3d+printing+service&utm_content=ODM+-+General+-+English&msclkid=b0f4b67de4e819900839eb081d4a36fd&gclid=CLT3gMSWw-QCFVDxswod2D4D5g&gclsrc=ds) and [this](https://dragonplate.com/cnc-cutting-service) or use your own 3D printer/water-jet cutter. 

## 3.3. Assembly Instructions
<a name="assemblyalpha"/>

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

16. Assuming that you've downloaded [these CAD files](https://drive.google.com/open?id=1-gLSbb3okbUfC8rDvguiK2fusa7k1nGE) and got them water cut following the instructions given here, let's proceed to the next step. Assemble the PRG Husky frame. You'll need a 12 mm M3 screw, 3 x 20 mm M3 M-F Nylon stand offs per arm. 
<img src="Images/PRGHusky/PRGHuskyAssembly/21.png" width="480">

The assembled frame should look like this (place the arms on top, the side where stand offs will be used):
<img src="Images/PRGHusky/PRGHuskyAssembly/22.png" width="480">

17. Insert the bushings into the big holes in the Husky frame and screw the Bebop motherboard to the Husky frame. Note that the holes closer to the edge indicate the rear side.
<img src="Images/PRGHusky/PRGHuskyAssembly/23.png" width="480">

18. Mount the bebop 2 motors onto the Husky. Note that the orientation of motors is the same as that of the bebop 2 which is opposite of the convention. When looking from the top (not shown in image) top right and bottom left motors are clockwise and vice-versa. You'll need 3 x 6 mm M2 screws and 3 x 2 nuts for each motor. Feel free to use a 4 mm M2 screw if you have one (you won't need the scews in this case). Also, note that when you connect the motor cables back, the back side motors are criss crossed in connection, i.e., right side connection goes to the left side motor and so on. However, the front side motots are direct, i.e.,  right side connection goes to the right side motor. 
<img src="Images/PRGHusky/PRGHuskyAssembly/24.png" width="480">

19. Now, let's mount the mono camera to the base. Download [this CAD file](https://drive.google.com/open?id=1T3iN2jPZUW63cB1u6IvncAOe4b_T6O8g) and get it 3D printed in any material of your liking, we suggest ONYX. You'll need 2 x 16 mm M3 screws and 2 M3 nuts.
<img src="Images/PRGHusky/PRGHuskyAssembly/25.png" width="480">

Once the camera is mounted, it should look something like this:
<img src="Images/PRGHusky/PRGHuskyAssembly/26.png" width="480">

20. Now, let's mount the stereo camera. Start by removing the Tara stereo camera from it's base. Note that THIS WILL VOID YOUR TARA'S WARRANTY. Now, download [this CAD file](https://drive.google.com/open?id=1VedNzW0OnD1R4_IF8PuoEiTCml54Ecqh) and get it 3D printed in any material of your liking, we suggest ONYX. 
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

26. Download the [CAD file from here](https://drive.google.com/open?id=1_tArzeUhIMuVVfqikfPFipA13dr-jtlq) and get it 3D printed in any material of your liking, we suggest ONYX. Now, mount the Intel Up board to it's 3D printed bracket using 4 x 6 mm M2 screws and nuts. 
<img src="Images/PRGHusky/PRGHuskyAssembly/34.png" width="480">

27. Secure the bracket onto the M3 nylon spacers on the PRG Husky and secure them with 4 x 6 mm M3 F-F Nylon standoffs.
<img src="Images/PRGHusky/PRGHuskyAssembly/35.png" width="480">

28. Remove the original brass spacers and screws from the leopard imaging camera. The download [this CAD file](https://drive.google.com/open?id=1oLnFmpM4XLtRPCOqyL4J2--rFFlKRlaB) and get it 3D printed in any material of your liking, we suggest ONYX. Now, use 4 x 20 mm M2 screws to attach the mono camera casing to the camera. 
<img src="Images/PRGHusky/PRGHuskyAssembly/36.png" width="480">

29. Screw the camera to the base. Be careful and tighten each screw a few turns and rotate the sequence. Do not try to tighten one screw at a time completetly, this will break the camera PCB and the mount. 
<img src="Images/PRGHusky/PRGHuskyAssembly/37.png" width="480">

31. Download the [CAD files from here](https://drive.google.com/open?id=1Rq46_PchOgWrGrtsRlBKVREe4B2mpOnG) and get 4 copies of the landing legs 3D printed in any material of your liking, we suggest ONYX. Attach the landing legs using 2 x 16 mm M2 bolts and nuts per leg. 
<img src="Images/PRGHusky/PRGHuskyAssembly/49.png" width="480">

32. Now, let's do a flight test of our "almost" complete PRG Husky. 
<img src="Images/PRGHusky/PRGHuskyAssembly/38.png" width="480">

33. Go to your app store (apple store for iOS or google play store for andoroid) on your phone and download the Parrot Free Flight Pro app. 
<img src="Images/PRGHusky/PRGHuskyAssembly/39.png" width="480">

Now, switch on your PRG Husky in a netted area, connect to the parrot's WiFi on your phone and open the free flight app. Fly the PRG Husky around in Video mode (don't use sport mode just yet as it can make the quadrotor unstable due to all the added weight). Test for movement in all axes (front and back, up and down, left and right). Make sure all the movement work as expected. PRG Husky will not be as stable as bebop was because we haven't tuned the gains yet. Do not worry as long as it's not crashing. 

A sample flight test video is shown below:

ADD VIDEO!!!!

34. Now, let's add the power supply for our Intel Up Board. Before proceeding, disconnect the battery (THIS IS IMPORTANT!). Start by removing the screws which connects the GPS unit to the bebop motherboard. Again be gentle as the ribbon cable connecting the GPS unit is very very sensitive and hard to source.
<img src="Images/PRGHusky/PRGHuskyAssembly/40.png" width="480">

35. We need to solder 22 AWG wires for the battery terminals. Be careful and solder quickly as the terminals tend to melt if exposed to heat for a long time. Here, we use a red wire for positive terminal and a black wire for negative terminal for better color coding. Intertwine the battery wires to reduce capacitance. Knot the wires onto the metal bracket for reducing stress on wires in-case of a crash. Use liquid electical tape to insulate the terminals.
<img src="Images/PRGHusky/PRGHuskyAssembly/41.png" width="480"> 

Now, put the GPS unit back on.

36. The pololu 5V 5A regulator takes in the battery voltage and gives out regulated 5V at a maximum of 5A. Solder the wires from the battery to the Vin ports. Be careful of the polarity. 
<img src="Images/PRGHusky/PRGHuskyAssembly/42.png" width="480"> 

37. Now, use the barrel jack connector and connect it to the Vout ports. The positive of the barrel jack is the inside part and the jacket of the barrel jack is the negative/ground.
 <img src="Images/PRGHusky/PRGHuskyAssembly/43.png" width="480"> 

38. Insulate the bottom part of the pololu regulator with Kapton tape (usage of regular electrical tape here is NOT recommended if you are planning to run computationally heavy stuff on the Up board). Use liquid electical tape to insulate the solder joints.   
<img src="Images/PRGHusky/PRGHuskyAssembly/44.png" width="480"> 

39. Secure the pololu regulator to the Husky frame using electrical tape. 
<img src="Images/PRGHusky/PRGHuskyAssembly/45.png" width="480"> 

40. Plug in a charged battery back in and then plug the barrel jack to the Intel Up board. The blue light should light up and the fan should spin if everything was done correctly. 
<img src="Images/PRGHusky/PRGHuskyAssembly/46.png" width="480"> 

41. Now plug in the USB cables to the cameras and the WiFi module. 
<img src="Images/PRGHusky/PRGHuskyAssembly/47.png" width="480"> 

42. Congratulations! the hardware setup for the PRGHusky is now complete. Now proceed to the [software setup](PRGHuskySW). 
<img src="Images/PRGHusky/PRGHuskyAssembly/48.png" width="480"> 
