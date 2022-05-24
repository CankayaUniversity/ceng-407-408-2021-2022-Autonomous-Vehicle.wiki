> > 
***
# Test Plan and Results
<table align="center">
<td align="center">
<h3>
<b>
Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN 
<br>
Department of Computer Engineering, 
Çankaya University, March 30, 2022
</b>
</h3>
</td>
</table>

***

* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#-introduction-">Introduction</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#version-control">Version Control</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#overview">Overview</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#scope">Scope</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#terminology">Terminology</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#features-to-be-tested">FEATURES TO BE TESTED</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detecting-objects">Detecting Objects</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#autonomous-driving">Autonomous Driving</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving">Manual Driving</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#warning-users">Warning Users</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#features-not-to-be-tested">FEATURES NOT TO BE TESTED</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#performance-on-different-environments">Performance on different environments</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#autonomous-mode-when-the-path-is-not-regular">Autonomous mode when the path is not regular</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#item-passfail-criteria">ITEM PASS/FAIL CRITERIA</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#exit-criteria">Exit Criteria</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#references">REFERENCES</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-design-specifications">TEST DESIGN SPECIFICATIONS</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detecting-objects-do">Detecting Objects (DO)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested">Subfeatures to be tested</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested">ESP-32 Camera and Android Application Connection (DO.CAAC)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested">Clarify Object Identity (DO.COI)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested">Clarify Object Type (DO.COT)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-cases">Test Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#autonomous-driving-ad">Autonomous Driving (AD)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-1">Subfeatures to be tested</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-1">Autonomous Mode Choice (AD.AMC)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-1">Checking Obstacles (AD.CO)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-1">Vehicle Movement (AD.VM)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-cases-1">Test Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving-md">Manual Driving (MD)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving-md">Subfeatures to be tested</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving-md">Manual Mode Choice (MD.MMC)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving-md">Check Cables and Power (MD.CCP)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#manual-driving-md">Bluetooth and Android Application Connection (MD.BAAC)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-cases-2">Test Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#warning-users-wu">Warning Users (WU)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-3">Subfeatures to be tested</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-3">Checking Wi-fi and Bluetooth Connection (WU.CWBC)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-3">Detecting Threat (WU.DT)</a>
      * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#subfeatures-to-be-tested-3">Reporting Message (WU.RM)</a>
    * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-cases-3">Test Cases</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">Detailed Test Cases</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.CAAC.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.CAAC.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.CAAC.03</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.CAAC.04</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.COI.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.COI.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">DO.COT.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.AMC.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.AMC.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.CO.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.CO.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.CO.03</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.CO.04</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.VM.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.VM.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">AD.VM.03</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.CCP.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.CCP.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.BAAC.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.BAAC.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.MMC.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.MMC.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">MD.MMC.03</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.CWBC.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.DT.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.DT.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.RM.01</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.RM.02</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#detailed-test-cases">WU.RM.03</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#test-results">Test Results</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#individual-test-results">Individual Test Results</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#summary-of-test-results">Summary of Test Results</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Test-Plan-and-Results#exit-criteria-1">Exit Criteria</a>
**<h1> Introduction </h1>**

***

**<h2>Version Control</h2>**

***

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/Version_control.png" alt="HTML tutorial"> 
<br>
</div>
<br>

***

**<h2>Overview</h2>**

***

KAŞİF is an unmanned ground vehicle. The use case of the system had been explained in the SRS document. The system will be tested according to these features in different environments.

***

**<h2>Scope</h2>**

***

This document includes the test plan of the use cases, test cases according to the test plan, and test design specifications. Therefore, the following sections will explain how we will implement test cases and what will be the test criteria.


***

**<h2>Terminology</h2>**

***

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/Terminology.png" alt="HTML tutorial"> 
<br>
</div>
<br>


**<h1>FEATURES TO BE TESTED</h1>**

***
In this section, we will explain our test plan and provide general information regarding the features to be tested. Additionally, for each feature, there will be a Test Design Specification given at the end of this document.

***

**<h2>Detecting Objects</h2>**

***

KAŞİF UGV has a camera which can detect objects and send the real time video to our Android application. Therefore, users are capable of observing external threats around that environment.

***

**<h2>Autonomous Driving</h2>**

***

KAŞİF UGV can move without any human interaction. For that purpose, the system uses the outputs that are received from its sensors. In this way, it can act as a guard instead of soldiers. 

***

**<h2>Manual Driving</h2>**

***

KAŞİF UGV can be operated via our Android Application. For that purpose, the system has a Bluetooth module to transmit data. In this way, KAŞİF can be used for surveillance to make a reconnaissance. 

***

**<h2>Warning Users</h2>**

***

KAŞİF UGV can detect harmful objects specifically. When it detects such an object, a warning is sent to the Android Application, and a message is displayed on the screen.


**<h1>FEATURES NOT TO BE TESTED</h1>**

***

In this section, we described features which we will not be tested.

***

**<h2>Performance on different environments</h2>**

***

Our hardware components can be used when the environmental factors are regular. Therefore, we will not test KAŞİF UGV under such circumstances.

***

**<h2>Autonomous mode when the path is not regular</h2>**

***

KAŞİF UGV can operate in autonomous mode when the path is separated by obstacles. Because of the sensor’s performance, it cannot operate in any other road autonomously. Therefore, we will not test KAŞİF UGV when the path is not regular.


**<h1>ITEM PASS/FAIL CRITERIA</h1>**

***

To be able to get success on this project, our vehicle should move properly without a controller, or move according to the controller’s inputs, detect objects with high accuracy, and warn the user when the detected object is classified as a threat. If any of the features are described in Section 2, we will consider the test as failed.

***

**<h2>Exit Criteria</h2>**

***

•	100% of the test cases are executed
•	All High and Medium Priority test cases passed


**<h1>REFERENCES</h1>**

***

[1] 	CENG408_Group7_SRS,  March 25, 2022. Available:
<br>
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Requirement-Specification-(SRS)

[2] 	CENG408_Group7_SDD,  March 25, 2022. Available:
<br>
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/Software-Design-Description-(SDD)


**<h1>TEST DESIGN SPECIFICATIONS</h1>**

***

**<h2>Detecting Objects (DO)</h2>**

***

**<h2>Subfeatures to be tested</h2>**

***

**ESP-32 Camera and Android Application Connection (DO.CAAC)**

***

To be able to display detected objects on the screen, the ESP-32 Camera and Android Application must be connected via Wi-Fi. After the connection is handled, we receive a real time video on the screen. At this step, system is ready for detection procedure.

***

**Clarify Object Identity (DO.COI)**

***

Since we are detecting objects, the identity of each object is crucial because we want to know what the external objects in the environment are. Therefore, we require identity of each object with high accuracy. 

***

**Clarify Object Type (DO.COT)**

***

Once we observe objects and detect their identity, we should know the object type as it is threat or not. For that purpose, we clarify each object’s type based on their safety.

***

**<h2>Test Cases</h2>**

***

In this section, we listed related test cases for feature Detecting Objects (DO).

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/DO.CAAC.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/DO.COI.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/DO.COT01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

***

**<h2>Autonomous Driving (AD)</h2>**

***

**<h2>Subfeatures to be tested</h2>**

***

**Autonomous Mode Choice (AD.AMC)**

***

User should make a choice between autonomous and manual modes. When Autonomous Mode button is pressed vehicle needs to be configured as autonomous automatically.

***

**Checking Obstacles (AD.CO)**

***

KAŞİF UGV has a sensor which is responsible for checking obstacles. This sensor should calculate the distance between vehicle and obstacle and return the relative data.

***

**Vehicle Movement (AD.VM)**

***

KAŞİF UGV should start to move according to the sensor’s data. The distance should be calculated carefully to provide accidents and crashes. According to that information, vehicle should move from its current position.

**<h2>Test Cases</h2>**

***

In this section, we listed related test cases for feature Autonomous Driving (AD).

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/AD.AMC.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/AD.CO.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/AD.VM.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**<h2>Manual Driving (MD)</h2>**

***

**<h2>Subfeatures to be tested</h2>**

***

**Manual Mode Choice (MD.MMC)**

***

User should make a choice between autonomous and manual modes. When Manual Mode button is pressed vehicle needs to be configured as manual automatically.

***

**Check Cables and Power (MD.CCP)**

***

To be able to drive in manual mode, the Bluetooth sensor must be turned on and Bluetooth module should exist. This relationship should be checked before making this move.

***

**Bluetooth and Android Application Connection (MD.BAAC)**

***

For the vehicle to be driven manually, the Bluetooth and Android application must be connected via Wi-Fi. After connecting, the vehicle will be able to be driven with the motion screen.


**<h2>Test Cases</h2>**

***

In this section, we listed related test cases for feature Manual Driving (MD).

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/MD.MMC.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/MD.CCP.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/MD.BAAC.png" alt="HTML tutorial"> 
<br>
</div>
<br>

***

**<h2>Warning Users (WU)</h2>**

***

**<h2>Subfeatures to be tested</h2>**

***

**Checking Wi-fi and Bluetooth Connection (WU.CWBC)**

***

Detected dangerous objects must be transmitted by KAŞİF UGV. Additionally, detected objects must be able to be displayed on the warning screen. Therefore, ESP-32 Camera and Android app must be connected via Wi-Fi. The autonomous vehicle must be within Bluetooth range for transmitting the warning to the user. In this step, the system is ready for transmission and detection.

***

**Detecting Threat (WU.DT)**

***

The object is detected when dangerous objects or enemies move or are found in the facility. The vehicle warns the user depending on the correct identification of the detected hazardous object and its type.

***

**Reporting Message (WU.RM)**

***

KAŞİF UGV detects all objects while driving. It transmits a report to commander or controller (soldier) when hazardous materials or incidents are detected. This reporting message is displayed on the Android application screen with time and type knowledge.

**<h2>Test Cases</h2>**

***

In this section, we listed related test cases for feature Warning Users (WU).

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/WU.CWBC.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/WU.DT.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/test-dokuman-pics/blob/main/WU.RM.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

**<h2>Detailed Test Cases</h2>**

***


**DO.CAAC.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.CAAC.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.CAAC.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.CAAC.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.CAAC.03**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.CAAC.03.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.CAAC.04**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.CAAC.04.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.COI.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.COI.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.COI.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.COI.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**DO.COT.01**


<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/DO.COT.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>


***

**AD.AMC.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.AMC.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.AMC.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.AMC.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.CO.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.CO.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.CO.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.CO.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.CO.03**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.CO.03.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.CO.04**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.CO.04.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.VM.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.VM.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.VM.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.VM.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**AD.VM.03**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/AD.VM.03.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.CCP.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.CCP.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.CCP.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.CCP.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.BAAC.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.BAAC.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.BAAC.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.BAAC.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.MMC.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.MMC.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.MMC.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.MMC.02.YENI.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**MD.MMC.03**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/MD.MMC.03.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.CWBC.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.CWBC.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.DT.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.DT.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.DT.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.DT.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.RM.01**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.RM.01.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.RM.02**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.RM.02.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>

***

**WU.RM.03**

<br>

<div align ="center" ><img src="https://github.com/eylulceng/yeni_test_pic/blob/main/WU.RM.03.png" alt="HTML tutorial"> 
<br>
</div>
<br>

<br>


**<h1>Test Results</h2>**

***

**<h2>Individual Test Results</h2>**

***

Individual Test Results are given in the below.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/testresults/blob/main/fig1.png" alt="HTML tutorial"> 
<br>
</div>
<br>

***

**<h2>Summary of Test Results</h2>**

***

<br>

<div align ="center" ><img src="https://github.com/eylulceng/testresults/blob/main/fig2.png" alt="HTML tutorial"> 
<br>
</div>
<br>

We have operated 29 test cases and all test cases are passed. Therefore, exit criteria is provided.

***

**<h2>Exit Criteria</h2>**

***

We executed test cases which are given in the above table. All of test cases are passed. Software development process is completed within the estimated timeline successfully. Therefore, exit criteria is provided.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/testresults/blob/main/fig3.png" alt="HTML tutorial"> 
<br>
</div>
<br>