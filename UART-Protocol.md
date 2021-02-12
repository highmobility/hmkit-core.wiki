The UART serial API is available in certain hardware setups where the HMKit Core runs on a separate hardware module. The authentication mechanisms are handled in the HMKit Core, hence a high-level API is provided with minimal overhead.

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

# Configuration

Before the HMKit Core can be put to use, it must be configured. In the configuration process, the serial number and public key of the HMKit Core are retrieved and the HMKit Core is configured with the issuers and apps that it should trust. More information about the security setup is found on the Security Overview page.

# Get Device Info

This message is sent to the Car SDK in order to retrieve its serial number and public key. The cryptographic key-pair is generated on the hardware device and the private key is never exposed.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x20	Message Identifier for Get Device Info

# Device Info

This message is sent to the Microcontroller as a response to the Get Device Info message.

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x21	Message Identifier for Device Info
Data[1-9] |	9-byte device serial |
Data[10-73] |	64-byte device public key |

# Set Device Certificate Issuer

This message is sent to the HMKit Core in order to configure the issuer to be used to verify Device Certificates. For more information about the verification process head over to the Device Authenticity page.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x22	Message Identifier for Set Device Certificate Issuer
Data[1-4] |	4-byte issuer name |
Data[5-68] |	64-byte issuer public key |

# Set Access Certificate Issuer

This message is sent to the HMKit Core in order to configure the issuer to be used to verify Access Certificates. An Access Certificate is the certificate type that is used to authenticate access to the car. The issuer may be the same one as used for Device Certificate verification.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x23	Message Identifier for Set Access Certificate Issuer
Data[1-4] |	4-byte issuer name |
Data[5-68] |	64-byte issuer public key |

# Set App Whitelist

This message is sent to the HMKit Core in order to configure an additional filter on top of the set issuers. With this message, it is possible to narrow down apps that are trusted to specific apps by id. If all apps of the Access Certificate Issuer should be trusted, an empty array of app ids has to be set.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x24	Message Identifier for Set App Whitelist
Data[1] |	Number of app ids that follow |
Data[2 + (n * 12)] |	12-byte app id |

# Get Current Time

This message is sent by the HMKit Core once initialised, requesting the current time. The time has to be set in the Car SDK in order to validate Access Certificate validity.

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x25	Message Identifier for Get Current Time

# Current Time

This message is sent from the Microcontroller as a response to the Get Current Time message. The time is in UTC.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x26	Message Identifier for Current Time
Data[1]	| Year | Value between 0 and 99, which corresponds to 2000-2099
Data[2]	| Month | Value between 1 and 12
Data[3]	| Day | Value between 1 and 31
Data[4]	| Hour | Value between 0 and 23
Data[5]	| Minute | Value between 0 and 59

# Revoke Access Certificate

This message is sent from the Microcontroller in order to revoke an access certificate. This invalidates the certificate and the phone can no longer authenticate. An error response is returned if no access certificate is matched.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x28	Message Identifier for Revoke Access Certificate
Data[1]	| Payload type | 0x00	Gaining access serial number
|||0x01	Certificate signature
|||0x02	Other (such as a booking identifier)
Data[2..3] |	Payload size | The size of the following payload
Data[4..n] |	Payload data |

### Error Types

An ack is returned upon successful revoke. The following error types might occur:

* Invalid data - Certificate could not be found
* Internal error - The message could not be processed

# Device Entered Proximity

This message is sent by the HMKit Core when a device has entered proximity. The message includes information if the device has been the authenticated through a valid access certificate.

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	 | Message Identifier | 0x09	Message Identifier for Device Entered Proximity
Data[1-9] |	9-byte device serial |
Data[10] |	Authentication |0x00	Unauthorized
|||0x01	Authenticated

# Device Exited Proximity

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x11	Message Identifier for Device Exited Proximity
Data[1-9] |	9-byte device serial |
Data[10] |	Authentication | 0x00	Unauthorized
||| 0x01	Authenticated

# Incoming Command

An incoming command can only be received from authenticated devices. The content of the payload field should correspond to the Auto API. The same type of Auto API wrapping is done for the Send Command and Broadcast Command as well.

### Message Specification

Message Direction - Sent from HMKit Core module to Microcontroller

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x1A	Message Identifier for Incoming Command
Data[1-9] |	9-byte device serial |
Data[10..11] |	Size | The size of the following payload |
Data[12..n] |	Payload data |

# Send Command

A command can only be sent to authenticated devices. The content of the payload field should correspond to the Auto API.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x1B	Message Identifier for Send Command
Data[1-9] |	9-byte target device serial |
Data[10..11] |	Size | The size of the following payload
Data[12..n] |	Payload data |

# Broadcast Command

Send a command to all authenticated devices. The content of the payload field should correspond to the Auto API.

### Message Specification

Message Direction - Sent from Microcontroller to HMKit Core module

Byte     | Description              | Value
-------- | -------------------------|-----------------
Data[0]	| Message Identifier | 0x1C	Message Identifier for Broadcast Command
Data[1..2] |	Size | The size of the following payload
Data[3..n] |	Payload data |