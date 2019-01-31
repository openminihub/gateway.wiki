# OpenMiniHub Gateway API
List of API commands
- [OpenMiniHub Gateway API](#openminihub-gateway-api)
    - [To call API commands you must provide:](#to-call-api-commands-you-must-provide)
    - [Command _OUTPUT_ will return:](#command-output-will-return)
  - [createPlace - Create the new Place](#createplace---create-the-new-place)
      - [IN: parameters :](#in-parameters)
      - [OUT: payload :](#out-payload)
  - [listPlaces - List the Places](#listplaces---list-the-places)
      - [IN: parameters :](#in-parameters--1)
      - [OUT: payload[] :](#out-payload)
  - [removePlace - Remove the Place](#removeplace---remove-the-place)
      - [IN: parameters :](#in-parameters--2)
      - [OUT: payload :](#out-payload--1)
  - [renamePlace - Rename the Place](#renameplace---rename-the-place)
      - [IN: parameters :](#in-parameters--3)
      - [OUT: payload :](#out-payload--2)
  - [listDevices - list devices](#listdevices---list-devices)
      - [IN: parameters :](#in-parameters--4)
      - [OUT: payload[] :](#out-payload--1)
  - [renameDevice - Rename the Device](#renamedevice---rename-the-device)
      - [IN: parameters :](#in-parameters--5)
      - [OUT: payload :](#out-payload--3)
  - [listDeviceTypes - List defined device types](#listdevicetypes---list-defined-device-types)
      - [IN: parameters :](#in-parameters--6)
      - [OUT: payload[] :](#out-payload--2)
  - [listMessageTypes - List device message types](#listmessagetypes---list-device-message-types)
      - [IN: parameters :](#in-parameters--7)
      - [OUT: payload[] :](#out-payload--3)
  - [listNodes - Get list of nodes](#listnodes---get-list-of-nodes)
      - [IN: none](#in-none)
      - [OUT: payload[] :](#out-payload--4)
  - [renameNode - Rename the Node](#renamenode---rename-the-node)
      - [IN: parameters :](#in-parameters--8)
      - [OUT: payload :](#out-payload--4)
  - [getDeviceValues - Get requested device latest values](#getdevicevalues---get-requested-device-latest-values)
      - [IN: parameters[] :](#in-parameters)
      - [OUT: payload[] :](#out-payload--5)
  - [attachDeviceToPlace - Attach the device to the Place](#attachdevicetoplace---attach-the-device-to-the-place)
      - [IN: parameters :](#in-parameters--9)
      - [OUT: payload:](#out-payload)
  - [detachDeviceFromPlace - Detach the device from the Place](#detachdevicefromplace---detach-the-device-from-the-place)
      - [IN: parameters :](#in-parameters--10)
      - [OUT: payload:](#out-payload-1)

### To call API commands you must provide:
| Property   | Type    | Description                             |
| ---------- | ------- | --------------------------------------- |
| ID         | Integer | Command ID                              |
| CMD        | String  | Command name                            |
| PARAMETERS | Array   | List of parameters required for command |

### Command _OUTPUT_ will return:
| Property | Type    | Description                     |
| -------- | ------- | ------------------------------- |
| ID       | Integer | Command ID                      |
| RESULT   | Integer | Command result [0-false,1-true] |
| PAYLOAD  | Array   | List of payload                 |

## createPlace - Create the new Place
#### IN:  parameters :
| Property  | Type   | Description     | Optional? |
| --------- | ------ | --------------- | --------- |
| name      | String | Place name      |
| parent_id | String | Parent place ID | YES       |
#### OUT: payload :
| Property  | Type    | Description     |
| --------- | ------- | --------------- |
| id        | Integer | Place ID        |
| name      | String  | Place name      |
| parent_id | String  | Parent place ID |

## listPlaces - List the Places
#### IN:  parameters :
| Property  | Type    | Description     | Optional? |
| --------- | ------- | --------------- | --------- |
| parent_id | Integer | Parent place ID | YES       |
#### OUT: payload[] :
| Property  | Type    | Description     |
| --------- | ------- | --------------- |
| id        | Integer | Place ID        |
| name      | String  | Place name      |
| parent_id | String  | Parent place ID |

## removePlace - Remove the Place
#### IN:  parameters :
| Property | Type      | Description                 | Optional? |
| -------- | --------- | --------------------------- | --------- |
| id       | Integer[] | Array of place ID to remove |
#### OUT: payload :
| Property      | Type  | Description    |
| ------------- | ----- | -------------- |
| placesRemoved | Array | Removed places |

## renamePlace - Rename the Place
#### IN:  parameters :
| Property | Type   | Description        | Optional? |
| -------- | ------ | ------------------ | --------- |
| id       | String | Place ID to rename |
| name     | String | Place name to set  |
#### OUT: payload :
| Property     | Type  | Description   |
| ------------ | ----- | ------------- |
| placeRenamed | Array | Renamed place |

## listDevices - list devices
#### IN: parameters :
| Property      | Type      | Description           | Optional? |
| ------------- | --------- | --------------------- | --------- |
| node_id       | String[]  | Array of node ID      | YES       |
| devicetype_id | Integer[] | Array of device types | YES       |
| place_id      | Integer[] | Array of place ID     | YES       |
#### OUT: payload[] :
| Property      | Sub-property | Type    | Description                       | Optional? |
| ------------- | ------------ | ------- | --------------------------------- | --------- |
| node_id       |              | String  | Node ID                           |
| id            |              | String  | Device ID in node                 |
| devicetype_id |              | Integer | Device type ID                    |
| name          |              | String  | Device name                       |
| place_id      |              | Integer | Place ID where device is assigned | YES       |

## renameDevice - Rename the Device
#### IN:  parameters :
| Property | Type   | Description         | Optional? |
| -------- | ------ | ------------------- | --------- |
| node_id  | String | Node ID to rename   |
| id       | String | Device ID to rename |
| name     | String | Device name to set  |
#### OUT: payload :
| Property      | Type  | Description    |
| ------------- | ----- | -------------- |
| deviceRenamed | Array | Renamed device |

## listDeviceTypes - List defined device types
#### IN: parameters :
| Property | Type      | Description              | Optional? |
| -------- | --------- | ------------------------ | --------- |
| id       | Integer[] | Array of device type IDs | YES       |
| type     | Integer[] | Array of device types    | YES       |
#### OUT: payload[] :
| Property | Type     | Description                            |
| -------- | -------- | -------------------------------------- |
| id       | Integer  | Device type ID                         |
| type     | Integer  | Device type                            |
| name     | String   | Device type description/name           |
| messages | String[] | Array of available messages for device |

## listMessageTypes - List device message types
#### IN: parameters :
| Property | Type      | Description                   | Optional? |
| -------- | --------- | ----------------------------- | --------- |
| id       | Integer[] | Array of device message IDs   | YES       |
| type     | String[]  | Array of device message types | YES       |
#### OUT: payload[] :
| Property | Type    | Description                |
| -------- | ------- | -------------------------- |
| id       | Integer | Device message ID          |
| type     | String  | Device message type        |
| name     | String  | Device message description |
| ro       | Boolean | Is message READ ONLY?      |

## listNodes - Get list of nodes
#### IN:  none
#### OUT: payload[] :
| Property | Type   | Description                | Optional? |
| -------- | ------ | -------------------------- | --------- |
| type     | String | Node type (OpenNode / ESP) |
| name     | String | Node name                  |
| board    | String | Node firmware name         |
| version  | String | Node firmware version      |
| ip       | String | Node IP adress             | YES       |
| id       | String | node ID                    |

## renameNode - Rename the Node
#### IN:  parameters :
| Property | Type   | Description       |
| -------- | ------ | ----------------- |
| id       | String | Node ID to rename |
| name     | String | Node name to set  |
#### OUT: payload :
| Property    | Type  | Description  |
| ----------- | ----- | ------------ |
| nodeRenamed | Array | Renamed node |

## getDeviceValues - Get requested device latest values
#### IN: parameters[] :
| Property  | Type   | Description | Optional? |
| --------- | ------ | ----------- | --------- |
| node_id   | String | Node ID     | YES       |
| device_id | String | Device ID   | YES       |
#### OUT: payload[] :
| Property      | Sub-propery    | Type    | Description             |
| ------------- | -------------- | ------- | ----------------------- |
| node_id       |                | String  | Node ID                 |
| device_id     |                | String  | Device id               |
| devicetype_id |                | Integer | Device type ID          |
| name          |                | String  | Device name             |
| place_id      |                | Integer | Place ID                |
| messages      |                | Array[] | List of device messages |
|               | messagetype_id | Integer | Message type            |
|               | value          | Float   | Message value           |
|               | rssi           | Integer | Signal strnegth         |
|               | updatedAt      | Date    | Last update timestamp   |

## attachDeviceToPlace - Attach the device to the Place
#### IN: parameters :
| Property  | Type    | Description |
| --------- | ------- | ----------- |
| node_id   | String  | Node ID     |
| device_id | String  | Device ID   |
| place_id  | Integer | Place ID    |
#### OUT: payload:
| Property       | Type  | Description     |
| -------------- | ----- | --------------- |
| deviceAttached | Array | Attached device |

## detachDeviceFromPlace - Detach the device from the Place
#### IN: parameters :
| Property  | Type   | Description |
| --------- | ------ | ----------- |
| node_id   | String | Node ID     |
| device_id | String | Device ID   |
#### OUT: payload:
| Property       | Type  | Description     |
| -------------- | ----- | --------------- |
| deviceDetached | Array | Detached device |
