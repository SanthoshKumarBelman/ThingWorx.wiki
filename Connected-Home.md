# Connected Home POC in Brief:
An IoT related Proof of concept or Proof of Technology for the connected home. 

This POC demonstrates and covers the steps followed in achieving the goal.

With the connected home, one can monitor, check and instruct household appliances remotely using a Smartphone or Laptop from anywhere say office, mall, theater so on and so forth. 

## Tools & technology
* Raspberry Pi (Edge Gateway / Edge Server)
* Edge MicroServer
* PTC Thingworx 
* BalencaEtcher (for flashing SD)
* VNC client for Remote connection with Raspberry Pi
* Putty for Remote connection with Raspberry Pi
* WinSCP for remote file transfer to Raspberry Pi
* Sensors attached with (Refrigerator, Microwave & Television)
* Understanding of Lua script
* Understanding of Java Script

## Steps followed (in brief)
* Setup up the Raspberry Pi (Model 2 / 3 / 4) and 16GB SD card (I have used 32 GB)
* Configure the EMS Gateway and define the properties for Thing using Lua script
* Simulate the appliance logs into file and Lua would process these events to Thingworx using WSAlways on
* In Thingworx, define the Thing Template for Refrigerator, Microwave & Television
* In Thingworx, configure the properties as Remote in Thing Templates
* In Thingworx, define the Thing for Refrigerator, Microwave & Television (with Thing Template as a base)
* In Thingworx, model the UI & design the page with required widgets 
* Conduct the end to end testing and Monitor appliance over Smartphone / Laptop (remotely)

## Setup up the Raspberry Pi (Model 2 / 3 / 4)
* Install EMS on the Raspberry Pi
* Download the Respbian OS
* Download BalencaEtcher from ([https://www.balena.io/etcher/](https://www.balena.io/etcher/)) to flash the OS image into SD card
* Insert the SD card into the laptop using SD Card reader & format the SD card
***
* Format SD card (refer below diagram)

![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/SD%20Formatting.png)
***
* Flash SD Card (refer below diagram)

![Flash SD Card](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/FlashOS_1.png)
***
* Flash SD completed (refer below diagram)

![Flash SD completed](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/FlashOS_2.png)
***
* Configure Raspeverry with _network_ details
* Configure VNC Server as _Enabled_ (this would help to connect Raspberry Pi remotely)
## Configure EMS / Edge MicroServer
### Install EMS
### Configure config.json
### Configure config.lua
### Configure event_log files for the appliances
### Configure Thing templates.lua
* Refrigerator
* Microwave
* TV

## Thingworx - implementation
### Define Thing Tempates & Thing
### Configure Remote Properties

## Thingworx - UI implementation
### Model Layout & Widgets
### COnfigure widgets

## Testing & Snapshots