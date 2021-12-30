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