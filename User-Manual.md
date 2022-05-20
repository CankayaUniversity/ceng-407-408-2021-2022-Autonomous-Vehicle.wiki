> > 
***
# User Manual
<table align="center">
<td align="center">
<h3>
<b>
Ali BOZDOĞAN, Aleyna DEDE, Eylül ERDOĞAN 
<br>
Department of Computer Engineering, 
Çankaya University, May 20, 2022
</b>
</h3>
</td>
</table>

***

* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-introduction-">Introduction</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-esp32-cam-">ESP32 Cam</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-preparation-">Preparation</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-get-started-">Get Started</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-get-libraries-and-packages-">Get Libraries and Packages</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-hardware-">Hardware</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-software-">Software</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-upload-the-code-">Upload the Code</a>
* <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-start-the-project-">Start the Project</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-set-the-application-">Set the Application</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-set-the-vehicle-">Set the Vehicle</a>
  * <a href="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Vehicle/wiki/User-Manual#-run-the-project-">Run the Project</a>

*** 

**<h1>About This Guide</h1>**

***

This document is prepared to help users set up the basic software and hardware development environment for using KAŞİF UGV efficiently. Therefore, our primary goal is to explain how users can easily set up our environment by providing detailed steps and figures. 

<h3> Release Notes </h3>
<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/release.png" alt="HTML tutorial"> 
<br>
</div>
<br>

***

**<h1> Introduction </h1>**

***

**<h2> ESP32 Cam </h2>**

***

While using ESP32 in our project, we provided connection on 2.4 GHz band Wi-Fi network. The ESP32 which is in the RF frequency range of 2.412 GHz to 2.484 GHz has Maximum RF transmission power is 21.5 dBm. 
<br>
ESP32 that is powered by 40 nm provides Bluetooth 4.2 solutions on an unique chip, moreover, dual quality performance core is located also on this chip. ESP32 is the platform that meets the requests with its convenient design, security performance, power productive usage, durability and highly integrated structure. ESP32 hardware provides a useful software and hardware structure for developers. The software development system inside ESP32 was provided by Espressif. Espressif offers the development of IoT applications, Bluetooth, Wi-Fi and other useful features thanks to the system it has created.

***

**<h2> Preparation </h2>**

***

To create KAŞİF UGV, following materials must be satisfied:
* PC loaded with Windows, Linux or Mac operating system
* USB cables for both Arduino and FTDI modules
* Power bank and batteries with 3200 mAh and 3.7V
* Arduino IDE and Android Studio
* ESP-32 CAM, 4WD Car Kit, Arduino UNO, HC-SR04 and FTDI modules
* Jumpers to handle connections between boards
* Android device to operate our software application

***

**<h1> Get Started </h1>**

***

**<h2> Get Libraries and Packages </h2>**

***
Once the user has the toolchain explained in section 2.1, user also needs to install some specific libraries. 

<br>
In Arduino IDE, from File -> Preferences -> Additional Boards Manager URLs, add https://dl/.espressif.com/dl/package_esp32_index.json. Additionally, from Sketch -> Include Library -> Manage Libraries, install ESP32 package. The related path is given in following figure.

<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig1.png" alt="HTML tutorial"> 
<br>

_Figure 1_

</div>
<br>

After the installation of related package, it should be looking as following figure.

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig2.png" alt="HTML tutorial"> 
<br>

_Figure 2_

</div>
<br>

Once above packages are installed, Arduino IDE will be ready for usage of ESP-32 CAM. For Arduino UNO, there is no need to install any packages.

We use FTDI to upload code to ESP-32 CAM module. This FTDI module needs additional driver, so it must be installed to get successful run. Therefore, CH340 driver must be satisfied.

<br>
After the installation is handled, user should open the Device Manager and observe the following picture.

<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig3.png" alt="HTML tutorial"> 
<br>

_Figure 3_

</div>
<br>

For Arduino UNO board, there is no need to install any additional library, Arduino IDE has already packages for Arduino UNO board. The board should be selected as following before uploading the code. The detailed information will be given in 5. Upload the Code section.

To be able to run our android application, Android Studio environment must be also set up.

We use Arduino IDE with 1.8.12 version and Android Studio with 4.1.2 version. 

***

**<h1> Hardware </h1>**

***

Since our project is an autonomous unmanned land vehicle, it includes a lot of equipment. By supporting with pictures, it will be shown which electronic and mechanical parts can be connected and how. The sensor used in the picture below is the distance sensor. It is used for the vehicle to operate autonomously from obstacles. Its working logic, on the other hand, can measure the distance by sending beams at a constant speed to the obstacles in front of it.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig4.png" alt="HTML tutorial"> 
<br>

_Figure 4 - HC-SR-04_

</div>
<br>

In this section, the necessary Bluetooth module for using our vehicle remotely manually is shown.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig5.png" alt="HTML tutorial"> 
<br>

_Figure 5 - HC-05_

</div>
<br>

The connections of the motor driver are shown for our vehicle to move. Thanks to the motor driver, we can control the direction and speed of our vehicle thanks to the autonomous mode on the Arduino and the manual driving we provide via Bluetooth.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig6.png" alt="HTML tutorial"> 
<br>

_Figure 6 - Motor Driver_

</div>
<br>

The connection of the tool module we use for the connection of the ESP32 camera we use is shown.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig7.png" alt="HTML tutorial"> 
<br>

_Figure 7 - ESP32 with FTDI_

</div>
<br>

***

**<h1> Software </h1>**

***

Our project includes several programming languages and different programming environments. Part of our software includes C, and this part is responsible for movement of the vehicle and receiving & transmitting the data from user. Another important part of our project is written with Java with Android Studio IDE. In this project, we have .xml documents, tflite document and java files. After the source-code is provided, user should get the .apk file of the application to be installed by android device. For that purpose, in Android Studio, we select Build and after that we select Generate Signed Bundle / APK. The related part is given in following figure.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig8.png" alt="HTML tutorial"> 
<br>

_Figure 8_

</div>
<br>

After that, user should observe following frame and from there, s/he should select the APK option.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig9.png" alt="HTML tutorial"> 
<br>

_Figure 9_

</div>
<br>

Next, user needs to select the build path.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig10.png" alt="HTML tutorial"> 
<br>

_Figure 10_

</div>
<br>

When the .apk file is generated, user should install it to android device. In the application, user will prompt to open Bluetooth of the device. After that, s/he chooses the related HC-05 module. If these steps are handled successfully, user should be observing following figure.

After Bluetooth configuration is handled and the above figure is observed, the ESP-32 CAM is the next module that needs to be configured. To have successful connection, 2.4 Ghz configuration must be provided since ESP-32 CAM is able to communicate with this baud-rate. This configuration can be set up as following steps. First, user should open “Open Network & Network Settings”. In Mobile hotspot section, turn on mobile hotspot. Network band should be configured as 2.4 Ghz. User should observe following figure.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig11.png" alt="HTML tutorial"> 
<br>

_Figure 11_

</div>
<br>

***

**<h1> Upload the Code </h1>**

**<h5> For uploading ESP32: </h5>**

* To be able to upload to ESP32, 4 materials must be provided. These are ESP32, mini usb cable and jumper and FTDI adapter.
* Install ESP32 in Arduino Ide with following these steps:
File > Preferences 

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig12.png" alt="HTML tutorial"> 
<br>

_Figure 12_

</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig13.png" alt="HTML tutorial"> 
<br>

_Figure 13_

</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig14.png" alt="HTML tutorial"> 
<br>

_Figure 14_

</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig15.png" alt="HTML tutorial"> 
<br>

_Figure 15_

</div>
<br>

* ESP32 module is selected from the Tools section of Arduino, then the baud rate is set as given in the code.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig16.png" alt="HTML tutorial"> 
<br>

_Figure 16_

</div>
<br>

* The port number that the FTDI module is connected to is checked from the device manager and next the port number is selected.
* After the connections are supplied, enter the serial port and press reset once. After that it is checked to see if the ESP32 is powered. If there is no power, it can be tried again by changing the baud rate.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig17.png" alt="HTML tutorial"> 
<br>

_Figure 17_

</div>
<br>

* It should be observed that the code is verified in Arduino Ide. 
* In EsP32's hardware, UOT must be connected to RX, UOR must be connected to TX, GND must be connected GND, 5V connected with 5V. It should also be connected GPIO0 to GND, when programming the ESP32. After the program is transferred, unplug USB, disconnect GPIO0 from GND.
* GPO and IO0 must be connected in EsP32's hardware. Check code is uploading or not.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig18.png" alt="HTML tutorial"> 
<br>

_Figure 18_

</div>
<br>

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig19.png" alt="HTML tutorial"> 
<br>

_Figure 19_

</div>
<br>

* The serial port opens. Disconnect GPIO0 from GND.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig20.png" alt="HTML tutorial"> 
<br>

_Figure 20_

</div>
<br> 

* In serial monitor, baud rate should be selected whichever you set. 

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig21.png" alt="HTML tutorial"> 
<br>

_Figure 21_

</div>
<br> 

* If the real time video is not observed in the application, the above steps should be checked and tried again.

**<h5> For uploading Arduino: </h5>**

* The Arduino program opens.
* Click on the Tools menu.
* Used the Arduino board type is selected from the Board section in the Tools menu. Next the port which the card is connected is selected from the Port section in the same menu.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig22.png" alt="HTML tutorial"> 
<br>

_Figure 22_

</div>
<br> 

* The RX and TX cables on the Arduino are removed.
* Arduino board is ready to upload code.
* The code can be checked by clicking the Blink sign. 

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig23.png" alt="HTML tutorial"> 
<br>

_Figure 23_

</div>
<br> 

* Thus, it can be observed if there are any errors. 
* Accordingly, the code can be loaded by clicking the Ok sign. 

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig24.png" alt="HTML tutorial"> 
<br>

_Figure 24_

</div>
<br> 

* After clicking Ok sign, the message "Done uploading" is observed in the submenu. In this way, the code will be uploaded to the Arduino board.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig25.png" alt="HTML tutorial"> 
<br>

_Figure 25_

</div>
<br> 

***

**<h1> Start the Project </h1>**

***

**<h2> Set the Application </h2>**

***

When the .apk file is generated, user should install it to android device. In the application, user will prompt to open Bluetooth of the device. After that, s/he chooses the related HC-05 module. If these steps are handled successfully, user should be observing following figure. If this figure can be observed, manual and autonomous modes should be performed when the related buttons are used.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig26.png" alt="HTML tutorial"> 
<br>

_Figure 26_

</div>
<br> 

If above figure is observed with no error, Bluetooth connection is satisfied successfully. Next, user should check the Camera connection. ESP-32 CAM needs to have 2.4 Ghz. If this configuration is already satisfied, when pushing STREAM button, user should observe the real-time video on the screen. After that, by pressing DETECT button, a box around objects should be appear and user can observe these detections from the device’s screen.

***

**<h2> Set the Vehicle </h2>**

***

It is observed that the power is given by pressing the "Set the vehicle button" on the vehicle. 
If the LEDs are not lit, the batteries must be charged.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig27.png" alt="HTML tutorial"> 
<br>

_Figure 27_

</div>
<br> 

***

**<h2> Run the Project </h2>**

***

Our vehicle can be controlled with manual and autonomous options thanks to the mobile application we developed over Android Studio.

You can choose which feature to choose by selecting the buttons on the mobile application.

* You can do a manual drive by selecting the buttons here.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig28.png" alt="HTML tutorial"> 
<br>

_Figure 28_

</div>
<br> 

* With this button, you can switch the vehicle to autonomous driving.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig29.png" alt="HTML tutorial"> 
<br>

_Figure 29_

</div>
<br> 

* From here you can turn on the led for night driving.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig30.png" alt="HTML tutorial"> 
<br>

_Figure 30_

</div>
<br> 

* You can see the image live with this button.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig31.png" alt="HTML tutorial"> 
<br>

_Figure 31_

</div>
<br> 

* From here, you can see the vehicle's real-time object detection.

<br>

<div align ="center" ><img src="https://github.com/eylulceng/user_manual_pics/blob/main/fig32.png" alt="HTML tutorial"> 
<br>

_Figure 32_

</div>
<br> 