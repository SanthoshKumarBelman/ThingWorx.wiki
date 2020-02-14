# Connected Home POC in Brief:
An IoT related Proof of concept or Proof of Technology for the connected home. 

This POC demonstrates and covers the steps followed in achieving the goal.

With the connected home, one can monitor, check and instruct household appliances remotely using a Smartphone or Laptop from anywhere say office, mall, theater so on and so forth. 
## High Level Architecture
![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/High-%20Architecture.png)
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

## Setup the Raspberry Pi (Model 2 / 3 / 4)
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
```
{
    "ws_servers": [{
        "host": "YOUR_THINGWORX_HOSTED_URL",
        "port": 443
    }],
    "appKey": "YOUR_THINGWORX_API_KEY",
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
```

### Configure config.lua
* Change directory to _/home/pi/microserver/etc_
* Configure _config.lua_ with following details
```
scripts.log_level = "INFO"

scripts.script_resource_ssl = false
scripts.script_resource_authenticate = false 

scripts.SK_TG_Refrigerator = {
        file = "thing.lua",
        template = "Refrigirator",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}

scripts.SK_TG_Microwave = {
        file = "thing.lua",
        template = "Microwave",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}
scripts.SK_TG_TV = {
        file = "thing.lua",
        template = "TV",
        scanRate = 10000,
        sw_update_dir = "\/home\/pi\/microserver\/updates"
}
```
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
* Change directory to _/home/pi/microserver/etc/custom/handlers_ and create file _microwave_h.lua_
```
module("handlers.microwave_h", thingworx.handler.extend)`

function read(me, pt, headers, query)`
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
  
  local timestamp = tonumber(lastLine[1])
  local temperature = tonumber(lastLine[2])
  local powerConsumption = tonumber(lastLine[3])
  local DoorStatus = tostring(lastLine[4])
  local inUse = tostring(lastLine[5])
  
  local logStr = "Collected the data for refrigerator Temperature" 
  log.info(p_data.name,logStr)
 -- io.close(csvFile)
	
  tw_mutex.lock()

  -- Set the 'current' values if the internal 'next' cache 
  -- has been updated
  local functionType = pt.functionType
  if(functionType == "temperature") then
		--User set value, just set it if it changed
    pt.value = temperature
    pt.time = timestamp
    pt.quality = "GOOD"
  end 
  if(functionType == "power") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:Power ") 
    pt.value = powerConsumption
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "door") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:DoorStatus ") 
    pt.value = DoorStatus
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "inUse") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:inUse ") 
    pt.value = inUse
    pt.time = timestamp
    pt.quality = "GOOD"
  end 


  pt.next = nil
  tw_mutex.unlock()
  
  return 200
end

function write(me, pt, headers, query, data)

  tw_mutex.lock()

  pt.next = {
    value = data.value,
    time = os.time() * 1000,
    quality = data.quality or "GOOD"
  }

  tw_mutex.unlock()

  return 200
end
```
#### Handler for Microwave _TV_h.lua_
* Change directory to _/home/pi/microserver/etc/custom/handlers_ and create file _TV_h.lua_
```
module("handlers.TV_h", thingworx.handler.extend)

function read(me, pt, headers, query)
    
	log.info(p_data.name,"Entering TV Read Handler function")
  
	csvtools = require("csvtools")
	csvFile = io.open("\/home\/pi\/microserver\/logs\/events_TV.log", "r")
  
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
		log.info(p_data.name,"Data is NOT  from file") 
	end
  
  local timestamp = tonumber(lastLine[1])
  local temperature = tonumber(lastLine[2])
  local powerConsumption = tonumber(lastLine[3])
  local channel = tostring(lastLine[4])
  local inUse = tostring(lastLine[5])
  
  local logStr = "Collected the data for refrigerator Temperature" 
  log.info(p_data.name,logStr)
 -- io.close(csvFile)
	
  tw_mutex.lock()

  -- Set the 'current' values if the internal 'next' cache 
  -- has been updated
  local functionType = pt.functionType
  if(functionType == "temperature") then
		--User set value, just set it if it changed
    pt.value = temperature
    pt.time = timestamp
    pt.quality = "GOOD"
  end

  if(functionType == "power") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:Power ") 
    pt.value = powerConsumption
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "channel") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:Channel ") 
    pt.value = channel
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "inUse") then
		--User set value, just set it if it changed
	log.info(p_data.name,"Inside function:inUse ") 
    pt.value = inUse
    pt.time = timestamp
    pt.quality = "GOOD"
  end 


  pt.next = nil
  tw_mutex.unlock()
  
  return 200
end

function write(me, pt, headers, query, data)

  tw_mutex.lock()

  pt.next = {
    value = data.value,
    time = os.time() * 1000,
    quality = data.quality or "GOOD"
  }

  tw_mutex.unlock()

  return 200
end
```
#### Handler for _Refrigirator_h_v2.lua_
* Change directory to _/home/pi/microserver/etc/custom/handlers_ and create file _Refrigirator_h_v2.lua_
```
module("handlers.Refrigirator_h_v2", thingworx.handler.extend)

function read(me, pt, headers, query)

        log.info(p_data.name,"Entering Refrigerator Read Handler function")

        csvtools = require("csvtools")
        csvFile = io.open("\/home\/pi\/microserver\/logs\/events_refrigerator.log", "r")

        if csvFile~=nil then
                log.info(p_data.name,"File is available")
        else
                log.info(p_data.name,"File not available")
        end

        log.info(p_data.name,"File Opened")

        local lastLine = csvtools.getLastLine(csvFile)

    if lastLine~=nil then
                log.info(p_data.name,"Data is read from file")
                local temp = tonumber(lastLine[2])
                local milkSts = tostring(lastLine[6])
                log.info(p_data.name,temp)
                log.info(p_data.name,milkSts)
        else
                log.info(p_data.name,"Data is NOT  from file")
        end

  local timestamp = tonumber(lastLine[1])
  local temperature = tonumber(lastLine[2])
  local powerConsumption = tonumber(lastLine[3])
  local doorStatus = tostring(lastLine[4])
  local eggStatus = tostring(lastLine[5])
  local milkStatus = tostring(lastLine[6])
  local logStr = "Collected the data for refrigerator Temperature"
  log.info(p_data.name,logStr)
 -- io.close(csvFile)

  tw_mutex.lock()

  -- Set the 'current' values if the internal 'next' cache
  -- has been updated
  local functionType = pt.functionType
  if(functionType == "temperature") then
                --User set value, just set it if it changed
    pt.value = temperature
    pt.time = timestamp
    pt.quality = "GOOD"
  end

  if(functionType == "power") then
                --User set value, just set it if it changed
        log.info(p_data.name,"Inside function:Power ")
    pt.value = powerConsumption
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "door") then
                --User set value, just set it if it changed
        log.info(p_data.name,"Inside function:door ")
    pt.value = doorStatus
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "eggStatus") then
                --User set value, just set it if it changed
        log.info(p_data.name,"Inside function:eggStatus ")
    pt.value = doorStatus
    pt.time = timestamp
    pt.quality = "GOOD"
  end
  if(functionType == "milk") then
                --User set value, just set it if it changed
        log.info(p_data.name,"Inside function:milk ")
    pt.value = milkStatus
    pt.time = timestamp
    pt.quality = "GOOD"
  end

  pt.next = nil
  tw_mutex.unlock()

  return 200
end


function write(me, pt, headers, query, data)

  tw_mutex.lock()

  pt.next = {
    value = data.value,
    time = os.time() * 1000,
    quality = data.quality or "GOOD"
  }

  tw_mutex.unlock()

  return 200
end
```
### Configure _templates.lua_ for _Microwave, Refrigerator & TV_
#### Template for Microwave _microwave.lua_
* Change directory to _/home/pi/microserver/etc/custom/templates_ and create file _microwave.lua_
````
module ("templates.Microwave", thingworx.template.extend)
dataShapes.MicrowaveReading(
  { name = "Temperature", baseType = "INTEGER" },
  { name = "Amps", baseType = "NUMBER" },
  { name = "DoorStatus", baseType = "STRING", aspects = {defaultValue="Unknown"} },
  { name = "inUse", baseType = "STRING", aspects = {defaultValue="Unknown"} },
  { name = "Time", baseType = "DATETIME" }
)
properties.powerConsumption = { baseType="NUMBER", pushType="NEVER", value=10, handler="microwave_h", functionType="power"}
properties.doorStatus = { baseType="STRING", pushType="NEVER", value="Open", handler="microwave_h", functionType="door"}
properties.usageStatus = { baseType="STRING", pushType="NEVER", value="Not Available", handler="microwave_h", functionType="inUse" }
properties.temperature = { baseType="NUMBER", pushType="NEVER", value=1, handler="microwave_h", functionType="temperature"}
serviceDefinitions.MicrowaveReading(
  output { baseType="INFOTABLE", description="The Microwave's current readings", aspects={dataShape="MicrowaveReading"} },
  description { "Returns the Microwave's current readgings" }
)
services.GetMicrowaveReading = function(me, headers, query, data)
  tw_mutex.lock()
  local ds = DataShape.MicrowaveReading:clone()
  tw_mutex.unlock()
  local result = tw_infotable.createInfoTable(ds)
  csvtools = require("csvtools")
  csvFile = io.open("\/home\/pi\/microserver\/logs\/events_microwave.log", "r")
  local lastLine = csvtools.getLastLine(csvFile)
   local success, err = result:addRow({
     Time = tonumber(lastLine[1]),
	 Temperature = tonumber(lastLine[2]),
	 Amps = tonumber(lastLine[3]),
	 DoorStatus = tostring(lastLine[4]),
	 CurrentStatus = tostring(lastLine[5])
  })
if err then return 400, err end
  return 200, result
end
serviceDefinitions.Instruct_Microwave(
  input { name="instruction", baseType="STRING", description="The Task to perform operations like restart, poweroff" },
  output { baseType="NOTHING", description=" " },
  description { "Restart the Refrigerator" }
)
services.Instruct_Microwave = function(me, headers, query, data)
  if not data.instruction then
    return 400, "Instruction is missing. You must provide the instruction like restart, poweroff"
  end
  csvtools = require("csvtools")
  csvFile = io.open("\/home\/pi\/microserver\/logs\/microwave_instruction_details.csv", "r")
  local csvTable = csvtools.csvfile2table(csvFile)
  local instruct = data.instruction
  print("Instruction received = " .. instruct)
  print("Instruction received data.instruction = " .. data.instruction)
  local instructionRow = 0
  for k, v in ipairs(csvTable) do
    print("V [k] = " .. v[k] .. "--k = " .. k)
	if v[k] ==  instruct then
		instructionRow = k
		break
	end  -- end of if
  end  -- end of for
  
  if instructionRow == 0 then
	local msgStr = "Instrcution details provided is = " .. instructionRow .. " not matching. Please provide the correct instuction details"
	return 400, msgStr
  end -- end of if
  
  local task = csvTable[instructionRow][1]
  local sheduled_at = csvTable[instructionRow][2]
  local timeStamp = tostring(os.time())
  local wait = csvTable[instructionRow][3]
  local logDetails = timeStamp .. "..Task = " .. task .. " Scheduled at (in min) = " .. sheduled_at .. " with waiting windwo (in min) = " .. wait
  local instrcutionLogFilename = "log_" .. tostring(os.time()) .. "microwave_activity.logs"
  local instrcutionLogPath = "\/home\/pi\/microserver\/logs\/events_microwave.log\/" .. instrcutionLogFilename
  instructionLogFile = io.open(instrcutionLogPath, "w")
  instructionLogFile:write(logDetails)
  instructionLogFile:close()
    return 200, nil
end  -- end of function
````
#### Template for Refrigerator _Refrigirator.lua_
* Change directory to _/home/pi/microserver/etc/custom/templates_ and create file _Refrigirator.lua_
```
module ("templates.Refrigirator", thingworx.template.extend)

dataShapes.RefrigeratorReading(
  { name = "Temperature", baseType = "INTEGER" },
  { name = "Amps", baseType = "NUMBER" },
  { name = "DoorStatus", baseType = "STRING", aspects = {defaultValue="Unknown"} },
  { name = "MilkStatus", baseType = "STRING", aspects = {defaultValue="Unknown"} },
  { name = "Time", baseType = "DATETIME" }
)



properties.powerConsumption = { baseType="NUMBER", pushType="NEVER", value=10, handler="Refrigirator_h_v2", functionType="power"}
properties.doorStatus = { baseType="STRING", pushType="NEVER", value="Open", handler="Refrigirator_h_v2", functionType="door"}
--properties.eggStatus = { baseType="BOOLEAN", pushType="NEVER", value=true, handler="Refrigirator_h_v2", functionType="eggStatus" }
properties.milkStatus = { baseType="STRING", pushType="NEVER", value="Not Available", handler="Refrigirator_h_v2", functionType="milk" }
properties.temperature = { baseType="NUMBER", pushType="NEVER", handler="Refrigirator_h_v2", functionType="temperature"}


serviceDefinitions.GetRefrigeratorReading(
  output { baseType="INFOTABLE", description="The Refrigerator's current readings", aspects={dataShape="RefrigeratorReading"} },
  description { "Returns the Refrigerator's current readgins" }
)

services.GetRefrigeratorReading = function(me, headers, query, data)
  tw_mutex.lock()
  local ds = DataShape.RefrigeratorReading:clone()
  tw_mutex.unlock()
  local result = tw_infotable.createInfoTable(ds)

  csvtools = require("csvtools")
  csvFile = io.open("\/home\/pi\/microserver\/logs\/refrigerator_events.csv", "r")


  local lastLine = csvtools.getLastLine(csvFile)

  local success, err = result:addRow({
     Temperature = tonumber(lastLine[2]),
         Amps = tonumber(lastLine[3]),
         DoorStatus = tostring(lastLine[4]),
         MilkStatus = tostring(lastLine[6]),
         Time = tonumber(lastLine[1])
  })

  if err then return 400, err end
  return 200, result
end

serviceDefinitions.Instruct_Refrigerator(
  input { name="instruction", baseType="STRING", description="The Task to perform operations like restart, poweroff" },
  output { baseType="NOTHING", description=" " },
  description { "Restart the Restart the Refrigerator" }
)

services.Instruct_Refrigerator = function(me, headers, query, data)
  if not data.instruction then
    return 400, "Instruction is missing. You must provide the instruction like restart, poweroff"
  end

 --[[
  csvtools = require("csvtools")
  csvFile = io.open("\/home\/pi\/microserver\/instructions\/instruction_details.csv", "r")
  local csvTable = csvtools.csvfile2table(csvFile)

  local instruct = data.instruction
  print("Instruction received = " .. instruct)
  print("Instruction received data.instruction = " .. data.instruction)
  local instructionRow = 0

  for k, v in ipairs(csvTable) do
    print("V [k] = " .. v[k] .. "--k = " .. k)
        if v[k] ==  instruct then
                instructionRow = k
                break
        end  -- end of if
  end  -- end of for

  if instructionRow == 0 then
        local msgStr = "Instrcution details provided is = " .. instructionRow .. " not matching. Please provide the correct instuction details"
        return 400, msgStr
  end -- end of if

  local task = csvTable[instructionRow][1]
  local sheduled_at = csvTable[instructionRow][2]
  local timeStamp = tostring(os.time())
  local wait = csvTable[instructionRow][3]
  local logDetails = timeStamp .. "..Task = " .. task .. " Scheduled at (in min) = " .. sheduled_at .. " with waiting windwo (in min) = " .. wait
  local instrcutionLogFilename = "log_" .. tostring(os.time()) .. "instruction.logs"
  local instrcutionLogPath = "\/home\/pi\/microserver\/logs\/" .. instrcutionLogFilename
  instructionLogFile = io.open(instrcutionLogPath, "w")
  instructionLogFile:write(logDetails)
  instructionLogFile:close()
  ]]

  local instruct = data.instruction
  if instruct == "Restart" then
        print("Powering off.....")
        --io.popen("vcgencmd poweroff")
        --subprocess.Popen(['sudo', 'shutdown', '-h', 'now'])
        os.execute("sudo shutdown -h now")
  end


  return 200, nil
end  -- end of fuction
```

#### Template for Refrigerator _TV.lua_
* Change directory to _/home/pi/microserver/etc/custom/templates_ and create file _TV.lua_
## Start Edge Micro Server
* Change directory to _/home/pi/microserver_
* Execute the commands: _sudo ./wsems_ and _sudo ./luaScriptResource_
* Check the logs _/microserver/logs/wsems_log1.log_
```
[FORCE] 2019-12-20 11:38:55,213 ./wsems: Initializing EMS ....
[FORCE] 2019-12-20 11:38:55,213 main: Using config file /home/pi/microserver/etc/config.json
[INFO ] 2019-12-20 11:38:55,213 ./wsems: Creating the WsEms proxy.
[INFO ] 2019-12-20 11:38:55,213 ./wsems: Starting HTTP Server.
[WARN ] 2019-12-20 11:38:55,213 Main: Encryption is disabled on HTTP Server.
[WARN ] 2019-12-20 11:38:55,213 Main: Authentication is disabled on the HTTP Server.
[INFO ] 2019-12-20 11:38:55,214 ./wsems: Initializing the ThingWorx REST interface.
[FORCE] 2019-12-20 11:38:55,214 httpServer: starting http server port=8000
[INFO ] 2019-12-20 11:38:55,214 wsEmsProxy::initialize: FIPS is disabled.
[INFO ] 2019-12-20 11:38:55,214 wsEmsProxy::initialize: Encryption is enabled on Web Socket connection.
[WARN ] 2019-12-20 17:08:55,216 SDK: SDK Version: 2.2.0
[WARN ] 2019-12-20 17:08:55,216 SDK: TLS Library: OpenSSL
[WARN ] 2019-12-20 17:08:55,216 SDK: TLS Library Version: 1.0.2l-fips
[WARN ] 2019-12-20 17:08:55,217 SDK: FIPS Capable
[INFO ] 2019-12-20 11:38:55,331 WsProxy::initialize: EMS Version 5.4.5.512
[INFO ] 2019-12-20 11:38:55,331 WsProxy::initialize: twApi singleton initialized
[WARN ] 2019-12-20 11:38:55,332 WsProxy::initialize: Certificate validation is disabled.
[INFO ] 2019-12-20 11:38:55,334 wsEmsProxy::initialize: Initialization complete!
[INFO ] 2019-12-20 11:38:55,335 ./wsems: Starting the connection.
```
## Thingworx - implementation
### Define Thing Tempates & Thing
![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/Thingworx-Composer.gif)
### Configure Remote Properties

## Thingworx - UI implementation
### Model Layout & Widgets
* Use tab widget and configured it for 3 tabs
* Other widgets used are: panel, gauge, LED, label
* Repeat the above steps in all the 3 tabs accordingly
* map the service & properties from the Things(Microwave, Refrigerator, TV) with respective widgets in Tabs
### Configure widgets (Refer the below image)
![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/Thingworx_UI_modelling.gif)
## Testing & Snapshots
![](https://github.com/SanthoshKumarBelman/ThingWorx/blob/master/SmartApp.gif)