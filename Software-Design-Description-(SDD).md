> > 
***
# Software Design Description (SDD)

<table align="center">
<td align="center">
<h3>
<b>
Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN 
<br>
Department of Computer Engineering, 
Cankaya University, Dec 30, 2021
</b>
</h3>
</td>
</table>

***

* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-introduction-">Introduction</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#purpose-of-this-document">Purpose of This Document</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#intended-audience-and-reading-suggestions">Scope of the Project</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#scope-of-the-project">Glossary (Definitions, Acronyms, and Abbreviations)</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#glossary-definitions-acronyms-and-abbreviations">Overview of This Document</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#references">Motivation</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#overview-of-document">System Design</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-overall-description-">Architectural Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#product-perspective">Problem Description</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#product-functions">Technologies Used</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Data Flow Diagram</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Activity Diagram</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Class Diagram</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Sequence Diagram</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">User Interface Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Home Page</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#user-classes-and-characteristics">Spy Mode Screen</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#operating-environment">Thread Captured in Spy Mode</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#constraints">Guardian Mode Screen</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#dependencies-and-assumptions">Display Reports</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-requirement-specification-">Hardware Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">ESP32 Camera – FTDI Module Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">Motors – L298N Motor Driver - Arduino Uno Board Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">HC05 Bluetooth – Arduino Uno Board Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">HC-SR04 Sensor – Arduino Uno Board Design</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#interface-requirements">Power Supply Design</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#detailed-description-of-functional-requirements">Requirements Matrix</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)#-references-">References</a>

***

**<h1> Introduction </h1>**

***
This Software Design Description Report provides comprehensive information on what kind of system software Autonomous Vehicle should include. This document includes the working principles of the methods that we will develop. Moreover, it mentions knowledge regarding designs of the android application. In our project, we will build our system using both hardware and software techniques. For software part, we will be using C/C++ to move our vehicle in both manual and self-driving modes. For that purpose, we use Arduino IDE. To be able to operate our car in manual mode, we aim to develop our own software which receives real-time video and capable of moving car from remote control. This software application may be written in Java, C# or HTML/CSS. For real-time object detection, we decided to use YOLO algorithm which provides fast results. In addition, accuracy of this algorithm satisfies the requirements, hence, it is preferred for our project. For hardware part, we will use variety of modules and tools which are detailed in 2.4.Hardware Design section.
In the future process of our development, these techniques can be changed based on test results we received. Therefore, we will decide step by step as we receive outputs of our system. 
***

**<h2>Purpose of This Document</h2>**

***
IThis Software Design Document provides a description of the technical design for Kaşif UGV (Unmanned Ground Vehicle). The main purpose of this document is to explain the technical vision of how requirements in SRS document will be fulfilled. Additionally, it will provide an overview of the system’s design arhitecture. This document explains what is to be built and how can we built the system. Therefore, document contains all the interfaces, diagrams and interactions that we used during the development process of the project.
***

**<h2>Scope of the Project</h2>**

***
This project is aimed to design a fully autonomous vehicle and to develop it in order to protect the security of life of law enforcement officers and soldiers from external dangers. Our project has both software and hardware. It is aimed to produce a final product containing hardware and software by making simulations in appropriate environments. It needs to be equipped with a powerful processor and a good camera to detect hazards.

Our project has the following features:

* 	Object detection and tagging
* 	Notify the host when a malicious object is detected
* 	Ability to work with 24/7 patrol method
* 	Fully autonomous
* 	Ability to work synchronously with the main system
* 	Emergency response


In order to be successful in the project, the software and hardware parts must work in sync with each other. The final product needs to be tested in a real environment after the simulation phase.
***

**<h2>Glossary (Definitions, Acronyms, and Abbreviations)</h2>**

***

<div align ="center" ><img src="https://github.com/eylulceng/SDD-RESIMLER/blob/main/glossary_updated.jpeg" > 
<br>

</div>

***

**<h2>Overview of This Document</h2>**

***
In this software design document, we aimed to provide a comprehensive design description of Kaşif UGV. Therefore, we stated design statements of our system.  In 1. Introduction section, we provide a summarized explanation regarding our system and shared the basic features of our system. We categorized 1. Introduction section as 1.1. Purpose of This Document, 1.2. Scope of the Project, 1.3. Glossary, and 1.5. Motivation subsections. In 1.1. Purpose of This Document section, we stated what this document aims to explain. In 1.2. Scope of the Project, we stated what must be achieved to create our system, and shared features of our system. In 1.3. Glossary, we provide a definition of all special terms that we used in this report. In 1.5. Motivation section, we shared why we implement such system, and reason behind our methodologies. Afterwards, in 2. System Design section, we shared comprehensive design architecture of our system. It includes subsections which are 2.1. Architectural Design, 2.2 Decomposition Description, 2.3. User Interface Design and 2.4. Hardware Design. In 2.1. Architectural Design, we stated different diagrams of our system and explain what is the context of the design idea behind the system. In 2.2. Decomposition Description explains general structure of our system. We provided a hierarchy between among the modules, and the structure. In 2.3. User Interface Design section, we stated designs for our mobile application of the project. These designs are given as figures with brief explanations. We stated which features can be controlled from the application and stated how the GUI will be designed. In 2.4. Hardware Design, we shared the design arhitecture between hardware components, and state how we actually assemble the system. In 3. Requirement Matrix section, we provided a table format which indicates the connection between components and requirements which are stated in SRS document. For that purpose, we generated a link between system components and requirements by explaining which requirement is satisfied by which component. We checked each requirement is attached to the necessary component. Therefore, this document will serve as a guideline for soldiers, technician, commander and development team for understanding the general design arhitecture of Kaşif UGV.
***

**<h2>Motivation</h2>**

***
Today, technology is advancing very quickly. One of the technologies of our age is autonomous vehicles that can make decisions on their own, supported by artificial intelligence. The usage areas of autonomous vehicles have started to increase day by day because they provide excellent convenience to our lives. Most importantly, when used in military areas, it reduces the loss of life to 0 and provides the security of the area it is located 24/7. As a group that closely follows technological developments, we determined that the future is in this field and decided to develop autonomous vehicles. We aware of the fact that we will be competent engineer candidates experienced in this field when we receive the final product, and we continue our work and move forward with the goal of doing the best. The contribution we will make to our country and ourselves is our greatest source of motivation.
***


**<h2>User Interface Design</h2>**

***
In this section, we will state our designs for possible use cases and explain what features are
included for each UI screen.
***

**<h2>Home Page</h2>**

***

<div align ="center" ><img src="https://github.com/eylulceng/SDD-RESIMLER/blob/main/home-page.png" > 
<br>

</div>


To be able to operate any feature of our project, user must need to choose which mode will Kaşif operate. Therefore, in home page, we prompt user to choose a mode which can be guardian&autonomous or spy&manual. When one of these options is selected, screen will
change to the one the following screens.
***

**<h2>Spy Mode Screen </h2>**

***

<div align ="center" ><img src="https://github.com/eylulceng/SDD-RESIMLER/blob/main/UI-1.png" > 
<br>

</div>


This interface is the main interface of our mobile application. It includes UC-01 Control Vehicle and UC-11 Detect Objects use cases. To be able access this page, “Spy Mode” should be selected in home page. Commanders and soldiers can control the vehicle from here and observe the stream that is coming from vehicle’s camera. In the screen there are 7 buttons and two menu bars in total. The left-side menu bar is responsible for changing screens to display other features of the application. From right-side menu bar user can exit from the application, and reach general information related the application. By pressing “LED” button, user can open the led light of ESP32 camera which provides light. This feature can be used for night operations or surveillances.
By pressing “STREAM” button, user will observe the real time video which is coming from the ESP32 camera. Therefore, user can watch the environment of Kaşif UGV. When user presses “DETECT OBJECT” button, our vehicle starts to detect objects around it. User will be able to observe that is detected at that moment. Sample visual is given in above figure.
***

**<h2>Thread Captured in Spy Mode </h2>**
***

<div align ="center" ><img src="https://github.com/eylulceng/SDD-RESIMLER/blob/main/SPY-MODE-OK.png" > 
<br>

</div>


This interface mainly includes UC-02 Inform Commander, UC-10 Drive manually use cases. To be able access this page, “Spy Mode” should be selected in home page. When the camera detects suspicious objects or threads, commander must receive a warning. In above figure, a warning can be observed. It indicates which and when the suspicious object is detected. There is also a “OK” button which will be used to check if commander received the message. If “OK” button is not clicked, in the Reports page, it will be seen as unchecked. Therefore, to get commanders’ and soldiers’ attention, warning box is colored as red.
***

**<h2>Guardian Mode Screen </h2>**
***

<div align ="center" ><img src="https://github.com/eylulceng/SDD-RESIMLER/blob/main/Guardian_mode_FINALL.png" > 
<br>

</div>


This interface includes UC-09 Perform Self-Driving use case. To be able to enter this screen, Guardian&Autonomous mode must be selected from the home page. Therefore, once
above screen open, our vehicle will start to move itself. As it can be seen from above figure, there are no direction arrows anymore. There are only “STREAM”, “DETECT OBJECT” and “LED” buttons to control ESP32 camera. In here, there will be a warning pop-up as well. The reports will be written into Reports page as checked or unchecked. In short, by using this page, without human invervention, we can observe objects in facility’s environment and receive a warning when there a thread is detected.
***