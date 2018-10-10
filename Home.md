
# Intelligent Gateway Demo

<img src="https://github.com/logimic/gateway-dashboard/blob/master/src/theme/IOT-logo.png" width="425"/> <img src="https://github.com/logimic/gateway-dashboard/blob/master/src/theme/Logimic_logo_full.png" width="425"/> 

|  |  |
|--|--|
|![image](https://github.com/logimic/gateway-dashboard/blob/master/src/theme/IOT-logo.png)   |  ![image2](https://github.com/logimic/gateway-dashboard/blob/master/src/theme/Logimic_logo_full.png) | 


## Run Open Edge Gateway

### Start
in gateway Ubuntu system launch **StartOegwDemo** shortcut. It opens terminal windows.

### Quit
Close all open terminal window by Ctrl-C or by **x** icon

### Notes
* Another way how to run gateway
  * Open Terminal and start `$ sudo /home/upsquared/logimic/deploy/start.sh`
* or launch all necessary components individually from Terminal windows:
    - `$ /home/upsquared/logimic/deploy/www/start.sh`
    - `$ sudo /home/upsquared/logimic/deploy/iqrf-gateway-daemon/start.sh`
    - wait cca 20 sec to daemon initialization
    - `$ sudo /home/upsquared/logimic/deploy/oegw/daemon/start.sh`

It is necessary to use `sudo` as we didn't solve yet user access to GPIO ports and SPI used by IQRF DCTR72 (coordinator) installed inside UP2 case. You can see links to web applications on the desktop.

## Manage Gateway Scenarios 

### 1. Recognize my family

Many customers like their personal light profile. If you have tried color bulb at home you might know how annoying is manual switching to you profile anytime when anybody else used his own. Our system recognizes you and automatically selects your profile.

Load **script0.js** which ensures following gateway logic:

- If the system detects no face the light is off.
- If the system detects female face it switch light to the red.
- If the system detects male face it switch light to the blue.
- If the system detects more people it switch light to green.

### 2. Welcome light

When somebody approaches your door you want to provide nice light You probably know automatic move detectors switching lights on. ...unfortunately also always when dog, cat or even wind makes any movement. Smart system turns light on only when person approaches your doors.

Load **script1.js** which ensures following gateway logic:

- If the system detects no face the light is off.
- If the system detects any face it switches on green light.

### 3. Kids light

Green light is turned on when any kid appears. 

Load **script2.js** which ensures following gateway logic:

- If the system detects no face the light is off.
- If the system detects any face equal or over 23 the light is off.
- If the system detects any face below 23 age it turns on green light.

### 4. Party event

Turn it all when somebody appears :)

Load **script3.js** which ensures following gateway logic:

- If the system detects no face the light is off.
- If the system detects any face it turns on all colors.

## Gateway Manager for loadign scenarios

1. Open your internet browser on any computer/tablet in network.
2. Type address **http://192.168.1.1:8181** where **192.168.1.1** is the IP address of your gateway in network. _**Please enter your real IP address.**_
3. You will see **Open Edge Gateway Manager** dashboard 

![image](https://user-images.githubusercontent.com/27553492/46699343-c66bc380-cc19-11e8-9203-3ed7d862f176.png)

4. Please verify the green indication of connection to gateway in the right corner. If the off-line is indicated the gateway is off or inaccessible via network.

5. Verify the **Gateway** control is selected.

6. Then you can select available scenarios from drop-down list. The scenario code you can see and edit on the left side in **Scenario** window.

7. Click **Submit** and you chosen scenario is immediately loaded to the gateway. No restarts needed, gateway immediately changes its behavior.

8. [Any issue, need reinstall, need update...](https://github.com/logimic/gateway-manager) 

## Gateway Dashboard

The dashboard indicates a behavior of your home automatization.

1. Open your internet browser on any computer/tablet in network.

2. Type address **http://192.168.1.1:8181** where **192.168.1.1** is the IP address of your gateway in network. _**Please enter your real IP address.**_

3. You will see **Gateway Dashboard** screen. 

![image](https://user-images.githubusercontent.com/27553492/46699836-4b0b1180-cc1b-11e8-9a83-c737e9f1eca1.png)

4. You can switch skin between **Male**, **Female** and **Adaptive**. The last one will ensure that the dashboard will be changed by recognized face.

## Demo architecture

### SW components

- **oegw** is prototype of **Logimic Open Edge Gateway**. As one of running components there is FaceRecognition using existing face recognition libraries already installed on the machine without any changes.
- **iqrf-gateway-daemon** is build from Beta sources. (Release packages running as a system daemon shall be published by IQRF Tech in 28.10.2018)
- **Local Web server** providing http access to **gateway-dashboard** and **gateway-manager**. https://www.npmjs.com/package/local-web-server
- **gateway-manager** is tool for loading scenarios remotely via web browser. [More here..](https://github.com/logimic/gateway-manager)
- **gateway-dashboard** displays gateway data remotely via web browser. [More here..](https://github.com/logimic/gateway-dashboard)

### Hardware components
- UP2
- camera
- keybord + mouse (not provided)
- USB wifi stick (can be removed in case of wired Ethernet connection)
- LED driver (see general note bellow) + Power source 230V/12V + RGB LED strip
- Three IQRF  DCTR72 devices
  - 1st installed in UP2 as coordinator nadr=0
  - 2nd installed in DK-EVAL-04A board inside LED driver nadr=1
  - 3rd installed in DK-EVAL-04A board nadr=2 

### General notes to demo - important!!!

- All software is installed, ensure right hardware connection.
- LED colors switching affects face recognition. **LED shouldn't shine directly to camera** angle of view. In such case it may lead to oscillating of gender model => e.g. man in read, female in blue and vice versa, when switching logic is set to change color according gender probability.
- UP2 machine works very hard when processing face recognition. DCTR72 installed in UP2 case measures temperature near or above 57 °C after 10 minutes. **We recommend to install external fan** on the case to keep long term running.
- LED driver controller is **quick and dirty prototype for demo purposes only!** Do not open hardware box. It is supposed to be installed behind the scene. Used DK-EVAL-04A board is inside the box turned on and its battery is from time to time automatically charged from  from 12V LED power source. 
- The second  DK-EVAL-04A board with DCTR72 (marked as 2) can be placed somewhere to measure indoor temperature. It shall be charged (by ordinary Android phone charger) from time to time as it has RF receiver on all the time without any consumption optimalisation. We didn't measure how long it survives. 

