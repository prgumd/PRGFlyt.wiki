# Welcome to the **PRGFlyt** wiki!
[[Images/PRGFlytLogo.png]]

## What is PRGFlyt?
PRGFlyt is an AI based indoor quadrotor autonomy framework for accomplishing various navigation and interaction tasks designed for both research and pedagogical purposes. It is developed by the [Perception and Robotics Group](http://prg.cs.umd.edu/) at the University of Maryland, College Park. PRGFlyt leverages the awesome work of the open-source and open-hardware community with the goal of giving back to the community. This framework implements a lot of state-of-the art research papers and also provides both hardware and software setup guidelines for various platforms. Common hardware and software issues are also presented so that it can save time for everyone. 

## Authors/Maintainers
- [Nitin J. Sanket](https://nitinjsanket.github.io/) (nitinsan *at* terpmail *dot* umd *dot* edu), Fourth Year PhD Candidate
- [Chahat Deep Singh](https://chahatdeep.github.io/) (chahat *at* terpmail *dot* umd *dot* edu), Second Year PhD Student

## Hardware Naming Conventions
All our hardware platforms are named after dog breeds with the names representing the size of the quadrotor. The following tables provides the name and size/weight of the quadrotor. Click on the name for visiting the corresponding page. 

| Name     |      Motor to Motor Length        |  Max. Weight | 
|----------|-------------  |------ | 
| [PRGWhippet](PRGWhippet) | 100 - 160 mm | 300 g| 
| [PRGCorgi](PRGCorgi) | 180 - 210 mm | 700 g| 
| [PRGHusky](PRGHusky) | 240 - 360 mm | 1300 g |
| PRGLabrador | 450 - 500 mm | 2000 g |
| PRGMastiff | >= 650 mm | 3500 g |

Note that each quadrotor can be built with different autopilot softwares and each software has it's own advantages and disadvantages. The following table presents the suffix used for the particular autopilot software.

| Autopilot Software	|      Name Suffix     | 
|----------|-------------  |
| [Ardupilot](http://ardupilot.org) | Alpha or $$\alpha$$ | 
| [Betaflight](https://betaflight.com/) | Beta or $$\beta$$ |
| [Parrot Bebop 2](https://www.parrot.com/us/drones/parrot-bebop-2) | Gamma or $$\gamma$$ | 



## Tested Hardware

<table>
 <tr> 
	<th colspan="8"> Flight Controllers (FCUs) </th>
 </tr>
  <tr>
    <th> Hardware Name </th>
    <th> Firmware Version </th>
    <th colspan="4"> Working </th>
    <th> Sourcing Link </th>
    <th> Price in USD </th>
  </tr>
  <tr>
    <td> </td>
    <td>  </td>
    <td> Stabilize </td>
    <td> AltHold </td>
    <td> FlowHold  </td>
    <td> Loiter  </td>
    <td> </td>
    <td> </td>
  </tr>
   <tr>
    <td> Holybro Kakute F7 AIO V1.0 </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9745; </td>
    <td> &#9745; (Force Source) </td>
    <td> &#9745; (Force Source) </td>
    <td> <a href="http://www.holybro.com/product/kakute-f7-aio/">Link</a>  </td>
    <td> 49.00 </td>
  </tr>
    <tr>
    <td> Holybro Kakute F7 AIO V1.5 </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9745; </td>
    <td> &#9745; (Force Source) </td>
    <td> &#9745; (Force Source) </td>
    <td> <a href="https://shop.holybro.com/kakute-f7-aio-v15_p1173.html">Link</a> </td>
    <td> 49.00 </td>
  </tr>
  <tr>
    <td> Holybro Kakute F7 Mini </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9746; </td>
    <td> &#9746; </td>
    <td> &#9746; </td>
    <td> <a href="https://shop.holybro.com/kakute-f7-mini_p1133.html">Link</a> </td>
    <td> 43.00 </td>
  </tr>
  <tr>
    <td> mRo Pixhawk (Bare-bones) </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9745; </td>
    <td> &#9745; (Needs Compass) </td>
    <td> &#9745; (Needs Compass) </td>
    <td> <a href="https://store.mrobotics.io/Genuine-PixHawk-1-Barebones-p/mro-pixhawk1-bb-mr.htm">Link</a> </td>
    <td> 129.90 </td>
  </tr>
  <tr>
    <td> mRo PixRacer R15 </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9745; </td>
    <td> &#9745; (Needs Compass) </td>
    <td> &#9745; (Needs Compass) </td>
    <td> <a href="https://store.mrobotics.io/Genuine-PixHawk-1-Barebones-p/mro-pixhawk1-bb-mr.htm">Link</a> </td>
    <td> 99.00 </td>
  </tr>
  <tr>
    <td> Holybro kakute F4 AIO V2 </td>
    <td> ArduCopter 3.6.11 </td>
    <td> &#9745; </td>
    <td> &#9746; (Issues at high loop rate, alt gains or dips) </td>
    <td> &#9744; </td>
    <td> &#9744; </td>
    <td> <a href="https://shop.holybro.com/kakute-f4-all-in-one-v2_p1072.html">Link</a> </td>
    <td> 40.00 </td>
  </tr>
 </table>

<table>
  <tr> 
	<th colspan="6"> Electronic Speed Controllers (ESCs) </th>
 </tr>
 <tr>
    <th> Hardware Name </th>
    <th> Firmware Version </th>
    <th> Working </th>
    <th> Best Protocol </th>
    <th> Sourcing Link </th>
    <th> Price in USD </th>
  </tr>
  <tr>
    <th> Lumenier 35A 4 In 1 </th>
    <th> 3.6.7 - 4.0.0.rc5-dev </th>
    <th> &#9745; </th>
    <th> DShot 1200 </th>
    <th> <a href="https://www.getfpv.com/lumenier-blheli-32-35a-4-in-1-esc-2-4s-w-bec-3a-12v-1a-5v-dshot-1200.html?utm_source=google&utm_medium=cpc&adpos=1o2&scid=scplp7413&sc_intid=7413&gclid=Cj0KCQiAgKzwBRCjARIsABBbFujmjNy3VZtjV8_usUPwO9TleJdVIfiR_5Q-pL2BT9mvJJ1vBPa4xcoaAm0aEALw_wcB">Link</a> </th>
    <th> 59.99 </th>
  </tr>
  <tr>
    <th> DYS F20A 4 In 1 </th>
    <th> 3.6.7 - 4.0.0.rc5-dev </th>
    <th> &#9746; (Buggy) </th>
    <th> DShot 600 </th>
    <th> <a href="https://www.getfpv.com/dys-f20a-4-in-1-esc-blheli-s-dshot.html">Link</a> </th>
    <th> 38.99 </th>
  </tr>
 </table>

 <table>
  <tr> 
  <th colspan="6"> Sensors </th>
 </tr>
 <tr>
    <th> Hardware Name </th>
    <th> Ardupilot Compatibility (Firmware Version) </th>
    <th> Working </th>
    <th> Sourcing Link </th>
    <th> Price in USD </th>
    <th> Drivers/Documentation/Setup Guide </th>
  </tr>
   <tr>
    <th> Benewake TFmini </th>
    <th> &#9745; (3.6.7 - 4.0.0.rc5-dev) </th>
    <th> &#9745; (UART Only) </th>
    <th> <a href="https://www.sparkfun.com/products/14588">Link</a> </th>
    <th> 44.95 </th>
    <th> <a href="https://github.com/NitinJSanket/RoboticsHardware/blob/master/LIDAR.md#tfmini">Sensor Specs</a> </th>
  </tr>
  <tr>
    <th> Hobbypower PX4Flow v1.3.1 </th>
    <th> &#9745; (3.6.7 - 4.0.0.rc5-dev) </th>
    <th> &#9745; (UART Only) </th>
    <th> <a href="https://www.amazon.com/Hobbypower-PX4FLOW-Optical-PIXHAWK-Control/dp/B01FJVF1QM/ref=asc_df_B01FJVF1QM/?tag=hyprod-20&linkCode=df0&hvadid=309839945011&hvpos=1o5&hvnetw=g&hvrand=3874390054812292320&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9007733&hvtargid=pla-568554353016&psc=1&tag=&ref=&adgrpid=61059095029&hvpone=&hvptwo=&hvadid=309839945011&hvpos=1o5&hvnetw=g&hvrand=3874390054812292320&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9007733&hvtargid=pla-568554353016">Link</a> </th>
    <th> 44.95 </th>
    <th> <a href="http://www.roboweb.net/documents/file/download/file_id/177/">Sensor Datasheet</a> </th>
  </tr>
  <tr>
    <th> OpenMV M7/H7 Camera </th>
    <th> &#9745; (4.0.0.rc5-dev) </th>
    <th> &#9745; (I2C Only) </th>
    <th> <a href="https://openmv.io/collections/cams/products/openmv-cam-m7">Link</a> </th>
    <th> 65.00 </th>
    <th> <a href="https://github.com/NitinJSanket/RoboticsHardware/blob/master/Cameras.md#openmvh7">Sensor Specs</a>, <a href="https://cdn.shopify.com/s/files/1/0803/9211/files/OpenMV-F7.pdf?10726770933929369108">Sensor Datasheet</a> </th>
  </tr>
  <tr>
    <th> FPV Optical Flow Sensor </th>
    <th> &#9745; (3.6.11 - 4.0.0.rc5-dev) </th>
    <th> &#9745; (UART Only) </th>
    <th> <a href="https://www.aliexpress.com/item/4000169663950.html?spm=a2g0o.productlist.0.0.22cc576cbzFWHQ&algo_pvid=53b9b1ef-f071-4c79-86f2-fa0b93d3f30c&algo_expid=53b9b1ef-f071-4c79-86f2-fa0b93d3f30c-8&btsid=0ab6f82315890954361434688e04e3&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">Link</a> </th>
    <th> 12.89 </th>
    <th> <a href="https://www.aliexpress.com/item/4000169663950.html?spm=a2g0o.productlist.0.0.22cc576cbzFWHQ&algo_pvid=53b9b1ef-f071-4c79-86f2-fa0b93d3f30c&algo_expid=53b9b1ef-f071-4c79-86f2-fa0b93d3f30c-8&btsid=0ab6f82315890954361434688e04e3&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_">Sensor Specs</a></th>
  </tr>
 </table>

## Learning about Quadrotors
Please watch the videos from [this link](https://www.youtube.com/playlist?list=PLZgpos4wVnCYhf5jsl2HcsCl_Pql6Kigk) to learn about quadrotor autonomy.


## Citation
If you like our work and use it in any of your projects please cite us as

```
@misc{prgflyt,
         author = {Nitin J. Sanket, Chahat Deep Singh, Cornelia Ferm\"uller, Yiannis Aloimonos},
         title = {PRGFlyt: AI based indoor quadrotor autonomy framework for navigation and interaction tasks},
         year = {2019},
         howpublished = {\url{https://github.com/prgumd/PRGFlyt/wiki}}
    }
```

Citations for each algorithm is given in the particular repository. 
 

## Acknowledgments 
PRGFlyt would not have been possible without the awesome open-source and open-hardware community, especially the ardupilot stack, betaflight stack, px4flow, openMV, Jevois camera and bebop_autonomy.

## License



<!-- 1. Hardware Setup <br>
    1.1. [PRGHusky](PRGHuskyHW)<br>
2. Software Setup <br>
    2.1. [Ubuntu Setup](UbuntuSetup)<br>
    2.2  [PRG-HUSKY Shell Environment](HuskyShell)<br> -->
