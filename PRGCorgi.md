# Hardware and Software Setup for the PRGHusky

## Table of Contents
Notes about Corgi dog
- [1. PRGCorgi Configuration](#config)
- [2. What Is PRGCorgiAlpha?](#prgcorgialpha)
    - [2.1. Bill Of Materials](#bomalpha)
        - [2.1.1. Details On Required Bolts, Nuts and Standoffs](#boltsalpha)
        - [2.1.2. Tools And Miscellaneous Items Required](#toolsalpha)
    - [2.2. Where Can I Get Watercutting And 3D Printing Done?](#watercuttingalpha)
    - [2.3. Assembly Instructions](#assemblyalpha)
        - [2.3.1. Wiring Instructions](#wiring)
        - [2.3.2. Hardware Assembly](#hw)
    - [2.4. Software Setup](#setup)
        - [2.4.1. ArduPilot Setup](#ardu)
            - [2.4.1.1. Flashing Firmware with Bootloader](#bl)
            - [2.4.1.2. Calibration with Arducopter](#calib)


## 1. PRGCorgi Configuration
<a name="config"/>
PRGCorgi comes in the following configurations (Click on the name for hardware and software setup).

| Config 	|   Autopilot Software        | 
|----------|-------------  | 
| [PRGCorgiAlpha](#prgcorgialpha) |  [Ardupilot](http://ardupilot.org)  |

## 2. What Is PRGCorgiAlpha?
<a name="prgcorgialpha"/>

PRGCorgiAlpha is a 180 - 210 mm size micro quadrotor built from scratch using the Ardupilot based flight controllers. 


## 3.1. Bill Of Materials
<a name="bomalpha"/>

| Item          |      Qty        |  Price/Item (USD) | Cost (USD) |  Sourcing Link(s) |
|----------|-------------  |------ | ------ | ------ |
| EMAX MT1806 2280 KV Motors |  4 | 14 | 56 | [Link](https://emaxmodel.com/catalog/product/view/id/3/s/emax-multicopter-motor-mt1806/) |
| Lumenier 35A 4In1 ESC |  1 | 60 | 60 | [Link](https://www.getfpv.com/lumenier-blheli-32-35a-4-in-1-esc-2-4s-w-bec-3a-12v-1a-5v-dshot-1200.html) |
| Optical Flow Module |  1 | 13 | 13 | [Link](https://www.aliexpress.com/item/33002000486.html) |
| TFMini Lidar Module |  1 | 45 | 45 | [Link](https://www.sparkfun.com/products/14588) |
| Carbon Fiber 200mm x 300mm x 2mm |  1 | 26 | 26 | [Link](https://www.amazon.com/dp/B07YD4W4F3/ref=twister_B07YH8RM5V?_encoding=UTF8&psc=1) |
| Tattu 3S Battery 2300mAh |  1 | 36 | 36 | [Link](https://www.amazon.com/TATTU-2300mAh-Battery-Racing-Drones/dp/B013I9SVD2/ref=sr_1_2?dchild=1&keywords=Tattu+3S+Battery+2200mAh&qid=1588915049&sr=8-2) |
| Spektrum DSMX Reciever |  1 | 23 | 23 | [Link](https://www.amazon.com/Spektrum-DSMX-Quad-Receiver-Diversity/dp/B01ABV7K5A/ref=sr_1_2?crid=1QV0X2YDYY3MP&keywords=spektrum+receiver&qid=1570777802&sprefix=spektrum+%2Caps%2C156&sr=8-2) |
| Holybro Kakute F7 AIO V1.5 Flight Controller |  1 | 50 | 50 | [Link](https://www.getfpv.com/holybro-kakute-f7-aio-flight-controller.html) |
| Intel Up Core | 1 | 169 | 169 | [Link](https://up-shop.org/up-core/271-up-core.html#/107-up_core-atom_x5_z8350_4gb_ram_64gb_emmc_on_board) |
| Pololu 5V 5A Regulator | 1 | 15 | 15 | [Link](https://www.amazon.com/Pololu-Step-Down-Voltage-Regulator-D24V50F5/dp/B01M659ER2/ref=sr_1_1?keywords=pololu+5A&qid=1571253510&sr=8-1) |
| RayCorp 5045x3 Propeller | 1 | 15 | 15 | [Link](https://www.amazon.com/RAYCorp-3-Blades-5x4-5x3-Propellers-Pieces/dp/B06ZZSS5LK/ref=sr_1_9?dchild=1&keywords=RAYCorp+5045+3&qid=1588915202&s=toys-and-games&sr=1-9) |
| Spektrum DXe Transmitter | 1 | 63 | 63 | [Link](https://www.getfpv.com/dxe-dsmx-2-4ghz-sport-transmitter.html) |

Note that the above table represents the Bill Of Materials for the cheapest setup which are tested. Some alternate motor and ESC choices are given in the following tables which might give better performance at a higher cost. 

| Item          |      Qty        |  Price/Item (USD) | Cost (USD) |  Sourcing Link(s) | Propeller Pairing |
|----------|-------------  |------ | ------ | ------ | ------ |
| T-Motor F40-PROII 2600 KV Motors |  4 | 25 | 100 | [Link](http://store-en.tmotor.com/goods.php?id=720) | [5050x3](https://www.amazon.com/DALPROP-Propeller-Tri-Blade-High-Speed-Quadcopter/dp/B07FMW3YYJ)|
| iFlight XING X2206 2750 KV Motors | 4 | 19 | 76 | [Link](https://emaxmodel.com/rs1306-version-2-brushless-racing-motor.html) | [5045x3](https://www.amazon.com/RAYCorp-3-Blades-5x4-5x3-Propellers-Pieces/dp/B06ZZSS5LK/ref=sr_1_9?dchild=1&keywords=RAYCorp+5045+3&qid=1588915202&s=toys-and-games&sr=1-9) |
| EMAX RS2205S 2600 KV Motors | 4 | 17 | 68 | [Link](https://emaxmodel.com/emax-rs2205s-racespec-motor.html) | [5045x3](https://www.amazon.com/RAYCorp-3-Blades-5x4-5x3-Propellers-Pieces/dp/B06ZZSS5LK/ref=sr_1_9?dchild=1&keywords=RAYCorp+5045+3&qid=1588915202&s=toys-and-games&sr=1-9)

### 3.1.1. Details On Required Bolts, Nuts and Standoffs
<a name="boltsgamma"/>

**Coming Soon**.

### 3.1.2. Tools And Miscellaneous Items Required
<a name="toolsgamma"/>

- [M2 and M3 Allen keys](https://www.amazon.com/HORUSDY-Wrench-Metric-30-Piece-0-7mm-10mm/dp/B075BZGJJK/ref=sxin_3_ac_d_rm?ac_md=2-2-YWxsZW4ga2V5IHNldCBtZXRyaWM%3D-ac_d_rm&crid=15U26GHBUJTIE&keywords=allen+key+set&pd_rd_i=B075BZGJJK&pd_rd_r=df5648de-7140-4907-a1c0-219867db27fd&pd_rd_w=J54eg&pd_rd_wg=NKUC8&pf_rd_p=404c4843-2c96-4d0d-a5fe-2b0598693e61&pf_rd_r=G4WWY2AK6JJB4S5A2HFP&qid=1568012010&s=gateway&sprefix=allen+keys%2Caps%2C185) 
- [T5 Screwdriver](https://www.amazon.com/Nanch-Precision-Screwdriver-Smartphone-Electronics/dp/B00QZLV03O/ref=sr_1_23?crid=2TU1ZVB0LVV45&keywords=micro+screwdriver+bit+set&qid=1561587679&s=gateway&sprefix=screwdriver+bit+set+micro%2Caps%2C147&sr=8-23)
- [Electrical Tape](https://www.amazon.com/Cambridge-Electrical-Black-Professional-Listed/dp/B0143LD8QY/ref=sr_1_5?keywords=electrical+tape&qid=1568012098&s=gateway&sr=8-5)
- [Kapton High Heat Insulation Tape](https://www.amazon.com/Heat-Temperature-Resistant-Adhesive-Electric/dp/B00W3FAFP0/ref=sr_1_4?keywords=Kapton+Tape&qid=1565028318&s=gateway&sr=8-4)
- [Hot Glue Gun with sticks](https://www.amazon.com/Gorilla-8401515-Hot-Glue-Sticks/dp/B07K798MK9/ref=sr_1_6?keywords=hot+glue+gun&qid=1561587451&s=gateway&sr=8-6)
- [Soldering Iron with Solder](https://www.amazon.com/Weller-WE1010NA-Digital-Soldering-Station/dp/B077JDGY1J/ref=sr_1_1_sspa?keywords=weller+soldering+station&qid=1568012414&s=gateway&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExQUZPTTUwUURHRlBPJmVuY3J5cHRlZElkPUEwODk2Nzk4MlNCNTlEREdIQVE3MSZlbmNyeXB0ZWRBZElkPUEwNDExNTc1MkpETE1GSURUWVhONSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=) 
- [22 AWG Wire](https://www.amazon.com/65-6ft-Extension-JACKYLED-Strips-Single/dp/B00QTCBZ4I/ref=sr_1_6?keywords=22+awg+wire&qid=1568012452&s=gateway&sr=8-6)
- [Liquid Electrical Tape](https://www.amazon.com/Gardner-Bender-07315001126-LTB-400-Electrical/dp/B000FPAN2K/ref=sr_1_3?crid=25BBHDF4HPIDA&keywords=liquid+electrical+tape&qid=1568012474&s=gateway&sprefix=liquid+eletric+%2Caps%2C246&sr=8-3)

## 3.2. Where Can I Get Water-jet Cutting And 3D Printing Done?
<a name="watercuttinggamma"/>

For University of Maryland, College Park students use Terrapin Works service and submit jobs through [Papercut](https://maker.umd.edu/user) server. Others can use an online service such as [this](https://www.3dsystems.com/on-demand-manufacturing?utm_medium=search&utm_source=bing&utm_campaign=70134000001YYzG&utm_term=3d+printing+service&utm_content=ODM+-+General+-+English&msclkid=b0f4b67de4e819900839eb081d4a36fd&gclid=CLT3gMSWw-QCFVDxswod2D4D5g&gclsrc=ds) and [this](https://dragonplate.com/cnc-cutting-service) or use your own 3D printer/water-jet cutter. 

## 3.3. Assembly Instructions
<a name="assemblyalpha"/>

Follow instruuctions from [PRGWhippet](PRGWhippet/#assemblyalpha)