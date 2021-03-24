HMKit Core is a pure C library what follows C99 standard and contains the HMKit protocol and flow implementations. Every connection point is handled by an abstraction layer or with a callback function

Every HMKit Core internal action is triggered using external events or api function. External events mostly are BLE, Ethernet or some other communication channel event what is forwarded to HMKit Core. BLE specific information is described in [BLE communication](https://github.com/highmobility/hmkit-core/wiki/BLE-communication) page.

HMKit Core is controlled usin [hmkit_core.h](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core.h). To start core then hmkit_core_init(void) must be called and to keep HMKit Core alive then hmkit_core_clock(void) function must be called at least after every 500 ms. This helps HMKit Core to recover when some internal flow don't finish. This can happen when some communication events will not come in.

TODO Add internal flow drawing

Functions are described more detailed in header file.

HMKit Core has four abstraction layers what needs to be implemented.

**[hmkit_core_bt_crypto_hal](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_crypto_hal.h)**: This is the lower level abstraction layer for cryptography libraries or target hardware.

**[hmkit_core_bt_debug_hal](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_debug_hal.h)**: This is the lower level abstraction layer for debug output.

**[hmkit_core_persistence_hal](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_persistence_hal.h)**: This is the lower level abstraction layer for persistence storage. Can be some database, embedded flash or something else what will keep the data after a power cycle.

**[hmkit_core_connectivity_hal](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_connectivity_hal.h)**: This is the lower level abstraction layer for Bluetooth and Telematics connectivity.

Abstraction layer functions are described in header files.

To get in user level callback or to start action from user level then api functions and callback functions can be used.

**[hmkit_core_api_callback](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_api_callback.h)**: This contains all callback functions what will forward HMKit Core events to the upper layer.

**[hmkit_core_api](https://github.com/highmobility/hmkit-core/blob/master/hmkit_core_api.h)**: This contains commands what the upper layer can call to trigger actions.

API layer functions are described in header files.

To interact with core from another embedded system then [UART protocol](https://github.com/highmobility/hmkit-core/wiki/UART-Protocol) is used. This protocols allows to forward user level callbacks or to start some user level action. More details are in [UART protocol documentation page](https://github.com/highmobility/hmkit-core/wiki/UART-Protocol).