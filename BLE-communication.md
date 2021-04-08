Bluetooth low energy is used to support short range communication. For sending, receiving data and getting notifications BLE characteristics are used. Mobile side is always peripheral and expose these characteristics to car.

Characteristic name | UUID | ID | Permissions | Direction
-|-|-|-|-
Primary service | 713D0100-503E-4C75-BA94-3148F18D941E | 1000 | |
Read characteristic outgoing | 713D0102-503E-4C75-BA94-3148F18D941E | 0102 | READ | Link sends commands, Sensing receives commands
Write characteristic outgoing | 713D0103-503E-4C75-BA94-3148F18D941E | 0103 | WRITE | Sensing sends ack, Link receives ack
Alive characteristic | 713D0104-503E-4C75-BA94-3148F18D941E | 0104 | |
Info characteristic | 713D0105-503E-4C75-BA94-3148F18D941E | 0105 | READ | Sensing reads info
Read characteristic incoming | 713D0106-503E-4C75-BA94-3148F18D941E | 0106 | READ | Link sends ack, Sensing receives ack
Write characteristic incoming | 713D0107-503E-4C75-BA94-3148F18D941E | 0107 | WRITE | Sensing sends command, Link receives command

To identify nearby devices the advertisement package is used. Advertisement package contains special UUID what car can use to identify if this app wants to connect to this car.

| BLE advertisement data type | Used format in High-Mobility |
| - | - |
| advertisment data service UUID | issuer ( 4 bytes ) + appID ( 12 bytes ) |
| advertisment data local name | format: "%04X%04X", major, minor |

![Test](https://github.com/highmobility/hmkit-core/wiki/images/sensing data flow.png)