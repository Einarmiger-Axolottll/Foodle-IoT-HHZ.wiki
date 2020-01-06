In order to allow the system to operate each component or smart object within the network must be able to identify itself as well as any communication partners it has. While some components can be addressed directly, others provide an API that separates the individual hardware components from the network.
In this use case, a combination of the various methods is being utilized. 

## IFTTT (Actuator / Trigger)
The smartphone identifies itself through its IP-address in the local network as well as the IFTTT user-account. Through the IFTTT triggers and thus through the cloud service (see [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication)) the additional services are accessed. 

## Alexa (Voice and Music Assistant)
The Amazon Alexa device is directly linked to the Amazon account and can therefore be addressed using an API as well as the user credentials. The Amazon API provides a list of the available connected devices, which can then be referenced within IFTTT. Devices are free to access this API, as long as they are complying with the necessary OAuth2.0 procedure.

## Kitchen Appliance
Within the scope of this project it is assumed that the kitchen appliance has an API similar to that found in current Bosch appliances, which requires the user credentials of the provider’s (e.g. Bosch) web application to address an individual appliance. Bosch uses Home Connect as their central cloud service. Each component is addressed using the users account in combination with a Home Appliance ID (haid). Similar to Amazon, the OAuth 2.0 procedure must be followed to access this API. 

https://developer.home-connect.com/docs/coffee-maker/supported_programs_and_options

## Philips Hue (Smart Lights)
The first network and communication solution for Hue lights listed in the [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication) page focuses on integrating the lights directly via ZigBee. Within a ZigBee network the addressability of components is managed via each node’s network address (NwkAddr). The initial package can be sent to any node (ZigBee Coordinator or End Device) within the ZigBee network, which will then route the information to the correct node within the network. 

https://www.edn.com/zigbee-applications-part-4-zigbee-addressing/

The second way of addressing Hue lights is through the central ZigBee coordinator (See [communication](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/wiki/Communication)). The role of coordinator for this use-case can be handled directly by the hue bridge or by an Amazon echo model that has a ZigBee hub built in. As the Philips Hue hub is the native solution, the interfaces provided by this hub will be analyzed in more detail in terms of addressability. While one API can be accessed directly via the local network, the other API uses the account-based cloud access to send commands to the Hue installation.  For a connection via IFTTT the cloud API will be used. Addressability via the cloud account is provided through identifiers based on the lamps registered with the Hue bridge. The hub lists the lamps according to the order in which they were registered with the hub.  

https://developers.meethue.com/develop/get-started-2/
https://ifttt.com/hue
