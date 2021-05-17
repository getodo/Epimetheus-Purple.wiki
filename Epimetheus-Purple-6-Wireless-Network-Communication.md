Wireless Network Communication will occur Bluetooth Low Energy (BLE) broadcasting as done in the previous practicals. This will be using the built-in zephyr Bluetooth driver and functions. A data rate of 30hz (the default for zephyr Bluetooth broadcast reading) should be adequate for our needs, as people are unlikely to change their current “activity” at a rate faster than the data can be received.
## Packet Structure

| 1                  | 2             | 3         | 4             | 5             | 6         | 7            |
| ------------------ |:-------------:| ---------:| ------------- |:-------------:| ---------:| ------------:|
| Thingy:52 Node ID  | X_accel_L     | X_Accel_H | Y_Accel_L     | Y_Accel_H     | Z_Accel_L | Z_Accel_High |

## Message Protocol Diagram
![](https://i.imgur.com/rSUpYSc.png)