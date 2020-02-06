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
* 
### Initial setup for EMS
* Create the folder _/home/pi/microserver/other_
* Create the folder _/home/pi/microserver/tw_
* Create the folder _/home/pi/microserver/updates_
* Create the folder _/home/pi/microserver/staging_
* Create the folder _/home/pi/microserver/instructions_
* Create the folder _/home/pi/microserver/logs_
* run the following command chmod 755 for other, tw, updates, staging 
![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/pi_microserver.png)
### Configure config.json
* Change directory to _/home/pi/microserver/etc_
* Configure _config.json_ with following details
`{
    "ws_servers": [{
        "host": "ptcu-thingworx74-fundamentals.portal.ptc.io",
        "port": 443
    }],
    "appKey": "8ecbd70c-3036-450d-ae3d-dc7e169e7693",
    "logger": {
        "level":             "INFO",
        "publish_directory": "\/home\/pi\/microserver\/logs",
        "publish_level":     "INFO",
        "max_file_storage":  2000000,
        "auto_flush":        true
    },
    "http_server":  {
        "ssl": false,
        "authenticate": false
    },
    "ws_connection": {
        "encryption": "ssl"
    },
    "certificates": {
        "validate": false
    },
    "tunnel": {
        "buffer_size":    8192,
        "read_timeout":   10,
        "idle_timeout":   300000,
        "max_concurrent": 4
    },
    "file": {
        "buffer_size": 8192,
        "max_file_size": 8000000000,
        "virtual_dirs": [
            {"other":   "\/home\/pi\/microserver\/other"},
            {"tw":      "\/home\/pi\/microserver\/tw"},
            {"updates": "\/home\/pi\/microserver\/updates"},
            {"instructions": "\/home\/pi\/microserver\/instructions"},
            {"logs": "\/home\/pi\/microserver\/logs"}
        ],
        "staging_dir":  "\/home\/pi\/microserver\/staging"
    }
`

### Configure config.lua
* Change directory to _/home/pi/microserver/etc_
* Configure _config.lua_ with following details

`scripts.log_level = "INFO"`

`scripts.script_resource_ssl = false`
`scripts.script_resource_authenticate = false `

`scripts.SK_TG_Refrigerator = {
        file = "thing.lua",
        template = "Refrigirator",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}`

`scripts.SK_TG_Microwave = {
        file = "thing.lua",
        template = "Microwave",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}`

`scripts.SK_TG_TV = {
        file = "thing.lua",
        template = "TV",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}`
***
### Configure event_log files for the appliances
* Refrigerator Events (_events_refrigerator.log_) in _/home/pi/microserver/logs_
`Timestamp,Temperature,Power,DoorStatus,EggStatus,MilkStatus
1501507774000,4,2,"closed","true","Available"
1501507774000,4,2,"closed","true","Available"
1501507774000,4,2,"Open","true","NotAvailable"
1501507774000,35,2,"closed","true","NotAvailable"
1501507774000,32,2,"Open","true","NotAvailable"`
* Microwave Events (_events_microwave.log_) in _/home/pi/microserver/logs_
`Timestamp,Temperature,Power,DoorStatus,UsageStatus
1501507774000,4,2,"closed","Available"
1501507774000,4,2,"Open","Available"
1501507774000,4,2,"closed","Available"`
* TV Events (_events_tv.log_) in _/home/pi/microserver/logs_
`Timestamp,Temperature,Power,Channel,UsageStatus
1501507774000,4,2,"HBO","Available"
1501507774000,4,2,"National Geography","Available"
1501507774000,4,2,"Sprots","Available"
1501507774000,4,2,"Movie","inUse"
1501507774000,4,2,"Sony","inUse"
1501507774000,4,2,"Sony","inUse"`

### Configure Handlers for Microwave, Refrigerator & TV
#### Handler for Microwave _microwave_h.lua_
`module("handlers.microwave_h", thingworx.handler.extend)`

`function read(me, pt, headers, query)`
    	`log.info(p_data.name,"Entering TV Read Handler function")`
  
	csvtools = require("csvtools")
	csvFile = io.open("\/home\/pi\/microserver\/logs\/events_microwave.log", "r")
  
	if csvFile~=nil then 
		log.info(p_data.name,"File is available")
	else 
		log.info(p_data.name,"File not available") 
	end
  
	log.info(p_data.name,"File Opened")
  
	local lastLine = csvtools.getLastLine(csvFile)
  
    if lastLine~=nil then 
		log.info(p_data.name,"Data is read from file")
	else 
		log.info(p_data.name,"Data is NOT  in file") 
	end
  
`  local timestamp = tonumber(lastLine[1])`
`  local temperature = tonumber(lastLine[2])`
`  local powerConsumption = tonumber(lastLine[3])`
`  local DoorStatus = tostring(lastLine[4])`
`  local inUse = tostring(lastLine[5])`
  
`  local logStr = "Collected the data for refrigerator Temperature" `
`  log.info(p_data.name,logStr)`
` -- io.close(csvFile)`
	
`  tw_mutex.lock()`

`  -- Set the 'current' values if the internal 'next' cache `
`  -- has been updated`
`  local functionType = pt.functionType`
`  if(functionType == "temperature") then
		--User set value, just set it if it changed
    pt.value = temperature
    pt.time = timestamp
    pt.quality = "GOOD"
  end `

`  if(functionType == "power") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:Power ") 
    pt.value = powerConsumption
    pt.time = timestamp
    pt.quality = "GOOD"
  end`
`  if(functionType == "door") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:DoorStatus ") 
    pt.value = DoorStatus
    pt.time = timestamp
    pt.quality = "GOOD"
  end`
`  if(functionType == "inUse") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:inUse ") 
    pt.value = inUse
    pt.time = timestamp
    pt.quality = "GOOD"
  end `


`  pt.next = nil`
`  tw_mutex.unlock()`
  
`  return 200`
`end`

`function write(me, pt, headers, query, data)`

`  tw_mutex.lock()`

`  pt.next = {
    value = data.value,
    time = os.time() * 1000,
    quality = data.quality or "GOOD"
  }`

`  tw_mutex.unlock()`

`  return 200`
`end`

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