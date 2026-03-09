
# HHD Protocol Integration – Kafka & API

Technical documentation for integrating IoT devices using the **HHD 808 Protocol**, consuming device data through **Apache Kafka**, and controlling devices via the **HHD Online API**.

---

# 1. Overview

The **HHD 808 Protocol** is used for communication between IoT devices (smart locks, trackers, gateways, sensors) and the monitoring platform.

Devices periodically send telemetry containing:

- GPS position
- Device status
- Events and alarms
- Telemetry and battery data

These messages are processed by the platform and distributed to other systems through **Kafka**.

Architecture:

Device → TCP Server → Protocol Parser → Kafka → APIs / Services / Analytics

---

# 2. Communication Architecture

Data flow:

1. The device establishes a TCP connection with the server.
2. The device sends binary messages using the HHD protocol.
3. The server decodes the message.
4. Data is converted into JSON.
5. JSON is published to Kafka topics.
6. Consumer services process the data.

---

# 3. Protocol Message Structure

All protocol messages follow the structure:

Identifier | Header | Body | Check Code | Identifier

Frame format:

7E | MessageID(2) | BodyAttr(2) | TerminalID(6 BCD) | MsgSerial(2) | Body | Checksum | 7E

Field description:

Identifier → Frame delimiter (0x7E)  
MessageID → Protocol identifier  
BodyAttr → Payload length and attributes  
TerminalID → Device identification (BCD)  
MsgSerial → Sequential message number  
Body → Message payload  
Checksum → XOR validation

---

# 4. Special Bytes and Escape Rules

To prevent conflicts with the frame delimiter, escape characters are used.

Escape table:

Original Byte → Transmitted Bytes  
0x7E → 0x7D 0x02  
0x7D → 0x7D 0x01

Decoding process:

1. Detect frame delimiters (0x7E)
2. Remove start and end delimiters
3. Perform unescape conversion
4. Validate checksum
5. Parse header and body

---

# 5. Main Protocol Messages

Most important information comes from a few Message IDs.

## 0x0200 – Real-time Position and Status

Main telemetry message sent by devices.

Contains:

- GPS coordinates
- alarms
- device state
- speed
- direction
- timestamp
- battery

Example data:

Latitude
Longitude
Speed
Direction
Time
Status

---

## 0x0210 – Historical Position Upload

Used when the device reconnects after being offline.

The device uploads stored GPS records.

Example packet:

7E 02 10 00 00 11 22 33 44 55 66 00 01 64 7E

---

## 0x8001 – Platform Universal Response

Acknowledgment message sent by the server to confirm message reception.

Example:

7E 80 01 00 00 11 22 33 44 55 66 00 01 F7 7E

---

## 0x0310 – Terminal Parameter Configuration

Used by the platform to configure device parameters.

Example:

7E 03 10 00 00 11 22 33 44 55 66 00 01 65 7E

---

## 0x0313 – Parameter Query Response

Response from device with configuration parameters.

Example:

7E 03 13 00 00 11 22 33 44 55 66 00 01 66 7E

---

# 6. Device Events

Events are transmitted inside message **0200**.

Examples:

0x0000 → Lock closed  
0x0001 → Lock opened  
0x0007 → Platform seal command  
0x0008 → Platform unseal command  
0x0010 → Device tampering detected  
0x0011 → Cable cut

---

# 7. Kafka Data Streaming

After decoding the protocol message, the server publishes structured JSON to Kafka.

Example topic:

ig2apiDataInfo_<DeveloperID>_<DeveloperKey>

Example JSON:

{
  "deviceCode": "708047661934",
  "protocolTypeEncode": "t0200",
  "lat": "-23.2139596",
  "lng": "-45.8997280",
  "speed": "0.0",
  "battery": "101"
}

No additional protocol decoding is required by consumers.

---

# 8. Data Processing Flow

Device  
↓  
TCP Server  
↓  
Protocol Parser  
↓  
JSON Transformation  
↓  
Kafka Producer  
↓  
Kafka Topic  
↓  
Consumers

---

# 9. API Usage

The **HHD Online API** allows external systems to:

- query devices
- send commands
- verify command execution

All requests are made via **HTTP / HTTPS**.

---

# 10. API Authentication

Required headers:

accessKeyId → Developer ID  
accessSecret → Developer Key

---

# 11. Query Devices

Endpoint:

POST /hhdApi/public/api/iotDevice/page

Example request:

{
  "curPage": 1,
  "pageSize": 10,
  "deviceCode": "838065611507"
}

---

# 12. Send Command (Seal / Unseal)

Endpoint:

POST /hhdApi/public/api/iotDeviceSendCmd/sealAndUnsealCmd

Example:

{
  "deviceCode": "838065611507",
  "type": "00",
  "userName": "operator"
}

type values:

00 → Unseal  
01 → Seal

---

# 13. Command Status Query

Endpoint:

POST /hhdApi/public/api/iotDeviceSendCmd/getCmdLogRecord

Status values:

0 → Sending  
1 → Failed  
2 → Delivered to device  
3 → Successfully executed

---

# 14. Dynamic Password

Endpoint:

GET /iotDeviceSendCmdV2/getDynamicPassword/{deviceCode}

Example response:

{
  "returnCode": 0,
  "data": "123456"
}

---

# 15. NFC Card Management

Endpoint:

POST /iotDeviceSendCmdV2/getDeviceNfcCard

Example request:

{
  "deviceCode": "838065611507",
  "parameter": {
    "map": {
      "mapKey": {}
    }
  },
  "type": 0
}

---

# 16. Geofence Configuration

Endpoint:

POST /iotDeviceSendCmd/sendFenceBatch

Example request:

{
  "deviceCodes": ["838065611507"],
  "list": [
    {
      "fenceType": 0,
      "radius": 100,
      "circlePoints": {
        "lng": "22.2323",
        "lat": "23.123"
      }
    }
  ]
}

---

# 17. Complete Communication Flow

System → HHD API  
↓  
Command registered in platform  
↓  
Platform sends command to device  
↓  
Device executes command  
↓  
Device returns response  
↓  
Execution status available via API

---

# 18. Key Data Consumed

GPS → Protocol 0200  
Events → Protocol 0200  
Alarms → Protocol 0200  
History → Protocol 0210  
Configuration → Protocol 0313

---

# Conclusion

Integration with HHD devices involves three main components:

1. Binary TCP communication using **HHD 808 protocol**
2. Real-time data streaming using **Kafka**
3. Remote device control through the **HHD Online API**

This architecture enables scalable ingestion, real-time processing, and remote device management.
