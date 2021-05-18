### Hardware Architecture
Below is the hardware block diagram for the setup. The Thingy:52 broadcasts its acceleration values from the lis2dh12 via ble to the nrf dongle, which then uses serial to the PC.
![](https://i.imgur.com/DglC5hZ.png)

### Top-level flowchart of software implementation
Here is a flow chart describing the interaction between the thingy:52 and the python software. It is a very simple 1-way relation where the thingy sends to the base node which sends to the pc which sends to tagoIO.
![](https://i.imgur.com/10y5QLd.png)