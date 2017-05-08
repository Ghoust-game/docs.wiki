| Topic | Payload | Info |
| --- | --- | --- |
| `GHOUST/clients/{clientId}/status` | ? | ? |
| `GHOUST/clients/{clientId}/events` | ? | ? |
| `GHOUST/clients/{clientId}/events/button` | ? | ? |
| `GHOUST/clients/{clientId}/events/accelerometer` | ? | ? |
| `GHOUST/clients/{clientId}/events/gestures` | ? | ? |
| `GHOUST/clients/{clientId}/events/battery` | ? | ? |
| `GHOUST/clients/{clientId}/config` | ? | ? |
| `GHOUST/clients/{clientId}/config/led` | ? | ? |
| `GHOUST/clients/{clientId}/config/vibro` | ? | ? |
| `GHOUST/clients/{clientId}/config/buzzer` | ? | ? |
| `GHOUST/clients/{clientId}/config/accel_warn` | ? | ? |
| `GHOUST/clients/{clientId}/config/accel_out` | ? | ? |
| `GHOUST/server/changegame` | `name` | Change server game mode |
| `GHOUST/server/status/gamemodes` | `name1,name2,...` | List game modes [Retained Message] |
| `GHOUST/server/status/activegames` | `id:name1,id:name2,...` | List active game [Retained Message] |
| `GHOUST/server/version/{componentName}/latest` | `version` | Info about latest version of a software component |
| `GHOUST/server/version/{componentName}/current` | `version` | Info about current version of a software component |


--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/status

currently not in use

should state CONNECTED / DISCONNECTED, maybe the server will handle this.


--

the **events** tree is reports events that happen at the client side.

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/events/button

contains CLICK or LONGPRESS .. pretty self explaining. duh?


--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/events/accelerometer

currently reports:

 WARNSHOCK (\<float\>)

 OUTSHOCK (\<float\>)

(\<float\>) == the value that triggered the event (should be above threshold)

currently this is a value that is higher than an accumulated sum of shock events over a certain time.

--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/events/gestures


* PORTRAIT_UP
* PORTRAIT_DOWN
* LANDSCAPE_RIGHT   
* LANDSCAPE_LEFT     
* FLAT

reports orientation of the chip.

could be used in configuration for example

maybe this should be triggeed ofer an MQTT config request for menu setups and such.







--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/events/battery

**contains integer 0-1023**

* 0== total empty
* 1023== 100%charged
* danger zone is ! <450 for LIPO operated ghoust clients
* might differ for batteries and NiMH reloadable batteries







--

the config tree sets values and state on the client.

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/config/led

RAW:1023,1023,1023  

= R,G,B each field NEEDS to be 4 bytes long currently.

0023 instead of ,23,  for example RAW:0023,0512,1023

there will be a fourth parameter for a timeout that will be triggered over a timer asynchronously.


TBD: 

PRESET:\<1-5\> 

maybe some rainbow animation or something similar..


--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/config/vibro

PRESET:\<1-4\>

different vibration patterns.

these need to be tested and implemented 

also documentation needs to be written..

RAW:\<frequency\>,\<duration\>



--


GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/config/buzzer


PRESET:\<1-5\>

plays one of five different sounds.

this event is BLOCKING and should NOT be used during an active game!!


RAW:\<frequency\>,\<duration\>

setzt buzzer to a frequency for a certain time.  (nonblocking)

--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/config/accel_warn

sets the threshold before an WARNSHOCK event is triggered

expects a float value

currently defaults to 10.0
 
--

GHOUST/clients/GHOUST_\<ID1\>-\<ID2\>/config/accel_out

sets the threshold before an OUTSHOCK event is triggered

expects a float value

currently defaults to 20.0 

--

GHOUST/server/changegame

makes the server change the game. payload is a comma-separated list of the game(s) to be started. all current games will be stopped and the new ones initialized.