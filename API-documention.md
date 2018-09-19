# OpenMiniHub Gateway API
List of API commands
* [createObject](#createobject-\--create-the-new-place) - Create the new Place
* [removeObject](#removeobject-\--remove-the-place) - Remove the place
* [listObjects](#listobjects-\--list-the-places) - List the Places
* [listDevices](#listdevices-\--list-devices) - List Devices
* [listDeviceTypes](#listdevicetypes-\--list-defined-device-types) - List defined device types
* [listMessageTypes](#listmessagetypes-\--list-device-message-types) - List device message types
* [listNodes](#listnodes-\--get-list-of-nodes) - Get list of nodes
* [updateGateway](#updategateway-\--update-gateway-software-from-git-repo) - update Gateway software from git repo
* [getDeviceValues](#getdevicevalues-\--get-requested-device-latest-values) - Get requested device latest values
* [attachDeviceToObject](#attachdevicetoobject-\--attach-the-device-to-the-place) - Attach the device to the Place
* [detachDeviceFromObject](#detachdevicefromobject-\--detach-the-device-from-the-place) - Detach the device from the Place

### To call API commands you must provide:
Property | Type | Description
--- | --- | ---
ID | Integer | Command ID
CMD | String | Command name
PARAMETERS | Array | List of parameters required for command

### Command _OUTPUT_ will return:
Property | Type | Description
--- | --- | ---
ID | Integer | Command ID
RESULT | Integer | Command result [0-false,1-true]
PAYLOAD | Array | List of payload


## createObject - Create the new Place
#### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
name | String | Object name
parentid | String | Parent object ID | YES

#### OUT: payload :
Property | Type | Description
--- | --- | ---
id | String | Object ID


## listObjects - List the Places
#### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
parentid | String[] | Array of parent object ID | YES

#### OUT: payload[] :
Property | Type | Description
--- | --- | ---
name | String | Object name
parentid | String | Parent object ID
devices | String[] | Array of devices ID attached to place
id | String | Object ID


## removeObject - Remove the Place
#### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of object ID to remove

#### OUT: payload :
Property | Type | Description
--- | --- | ---
message | String | Message



## listDevices - list devices
#### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
devicetype | Integer[] | Array of device types | YES
objectid | String[] | Array of object ID <br/>__null__ - to get not assigned devices <br/> __"all"__ - to get all assigned devices | YES

#### OUT: payload[]:
Property | Sub-property |Type | Description | Optional?
--- | --- | --- | --- | ---
id |   | Integer | Device id in node
type |   | Integer | Device type
name |   | String | Device name | YES
objectid |   | String | Object ID where device is assigned | YES
nodeid |   | String | Node ID




## listDeviceTypes - List defined device types
#### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
types | Integer[] | Array of device types | YES

#### OUT: payload:
Property | Type | Description
--- | --- | ---
name | String | Device type description/name
value | String | Device type value definition
type | Integer | Device type


## listMessageTypes - List device message types
#### IN: parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
types | Integer[] | Array of device message types | YES

#### OUT: payload:
Property | Type | Description
--- | --- | ---
name | String | Device message type description
value | String | Device message type value definition
type | Integer | Device message type


## listNodes - Get list of nodes
#### IN:  none

#### OUT: payload[] :
Property | Sub-property | Type | Description | Optional?
--- | --- | --- | --- | ---
type |   | String | Node type (OpenNode / ESP)
name |   | String | Node firmware name
version |   | String | Node firmware version
devices[] |   | Array | Array of node devices
|   | id | String | Device ID
|   | type | String | Device type
|   | name | String | Device name | YES
|   | objectid | String | Object ID where device is assigned | YES
id |   | String | node ID


## updateGateway - update Gateway software from git repo
#### IN: none

#### OUT: payload:
Property | Type | Description
--- | --- | ---
message | String | Status about GW update process


## getDeviceValues - Get requested device latest values
#### IN: parameters[] :
Property | Type | Description | Optional?
--- | --- | --- | ---
nodeid | String | Node ID | YES
deviceid | Integer | Device ID | YES

#### OUT: payload[] :
Property | Sub-propery | Type | Description
--- | --- | --- | ---
nodeid |   | String | Node ID
deviceid |   | Integer | Device id
devicetype |   | Integer | Device type
messages |   | Array[] | List of device messages
|   | msgtype | Integer | Message type
|   | msgvalue | String<br/>Float | Message value. Type is changing depending on value
|   | updated | Integer | Last update timestamp
|   | rssi | Integer | Signal strnegth
|   | id | String | Message ID

## attachDeviceToObject - Attach the device to the Place
#### IN: parameters[] :
Property | Type | Description | Optional?
--- | --- | --- | ---
nodeid | String | Node ID | YES
deviceid | Integer | Device ID | YES
objectid | String | Object ID | YES

#### OUT: payload:
Property | Type | Description
--- | --- | ---
message | String | Status about device attaching to place

## detachDeviceFromObject - Detach the device from the Place
#### IN: parameters[] :
Property | Type | Description | Optional?
--- | --- | --- | ---
nodeid | String | Node ID | YES
deviceid | Integer | Device ID | YES

#### OUT: payload:
Property | Type | Description
--- | --- | ---
message | String | Status about device detaching fromo place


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

## createDeviceType - create virtual device
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
name | String | Virtual device name
contacttype | String[] | Array of contact types

### OUT: payload :
Property | Type | Description
--- | --- | ---
id | String | Device type ID

## removeDeviceType - Remove virtual device template
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of device type ID

### OUT: payload :
Property | Type | Description
--- | --- | ---
message | String | Message


## listDeviceTypes - list availale virtual devices by contact type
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

## removeDevice - remove virtual device
### IN:  parameters :
Property | Type | Description | Optional?
--- | --- | --- | ---
id | String[] | Array of device ID |

### OUT: payload[]:
Property | Type | Description
--- | --- | ---
message | String | Message
