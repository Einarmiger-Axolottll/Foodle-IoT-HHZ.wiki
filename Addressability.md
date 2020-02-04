In order to allow the system to operate each component or smart object within the network must be able to identify itself as well as any communication partners it has. While some components can be addressed directly, others provide an API that separates the individual hardware components from the network.
In this use case, a combination of the various methods is being utilized. 

## IFTTT (Actuator / Trigger)
The smartphone identifies itself through its IP-address in the local network as well as the IFTTT user-account. Through the IFTTT triggers and thus through the cloud service (see [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication)) the additional services are accessed. 

## Alexa (Voice and Music Assistant)
The Amazon Alexa device is directly linked to the Amazon account and can therefore be addressed using an API as well as the user credentials. The Amazon API provides a list of the available connected devices, which can then be referenced within IFTTT. Devices are free to access this API, as long as they are complying with the necessary OAuth2.0 process.

## Kitchen Appliance
Within the scope of this project it is assumed that the kitchen appliance has an API similar to that found in current Bosch appliances, which requires the user credentials of the provider’s (e.g. Bosch) web application to address an individual appliance. Bosch uses Home Connect as their central cloud service. Each component is addressed using the users account in combination with a Home Appliance ID (haid). Similar to Amazon, the OAuth 2.0 process must be followed to access this API [1].



## Philips Hue (Smart Lights)
The first network and communication solution for Hue lights listed in the [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication) page focuses on integrating the lights directly via ZigBee. Within a ZigBee network the addressability of components is managed via each node’s network address (NwkAddr). The initial package can be sent to any node (ZigBee Coordinator or End Device) within the ZigBee network, which will then route the information to the correct node within the network. According to the ZigBee standard, the only address that is uniform between all networks is owned by the coordinator (NwkAddr 0x0000) [2].


The external way (via HTPP / TCP / IP) of addressing Hue lights is through the central ZigBee coordinator (See [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication)). The role of coordinator for this use-case can be handled directly by the hue bridge or by an Amazon echo model that has a ZigBee hub built in. As the Philips Hue hub is the native solution, the following statement will be focused on this scenario. While one API can be accessed directly via the local network, the other API uses the account-based cloud access to send commands to the Hue installation. For a connection via IFTTT the cloud API will be used. Addressability via the cloud account is provided through unique device IDs. These IDs are assigned and managed by the ZigBee coordinator and are translated to the Network Addresses when receiving a command [3][4].

## Nuki Smart Lock
The Nuki Smart Lock includes two components. The Bridge and the Smart Lock itsself. Each uses its own method to be adressed by other services. The bridge is connected to the wireless network and therefore can be adressed via its IP-Address in the network. However, as the bridge also needs to be addressed via the cloud application. In order to allow other services to specifically send commands to the bridge, the user-account as well as the bridge ID can be used. The bridge ID is a unique identifier that is married to the user account when the bridge is registered for the first time. 

The communication between the bridge and the smart lock is executed via Bluetooth. During the initial pairing process a manual interaction between the user and the bridge as well as the user and the smart lock is necessary in order to securely establish the connection. When a connection is established between two bluetooth devices, a secret link key is generated and stored in both devices. This link key is used to identify each component in the future and allow the devices to speak to each other. This link key therefore enables the addressability. [5]




### References

`[1] https://developer.home-connect.com/docs/coffee-maker/supported_programs_and_options`

`[2] https://www.edn.com/zigbee-applications-part-4-zigbee-addressing/`

`[3] https://developers.meethue.com/develop/get-started-2/`

`[4] https://ifttt.com/hue`

`[5] https://graquantum.com/basics-bluetooth-bluetooth-work/`