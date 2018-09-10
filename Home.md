# OpenMiniHub Gateway API

## createObject - Create the new Place
===================================
IN:  parameters :
name              String    Object name
parentid          String    Parent object ID - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload :
id                String    Object ID


## listObjects - List the Places
=============================
IN:  parameters :
parentid          String[]  Array of parent object ID - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload[] :
name              String    Object name
parentid          String    Parent object ID
devices           String[]  Array of devices ID attached to place
id                String    Object ID


## removeObject - Remove the Place
===============================
IN:  parameters :
id                String[]  Array of object ID to remove

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload :
message           String    Message


## createDeviceType - create virtual device
========================================
IN:  parameters :
name              String    Virtual device name
contacttype       String[]  Array of contact types

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload :
id                String    Device type ID


## removeDeviceType - Remove virtual device template
=================================================
IN:  parameters :
id                String[]  Array of device type ID

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload :
message           String    Message


listDeviceTypes - list availale virtual devices by contact type
===============================================================
IN:  parameters :
contacttype       String[]  Array of list contact types - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload:
name              String    Device name
contacttype       String[]  Array of contact types in device
id                String    Device type ID


createDevice - Create virtual device from template
==================================================
IN: parameters :
devicetypeid      String    Device type ID
name              String    Device name
objectid          String    Object ID
contact[]:
  contacttype       String    Contact type
  nodeid            String    Node ID
  contactid         String    Node contact id

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload:
id                String    Device ID


listDevices - list virtual devices
==================================
IN: parameters :
devicetypeid      String[]  Array of device type ID - OPTIONAL
objectid          String[]  Array of object ID - OPTIONAL
contacttype       String[]  Array of contact type - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload[]:
device, name, object, messages:[], id }]


removeDevice - remove virtual device
====================================
IN:  parameters :
id               String[]   Array of device ID

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload[]:
message           String    Message


listContactTypes - List defined contact types
=============================================
IN: parameters :
contacttypes      String[]  Array of list contact types - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload:
name              String    Contact type description/name
value             String    Contact type value ID
id                String    Contact type ID


listMessageTypes - List contact message types
=============================================
IN: parameters :
msgtype           String[]  Contact message type - OPTIONAL

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload:
name              String    Contact message type description
value             String    Contact message type value ID
id                String    Contact message type ID


listNodes - Get list of nodes
=============================
IN:  none

OUT: 
id, result        Number    command id, command result[0-false,1-true]
payload[] :
networkid         String    node notwork id (1-255(OpenNode), MAC (ESP))
type              String    node type (OpenNode / ESP)
name              String    node firmware name
version           String    node firmware version
contacts          String[]  node contacts {id, type}
id                String    node ID


updateGateway - update Gateway software from git repo
=====================================================
IN: none

OUT:
id, result        Number    command id, command result[0-false,1-true]
payload:
message           String    Status about GW update process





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

getDeviceValues - Get requested device latest values
===============
IN:  parameters : { devices:[] }
OUT: id, result, payload:[{ device, type, message, value, updated, rssi, id }]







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
