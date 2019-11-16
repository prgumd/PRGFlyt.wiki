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
| [PRGWhippet](PRGWhippet) | 110 - 160 mm | 300 g| 
| PRGCorgi | 180 - 210 mm | 700 g| 
| [PRGHusky](PRGHusky) | 250 - 360 mm | 1300 g |
| PRGLabrador | 450 - 500 mm | 2000 g |
| PRGMastiff | >= 650 mm | 3500 g |

Note that each quadrotor can be built with different autopilot softwares and each software has it's own advantages and disadvantages. The following table presents the suffix used for the particular autopilot software.

| Autopilot Software	|      Name Suffix     | 
|----------|-------------  |
| [Ardupilot](http://ardupilot.org) | Alpha or $$\alpha$$ | 
| [Betaflight](https://betaflight.com/) | Beta or $$\beta$$ |
| [Parrot Bebop 2](https://www.parrot.com/us/drones/parrot-bebop-2) | Gamma or $$\gamma$$ | 



## Tested Autopilot Hardware and Sensors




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
