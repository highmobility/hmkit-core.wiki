HMKit Core is a pure C library what follows C99 standard and contains the HMKit protocol and flow implementations. Every connection point is handled by an abstraction layer or with a callback function.

**hmkit_core_api_callback**: This contains all callback functions what will forward Core events to the upper layer.

**hmkit_core_api**: This contains commands what the upper layer can call to trigger actions.

**hmkit_core_bt_crypto_hal**: This is the lower level abstraction layer for cryptography libraries or target hardware.

**hmkit_core_bt_debug_hal**: This is the lower level abstraction layer for debug output.

**hmkit_core_persistence_hal**: This is the lower level abstraction layer for persistence storage. Can be some database, embedded flash or something else what will keep the data after a power cycle.

**hmkit_core_connectivity_hal**: This is the lower level abstraction layer for Bluetooth and Telematics connectivity.