> > 
***
# Software Requirement Specification (SRS)

<table align="center">
<td align="center">
<h3>
<b>
Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN 
<br>
Department of Computer Engineering, 
Cankaya University, Dec 4, 2021
</b>
</h3>
</td>
</table>

***

  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-introduction-">Introduction</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#purpose-of-this-document">Purpose of This Document</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#intended-audience-and-reading-suggestions">Intended Audience and Reading Suggestions</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#scope-of-the-project">Scope of the Project</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#glossary-definitions-acronyms-and-abbreviations">Glossary (Definitions, Acronyms, and Abbreviations)</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#references">References</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#overview-of-document">Overview of Document</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-overall-description-">Overall Description</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#product-perspective">Product Perspective</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#product-functions">Product Functions</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">User Classes and Characteristics</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Controller as a Soldier</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Defender&Attacker Team</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Technician</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Commander</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Enemy as Human & Object</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">UGV</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#operating-environment">Operating Environment</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#constraints">Constraints</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#dependencies-and-assumptions">Dependencies and Assumptions</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-requirement-specification-">Requirement Specification</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements"> Interface Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">User Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">Hardware Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">Software Interfaces</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">Communication Interfaces</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements"> Detailed Description of Functional Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Use Case Diagram</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Use Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements"> Non-Functional Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Performance Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Safety Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Security Requirements</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Software Quality Attributes</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-references-">References</a>

***

**<h1> Introduction </h1>**

***
Autonomous vehicles are automobiles that are capable of self-driving which means there is no need for any human intervention since vehicle detects road and surrounding objects with the help of control systems. These systems include sensors such as ultrasonic, LIDAR, RADAR, etc. Hence, it uses artificial intelligence augmented systems to be able to give the low-level decisions. Additionally, it uses object detection algorithms to be able to avoid them and operate tasks using its camera which can continuously send a video. Even more, these systems are started to be used in defence industries frequently. We believe that such systems will be even more common in the future since it does not require any human power and protects humans from risky situations. There are multiple samples of autonomous cars which have different usage purposes. Our project is going to be used for surveillance and to make reconnaissance. Additionally, it can be used as a spy since it has a capability to transmit real time stream to commander’s monitor. In this section of the report, we explained our purpose, scope of our project, intended audience features, glossary and finally overview of our SRS document. 
***

**<h2>Purpose of This Document</h2>**

***
In this project, our goal is to develop a system that supplies security by using unmanned ground vehicle. This unmanned ground vehicle will keep our soldiers safe and reduce soldiers’ strength. Moreover, it detects dangers such as guns, suspicious persons, and unexpected situations using timing, sensors, and other factors. It provides instant information when it observes hazards. In this way, we plan to prevent dangers faster, and to reduce the loss of life. While doing the project, we design to provide diverse software requirements such as Artificial Intelligence, Deep Learning, Machine Learning, and Object Detection for unmanned ground vehicle. In the continuation of the project, we aim to test this unmanned ground vehicle by simultaneously completing the hardware of the vehicle. We aim to determine the vision and detection with the data coming from the distance, sound, and camera systems on the autonomous vehicle, and to bring the received data to the best possible solution by combining these sensors. While the vehicle is driving in a certain area, it will detect objects by object detection and report situations that it deems dangerous. In this area, it will drive thanks to artificial intelligence. This SRS document contains the project requirements, and Software Requirements Specification for autonomous vehicle task.
***

**<h2>Intended Audience and Reading Suggestions</h2>**

***
This document is Software Requirement Specification report, which is intended for domain experts, software/computer engineers, developers, testers, and project managers. Before reading this document, it is recommended to read our Literature Review Report to understand which concepts our project includes, possible algorithms and techniques. It will provide an overview of our product. This report focuses on requirement specification of the project and overall description of the system. 
***

**<h2>Scope of the Project</h2>**

***
In our project, it is aimed to develop national unmanned ground vehicle which acts as a spy or guardian of a field. Therefore, our project will not be only self-driving car, it will also be able to detect objects which can be threads, enemies, suspicious objects, or events. As soon as vehicle detects suspicious event, it will warn commanders via its application. As a warning method, vehicle will inform commander with time and distance data as well. In this way, upcoming attacks can be prevented.  Also, our vehicle is going to be operated in either manual or autonomous mode. Therefore, commanders can easily direct it to battlefield or critical facility for observation without risking any human being’s life. Since it can be used via remote control, one of its usage purposes is spying the enemy field. To handle these implementations, we will combine multiple engineering disciplines. Since our car should be moving both autonomous and manual, we will get to know which board or sensor to use. At this part of development process, hardware tools are used frequently. For object detection and self-driving part, we will use Machine Learning and Artificial Intelligence concepts to implement detecting and self-driving algorithms. In both part of our project, we will be using a combination of hardware and software.   
Our system will include:
<br>
•	Object Detection for upcoming threads
<br>
•	Object Detection for spying 
<br>
•	Capability of autonomous and manual driving 
<br>
***

**<h2>Glossary (Definitions, Acronyms, and Abbreviations)</h2>**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/glossary.jpeg" > 
<br>

</div>

***

**<h2>References</h2>**

***
We used IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.
***

**<h2>Overview of Document</h2>**

***
The document consists of 3 main titles.
<br>
•	The first title gives information about the document, such as the articles used as references and the terms used in the article.
<br>
•	The second title introduces the system. Function properties used, user classes Characteristics and requirements for creating the system.
<br>
•	The last title gives a detailed introduction to the requirements, such as the interface requirements used and the explanation of the requirements in detail.
**<h1> Overall Description </h1>**

***
This part will clarify of the principal aspect of Autonomous Vehicles system and necessities.

***

**<h2>Product Perspective</h2>**

***
Our system includes multiple hardware and software subsystems. Since we are aiming to introduce our system as a product, we used multiple hardware tools as well. On the other hand, our project includes two main computer science concepts: detection algorithms and autonomous systems. For these techniques, we will be using different programming languages such as Python, Java, and C/C++. In addition, there different tools and IDEs that is used for development process. In this section, we summarized that what features are included as hardware and software. Since our project is a vehicle, we used 4 wheels, 4 motors for each wheel, AA battery enclosure and screws.[1] We also used L298N Motor module for motors and wires to handle connections. As a software development IDE, we use Arduino and Spyder. We use Arduino Uno board to be able to run our code on the vehicle. Vehicle’s moving parts mostly implemented in Arduino board. For object detection, we use ESP-32 CAM board with FTDI programmer to access our local network to be able to send video continuously. The detailed explanation of these boards and other hardware products will be given at 3.1.2. Hardware Interfaces section. Vehicle can operate in both manual and autonomous modes. 
For both modes, we used HC-SR04 Ultrasonic Sensor to avoid objects on the road. We assembled a HC-06 Bluetooth module which provides wireless serial communication. When this module assembled with our vehicle, it can be operated with controllers if our vehicle is in manual mode. For autonomous mode, we use servo motor as well. To monitor detections and real time video, we create an application that can be accessed using the same Wi-fi or Internet connection. Commanders or Controller soldiers are also able to control vehicle through this app with buttons.  
<br>
In below table, we stated what are the features of our vehicle, summarized explanation, and which tools we will use as software and hardware.

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/product_perspective.png" > 
<br>

</div>

***

**<h2>Product Functions</h2>**

***
<br>

**Detection of Moving and Still Objects:** The system detects the silhouette and the person using its own algorithm. Thanks to this algorithm, it can distinguish moving and still objects. The vehicle gives the moving objects as feedback to the system.
<br>

**Environmental monitoring:** Thanks to the hardware and software on the vehicle, it will be able to autonomously monitor and control the environment 24/7. When an obstacle or dangerous situation is detected, the monitoring is decided accordingly.
<br>

**Object Tracking:** The system has hardware and software to track all objects. The system has an algorithm that can tag harmful and harmless objects. It will reflect harmful or potentially harmful objects on the screen in red labels.
<br>

**Warning System:** The system sends harmful or potentially harmful objects to the host computer as feedback. It also notifies it with sound and light warning systems to draw attention to its surroundings.
<br>

**Route Determination:** The system determines its route to scan its surroundings in 360°. When it detects harmful or potentially harmful objects during the route, it decides its route to follow these objects.
<br>

**Detecting Harmful and Harmless Objects:** The system can distinguish harmful or harmless objects within itself. For example, if a weapon-like object is detected in the hand of a person, it will label it as harmful and give a warning.
<br>

**Vehicle Identification:** After the system detects the vehicles, it detects how long the vehicles have stopped at that location thanks to the timer in it. It directly informs the system of foreign and large vehicles. It also gives a warning to the system on approaching vehicles.

***

**<h2>User Classes and Characteristics</h2>**

***
In this section, actors of our project are listed. There are 6 different actors in our project. Each actor’s tasks are described.

***

**Controller as a Soldier**

***
Controller is a soldier or commander who is responsible of moving the vehicle manually. 	Tasks of controller are given below:
<br>
•	Controls the vehicle via remote control.
<br>
•	Informs commander when detection warning arises.
<br>
•	Observes enemy battlefield.

***

**Defender&Attacker Team**

***

Defender&Attacker Team refers to group of soldiers which shows up when there is an emergency. 
	 Tasks of defender&attacker team are given below:
<br>
•	When the detection warning received, team shall come to area and prevent overcoming attacks.
<br>
•	When attack arises, team shall defend the facility.
<br>
•	Team may attack enemy battlefield based on intelligence received by our vehicle.

***

**Technician**

***

Technician refers to an employee who is responsible of technical issues of the UGV. 
	Tasks of defender&attacker team are given below:
<br>
•	Checks UGV’s battery status.
<br>
•	Updates batteries regularly.
<br>
•	Provides service when there is a damage on UGV.

***

**Commander**

***

The commander is the authority person who makes the necessary plans on the battlefield and takes the responsibility of the soldiers. 
Tasks of commander is given below:
<br>
•	Updates plans or creates new plans based on performance monitoring on the battlefield or around a critical facility.
<br>
•	Controlling the vehicle using controllers in case of an emergency or necessary situation.
<br>
•	Commands military units.

***

**Enemy as Human & Object**

***

It refers to all kinds of dangerous, offensive, harmful objects or enemies on the battlefield. Tasks of enemy as human and object are given below:
<br>
•	Bring dangerous objects such as weapons, tanks, explosives to the battlefield.
<br>
•	Harming vehicles, people, battlefield using hazardous materials.
<br>
•	Being on the battlefield as enemy troops.
<br>
•	Engaging in suspicious behavior.

***

**UGV**

***

Unmanned Ground Vehicle ensures the security of the battlefield.
Tasks of unmanned ground vehicle is given below:
<br>
•	Drives unmanned on the battlefield.
<br>
•	Detects objects, guns, and suspicious persons.
<br>
•	Reports suspicious situations that have been there for longer than normal conditions.
<br>
•	Being on the battlefield as enemy troops.
<br>
•	Notifies when it sees a dangerous situation.

***

**<h2>Operating Environment</h2>**

***

The features of the vehicle must be as follows in order to fulfill the relevant functions:
<br>
•	Power supply continuously so that it can be 24/7
<br>
•	Camera, warning system, network connection and processor capacity to process images and make decisions
<br>
•	Having powertrain and wheels to move
Related features will be tested in real time field and can be played on.

***

**<h2>Constraints</h2>**

***

This system moves by itself and detects objects in a certain area. It decides for itself whether there is a suspicious situation or not. If it decides on the suspicious situation, it will report it. This system is designed to ensure the safety of soldiers. For this reason, it is very important that it always works correctly. There are some cases where this system requires constraints.
<br>
•	If the system cannot identify the objects in milliseconds, the system should give a message about the identification.
<br>
•	The system may not be able to select objects clearly in a foggy environment, so it should give a warning.
<br>
•	The system can give notifications for non-dangerous objects even though they appear dangerous. For example, it can detect a toy gun as if it were a real gun. In this case, the controller needs scrutiny.
<br>
•	Since our autonomous-vehicle is operates a source-code, it can be hacked, and additional security issues can arise. To eliminate this situation, the control will be carried out using controllers. Thus, cyber-attacks will be prevented.
<br>
•	Hardware components of the system may be damaged. In such a restriction, the system will give a warning. The system will act according to the commander's assessment.
<br>
•	Camera must connect 2.4 GHz Wi-Fi instead of 5 GHz.

***

**<h2>Dependencies and Assumptions</h2>**

***

In this section, we listed what are the dependencies and assumptions our system has, and we stated brief explanation for each of them.

**Environment Conditions:** Our system will operate when environmental factors are regular. System may fail when there is a bad weather, holes, scope, etc. We also assume that path of UGV is separated with obstacles.

**Operating System:** The system will be supported by Windows 10 and GNU Linux. For mobile application where real time video will be monitored, system must be in Android 4.0.3. and upper versions’ platforms. For IOS, the version must be IOS 7.0 as a minimum version. IOS and Android devices cover 99% of the smart phone market, therefore, other operating systems are ignored. Smart phone must have at least Bluetooth 2.0 protocol to perform control manually. Additionally, system must have minimum 2.4GHz communication frequency. Also, Wi-fi direct should be supported since camera sends video using LAN.

**Hardware:** There are several hardware modules which are required for operation of UGV. Bluetooth-Serial module board can be both HC06 and HC05. Arduino board type must be Uno(R3) or Nano. There must be exactly 4 wheels and motors which are wired to each wheel. For autonomous mode, L298N motor module must be used. Ultrasonic Sensor HC-SR04 must be assembled for avoiding objects in a road. In addition, any small servo motor will be enough for autonomous operation of vehicle. ESP32-CAM module must be also provided to send videos via Wi-fi. To be able to upload code, there must be either FTDI programmer or Arduino board. All these systems must be assembled appropriately to perform tasks.



**Software:** To be able to build our programs, there must be Arduino IDE and compiler for other programming languages as well. It could be Visual Studio Code which supports most of the popular languages or Spyder IDE which is a preferable choice when it comes to Python. We assume compiler for necessary language is exists.

**Range of Remote Control and Camera:** To be able to control vehicle the distance between vehicle and controller must be at most 10 meters. On the other hand, ESP32 Camera can send videos from approximately 20 meters away.

**Battery:** We assume that system has 4 x AA batteries to supply Arduino IDE. There must be additional power supply for Camera which can be both power bank and battery. For FTDI Programmer, supplying voltage via 5V or 3.3V is a major necessity. 

**System Security:** While continuously video sent from the ESP32 Camera, both smart phone and camera module will be connected to same IP address. Therefore, anyone who knows Wi-fi address and password can access to system and watch the video. That is why, password must not be easily brute forced or guessed.

***

**<h1> Requirement Specification </h1>**

***

**<h2>Interface Requirements</h2>**

***

**User Interfaces**

***
User interface of our application and system will be in English. Additionally, it will be understandable and easy to use. In the application, we will state a part which is separated for real time sent video. Also, both manual and self-driving tasks can be operated via our application. For manual driving, there will be arrows which represents movement directions of UGV. When a thread or enemy is detected, commander will be informed with a warning message that is displayed on application. In conclusion, user will be capable of operating vehicle and observe the outputs that is received from UGV.

***

**Hardware Interfaces**

***
In below table, we stated all hardware products that we used in our system. Their explanations and visualizations are also given.[2]


<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/hardware_interfaces.png" > 
<br>

</div>

***

**Software Interfaces**

***

We will be developing the autonomous vehicle as a prototype. Therefore, we use Arduino Uno board on the vehicle. For this board, we use Arduino IDE version 8.1.12 in its software interface. Moreover, we use diverse software tools such as Python, Spyder IDE, and C/C++ programming languages. We downloaded Bluetooth RC Controller software from the Google Play Store for the Bluetooth system. Depending on the software we will develop, we can evolve this application in our own application.

***

**Communication Interfaces**

***
There are two methods that we used while communicating between our UGV and application.
<br> 

1)	Bluetooth 


2)	Wi-Fi

<br>
Using these two techniques, we control our vehicle manually and inform commanders when there is an emergency.

***

**<h2>Detailed Description of Functional Requirements</h2>**

***
In this part of the report, we stated functional requirements of the project.

***

**Use Case Diagram**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_diagram.png" alt="HTML tutorial" > 
<br>
Figure 1: Use Case Diagram
</div>

***

**Use Cases**

***
In below table, all use cases are explained briefly. Detailed explanation is given as subsections for each use case.

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/summarized.png" > 
<br>

</div>

***

**Scenario 1: Control Vehicle**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_1.png" > 
<br>

</div>

***

**Scenario 2: Inform Commander**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_2.png" > 
<br>

</div>

***

**Scenario 3: Attack when it is necessary**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_3.png" > 
<br>

</div>

***

**Scenario 4: Defend Facility**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_4.png" > 
<br>

</div>

***

**Scenario 5: Provide Service**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_5.png" > 
<br>

</div>

***

**Scenario 6: Observe Enemy & Enemy Battle**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_6.png" > 
<br>

</div>

***

**Scenario 7: Control Units**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_7.png" > 
<br>

</div>

***

**Scenario 8: Attempt Attack**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_8.png" > 
<br>

</div>

***

**Scenario 9: Perform Self-Driving**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_9.png" > 
<br>

</div>

***

**Scenario 10: Drive Manually**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_10.png" > 
<br>

</div>

***

**Scenario 11: Detect Objects**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_11.png" > 
<br>

</div>

***

**Scenario 12: Give Reports**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/use_case_12.png" > 
<br>

</div>

***

**<h2>Non-Functional Requirements</h2>**

***

In this part of the report, we stated non-functional requirements of the project.

***

**Performance Requirements**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/performance_requirements.jpeg" > 
<br>

</div>

***

**Safety Requirements**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/safety_requirements.jpeg" > 
<br>

</div>

***

**Security Requirements**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/security_requirements.jpeg" > 
<br>

</div>

***

**Software Quality Attributes**

***

<div align ="center" ><img src="https://github.com/eylulceng/srs-pictures/blob/main/software_quality_attributes.jpeg" > 
<br>

</div>

***

**<h1> References </h1>**

***

[1] Components of our UGV, “How to assemble a car?” [Online]. Available:
https://www.codemahal.com/video/building-a-4wd-autonomous-car-with-arduino/
[Accessed 28 November 2021].

[2] 4WD Car Cit Supplies, “Hardware Components of Car” [Online]. Available:
https://www.codemahal.com/video/building-a-4wd-autonomous-car-with-arduino/
[Accessed 28 November 2021].

[3] HC-SR04 Ultrasonic Sensor “Features of HC-SR04” [Online]. Available:
https://www.codemahal.com/video/building-a-4wd-autonomous-car-with-arduino/
[Accessed 28 November 2021].

[4] HC06 Bluetooth Module “HC06 Bluetooth Module Features” [Online]. Available:
https://classes.engineering.wustl.edu/ese205/core/index.php?title=Bluetooth_Module_(HC-06)_%2B_Arduino#:~:text=The%20HC%2D06%20bluetooth%20module,%3A%20smart%20phones%2C%20PC).
 [Accessed 28 November 2021].
