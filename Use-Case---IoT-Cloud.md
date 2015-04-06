This use case describes an IoT system that connects devices at a users location with a an application running in the cloud.

```
+------------+                                                                  
|            |                                                                  
| ControlApp |                       Out of band URI                            
|   (UI)     + - - - - - - - - - - - - - - - - - - - - - - - - - - - -+         
|            |                                                        |         
+------+-----+                                                                  
       |                                                              |         
       |                                                                        
       |WebSocket                                               +--------------+
       |                                              802.15.4  |              |
+------+---------+                                       +------+ Device A     |
|                |               +----------------+      |      |              |
| Global Router  |   TCP/IP      |                |      |      +--------------+
| (well-known)   +---------------+  Local Router  +------+                      
|                |               |                |      |      +--------------+
+----------------+               +----------------+      |      |              |
                                                         +------+ Device B     |
                                                                |              |
                                                                +--------------+
```
## Participants
The use case involves the following participants.

- ControlApp (UI) : This is the main interface for the user. He is able to control all his devices. The ControlApp has it's own hashname and is under the control of the user and runs on his smartphone.
- Global Router : This is a "global" router that is well known to all participants. ControlApps will connect to this router to find associated devices. Given by their URI.
- Local Router : The local router is installed at the users location and is responsible for connecting the local 802.15.4 network to the internet. It has a path to the global router via TCP and acts as default router for all locale 802.15.4 devices.
- Device X : Devices are small low power micro-controllers that are able to receive commands from the ControlApp and also send data back to the ControlApp. Devices are in sleep mode some of the time and are only periodically able to receive data.

## Setup
A general connection setup looks like this.

1. The user initializes the ControlApp. It generates a hashname and connect to the global router.
2. The user sets-up a local router and connects it via the global router to the ControlApp.
3. The user installs a device at his location
    * 3a. The Local router is discoverable to the device
    * 3b. The Device generates an URI based on the routers url and shares it via NFC
4. The user scans the NFC with the ControlApp and with this binds the device to the ControlApp
5. The ControlApp is now able to send data to the device via the Global -> Local Router to the device.

## Challenges
The following are the main challenges in this scenario

- Devices can be offline some of the time
- There is always one or two routers involved as the ControlApp is not able to send data directly to the Device (TCP vs 802.15.4)
- The Local Router might be behind a NAT firewall and not be reachable from outside
