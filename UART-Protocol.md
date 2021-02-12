The UART serial API is available in certain hardware setups where the Car SDK runs on a separate hardware module. The authentication mechanisms are handled in the HMKit Core, hence a high-level API is provided with minimal overhead.

Note that on Linux distributions 0x00 data is replaced with 0x30, which is char 0 in binary. This is due to that some UART drivers take 0x00 as the end byte of a string and hence terminates the transmission.

# Ack

For a continuous feedback loop between the different hardware components, each message that is described in this document expects either an acknowledgement (an ack) or an error message as a response. Ack messages do not contain actual response data, but informs the other part that the message was received properly and could be processed.

### Message Specification

Message Direction - Works both ways

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]  | Message Identifier       | 0x01 Message Identifier for Ack
Data[1]  | Acked Message Identifier | Message Identifier of the command being acknowledged

# Error

If a message can not be processed for some reason, an error message is returned instead of an ack. Error messages for Incoming Command messages are also forwarded to the smart device where the message originated for proper handling in the UI.

### Message Specification

Message Direction - Works both ways

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x02	Message Identifier for Error
Data[1]	| Error Message Identifier | Message Identifier of the command that caused the error
Data[2]	|Error Type | 0x01	Internal error
 | | | 0x02	Command empty, received message had no payload
 | | | 0x03	Command unknown, received message had an unknown identifier
 | | | 0x04	Invalid data
 | | | 0x05	Storage full
 | | | 0x06	Invalid signature
 | | | 0x07	Unauthorised - not used in UART API
 | | | 0x08	Invalid HMAC - not used in UART API
 | | | 0x09	Timeout
 | | | 0x0A	Not accepted
 | | | 0x0B	Other error reason
Data[3]	| Other error reason | Other error reason code, can be arbitrary

# Initiate Firmware Update

It's possible to update the firmware in Device Firmware Update (DFU) scenarios by uploading a new binary through the serial connection. The firmware has to first have been downloaded by the main microcontroller on the hardware. The firmware updating protocol is specific to the module where the HMKit Core runs.

### Nordic Semiconductor nRF series

The process of uploading new firmware follows the DFU protocol from Nordic Semiconductors as specified on their DFU Transport page. Once the the following Initiate Firmware Update message has been received, the HMKit Core either returns an error or an ack if DFU mode has been activated. On a successful case, all following communication has to follow the protocol as specified by Nordic Semiconductor.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	 | Message Identifier       | 0x27 Message Identifier for Initiate Firmware Update

# Get Firmware Version

This message is sent to the HMKit Core in order to get the firmware version, which also includes the application code version.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	 | Message Identifier       | 0x03 Message Identifier for Get Firmware Version

# Firmware Version

This message is sent to the Microcontroller as a response to the Get Firmware Version message.

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	 | Message Identifier       | 0x04 Message Identifier for Device Info
Data[1-2]| Payload size |
Data[3..n] | Firmware Version formatted data |

# Configuration

Before the HMKit Core can be put to use, it must be configured. In the configuration process, the serial number and public key of the HMKit Core are retrieved and the HMKit Core is configured with the issuers and apps that it should trust. More information about the security setup is found on the Security Overview page.

# Get Device Info

This message is sent to the HMKit Core in order to retrieve its serial number and public key. The cryptographic key-pair is generated on the hardware device and the private key is never exposed.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	 | Message Identifier       | 0x20 Message Identifier for Get Device Info
