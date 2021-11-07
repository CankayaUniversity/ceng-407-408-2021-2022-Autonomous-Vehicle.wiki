# Autonomous Vehicle Literature Review (LR)
> Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN
> Department of Computer Engineering, Cankaya University, Nov 7, 2021

***


* Introduction
* History of Autonomous Vehicles	
* Autonomous Vehicles in Defence Industry	
  * Turkish Defence Industry Products
    * Tarantula UGV
    * ACROB UGV	
    * O-İKA 2 UGV
    * ALPAN and BARKAN UGVs	
  * Foreign Defence Industry Products	
    * Uran-9 UCGV	
    * The Gladiator TUGV	
    * Miloš UGV	
* Object Detection with Perception	
  * Requirements for Perception	
    * Definition of Perception	
    * Goals for Perception
    * Challenges of Perception	
    * Solutions to Challenges of Perception	
    * Sensors of Perception
* Safety of Autonomous-Vehicles
  * ISO 26262 Standard
  * ISO/PAS 21448 Standard
* Methods and Algorithms
  * Methods for Self-Driving
  * Methods for Detecting Objects
   * CNN
   * R-CNN
   * FAST R-CNN
   * FASTER R-CNN
   * YOLO
  * Comparison of Algorithms and Techniques
   * Comparison of Model Prediction Speeds
   * Comparison of Sensors Under Different Weather Conditions
   * Comparison between YOLO and other Object Detection Algorithms
* Previous Works and Articles
* Summary
  * Technology Used
* Conclusion
* References


Abstract

***
In recent years, autonomous vehicles moved from an imagination to very realistic possibility. With the current technology, they can almost perform all driving tasks without any human activity. To accomplish these tasks, multiple disciplines and concepts need to be combined. This combination includes computer science, electrical engineering, artificial intelligence, mechanical engineering, etc. Since autonomous vehicles includes such variety concepts, it is developed by using various algorithms, techniques, and approaches. 
Autonomous vehicles are generated using different equipment including sensors, radars, cameras, and communication systems. All these subsystems perform different tasks and with different implementations. In general, autonomous vehicles are used for self-parking, avoiding obstacles, go on a certain line, etc. However, it is not the first choice when it comes to providing safety.
On this project, we aimed to provide safety of an area using autonomous vehicle. There are many high security facilities which use soldiers, cameras, laser-beams, etc. However, if autonomous systems are used for security situations, many benefits would arise. Therefore, we will develop a system which takes tour around of the facility/area and detects are there any suspicious or dangerous objects. Therefore, it will make reconnaissance and surveillance around critical facilities. In this way, we believe that this system will prevent incoming military attacks and inform military when there is an emergency. 
***

Introduction

***
Autonomous vehicles are actively developing and being used in the world day by day. In the Introduction part of our report, we will provide general information about autonomous vehicles. Autonomous vehicles are cars that can move without the need for any intervention, thanks to their unmanned driving and object detection systems. These vehicles can detect objects around them by using camera, radar and lidar technologies and help us to get clear images. Autonomous vehicles detect the positions of objects in the environment using various sensors. The vehicle is driven by examining the data from these various sensors in the computer system. Unmanned vehicles, which provide convenience and safer life to our lives, are becoming more and more common. Our aim in this project is developing a system which provides security using autonomous vehicle. While doing that, we will keep our soldiers safe and decrease the human power. It will detect dangerous objects which can be guns, remote control, suspicious people based on timing and other factors. We believe that it is an efficient approach for defense and military systems since it provides information in hazardous situations. 
Autonomous Vehicles occurred of 5 diverse automation levels from zero to five.
Level 0: There is no driving automation at level 0. All driving is done by the driver.
Level 1: Autonomous system uses Driver Assistance when driver drives vehicle on the road at Level 1. For instance, if driver wants to park on the roadside, it helps to make easy parking.
Level 2: In level 2 which refers to Partial Automation, driver is generally not having the control of car, however, when there is an emergency, driver must take the control.
Level 3: In level 3 which known as Conditional Automation, there is a major change which car starts to use sensors such as LIDAR, RADAR, camera, etc. However, in critical situations, driver may need to take over the control.
Level 4: In level 4 which refers to High Automation, car starts to determine some critical decisions such as changing lanes, using signals, etc. Yet, if there is a traffic congestion, car may have trouble while deciding.
Level 5: Level 5 known as a Complete Automation which is the level that no human is needed. Therefore, pedals, brakes or steering wheels are discarded. Autonomous car is responsible for moving by itself.

***


