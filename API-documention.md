# OpenMiniHub Gateway API
List of API commands
* [create an anchor](#anchors-in-markdown)

### To call API commands you must provide:
Property | Type | Description
--- | --- | ---
ID | Number | Command ID
CMD | String | Command name
PARAMETERS | Array | List of parameters required for command

### Command _OUTPUT_ will return:
Property | Type | Description
--- | --- | ---
ID | Number | Command ID
RESULT | NUMBER | Command result [0-false,1-true]
PAYLOAD | Array | List of payload


## createObject - Create the new Place
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
name | String | Object name
parentid | String | Parent object ID | YES

### OUT: payload :
Property | Type | Description
--- | --- | ---
id | String | Object ID


## listObjects - List the Places
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
parentid | String[] | Array of parent object ID | YES

### OUT: payload[] :
Property | Type | Description
--- | --- | ---
name | String | Object name
parentid | String | Parent object ID
devices | String[] | Array of devices ID attached to place
id | String | Object ID


## removeObject - Remove the Place
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of object ID to remove

### OUT: payload :
Property | Type | Description
--- | --- | ---
message | String | Message


## createDeviceType - create virtual device
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
name | String | Virtual device name
contacttype | String[] | Array of contact types

OUT: payload :
Property | Type | Description
--- | --- | ---
id | String | Device type ID

(#anchors-in-markdown)
## removeDeviceType - Remove virtual device template
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of device type ID

### OUT: payload :
Property | Type | Description
--- | --- | ---
message | String | Message


##listDeviceTypes - list availale virtual devices by contact type
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
contacttype | String[] | Array of list contact types | YES

### OUT: payload:
Property | Type | Description
--- | --- | ---
name | String | Device name
contacttype | String[] | Array of contact types in device
id | String | Device type ID


## createDevice - Create virtual device from template
### IN: parameters :
Property | Sub-property |Type | Description | Optional?
--- | --- | --- | --- | ---
devicetypeid |   | String | Device type ID
name |   | String | Device name
objectid |   | String | Object ID
contact[] |
|   | contacttype | String | Contact type
|   | nodeid | String | Node ID
|   | contactid | String | Node contact id

### OUT: payload:
Property | Type | Description
--- | --- | ---
id | String | Device ID


## listDevices - list virtual devices
### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
devicetypeid | String[] | Array of device type ID | YES
objectid | String[] | Array of object ID | YES
contacttype | String[] | Array of contact type | YES

### OUT: payload[]:
Property | Sub-property |Type | Description
--- | --- | --- | ---
name |   | String | Virtual device name
contact[] |
|   | contacttype | String | Contact type
|   | nodeid | String | Node ID
|   | contactid | String | Node contact id
id |   | String | Device ID


## removeDevice - remove virtual device
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of device ID |

### OUT: payload[]:
Property | Type | Description
--- | --- | ---
message | String | Message


## listContactTypes - List defined contact types
### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
contacttypes | String[] | Array of list contact types | YES

### OUT: payload:
Property | Type | Description
--- | --- | ---
name | String | Contact type description/name
value | String | Contact type value ID
id | String | Contact type ID


## listMessageTypes - List contact message types
### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
msgtype | String[] | Array of contact message type | YES

### OUT: payload:
Property | Type | Description
--- | --- | ---
name | String | Contact message type description
value | String | Contact message type value ID
id | String | Contact message type ID


## listNodes - Get list of nodes
### IN:  none

### OUT: payload[] :
Property | Sub-property | Type | Description
--- | --- | --- | ---
networkid |   | String | node notwork id (1-255(OpenNode), MAC (ESP))
type |   | String | node type (OpenNode / ESP)
name |   | String | node firmware name
version |   | String | node firmware version
contacts[] |   | Array | Array of node contacts {id, type}
|   | id | String | Contact ID
|   | id | String | Contact type ID
id |   | String | node ID


## updateGateway - update Gateway software from git repo
### IN: none

### OUT: payload:
Property | Type | Description
--- | --- | ---
message | String | Status about GW update process


## getDeviceValues - Get requested device latest values
###IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
device | String[] | Array of device ID | YES

###OUT: payload[] :
Property | Type | Description
--- | --- | ---
devicetypeid | String | Device type ID
objectid | String | Object ID
nodeid | String | Node ID
contactid | String | Contact id
contacttype | String | Contact type
msgtype | String | Message type id
value | String | Message payload / value
updated | String | Last update timestamp
rssi | String | Signal strnegth
id | String | Message ID





getNodeContactValues
====================
IN:  parameters : { nodes:[] }
OUT: payload:[{ node, contact, type, message, value, updated, rssi, id }]

subscribeDevices - Subscribe for device messages
================
IN: parameters : { devices:[]? }
OUT: id, result, payload:[ message ]

listUnusedDevices - Get list of unassigned devices
=================
IN:  none
OUT: id, result, payload:[{ device, name, messages:[], object, id }]

attachDeviceToObject - Attach the device to the Place
====================
IN:  parameters : { object, device }
OUT: id, result, payload:[{ message }]

==============================
========== OBSOLETE ==========
==============================

getNodeContacts - use getNodeContactValues
===============
IN:  parameters : { node }
OUT: payload : 

listNodesForObject - use listObjects
==================
IN:  parameters : { object }
OUT: payload : { nodes: [] }
