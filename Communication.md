The following page outlines the different communication mechanisms that are necessary to allow the various embedded systems to work together.

## High Level Representation
 ![](https://github.com/Einarmiger-Axolottll/Foodle-IoT-HHZ/blob/master/Medien/Gesamtüberblick5.png)



In the high level communication overview portrayed above the typical communication method utilized by the individual services is an API over HTTP with TCP / IP. These terms define the network layers according to the following figure:
![](https://s3.eu-central-1.amazonaws.com/knowlegebase-images/070_protocols/020_http/fig1.png)
[1]

## IFTTT
IFTTT is responsible for the connection and therefore for the automation of the individual smart home components involved in this use case. IFTTT is a server-based platform that allows users to easily access APIs of supported services. Any service can register to provide dedicated APIs that can be called via IFTTT. For this reason, the vast majority of smart home components can be in some way accessed using this tool. While there are smartphone and desktop clients available, the interaction between the APIs is handled completely on the IFTTT Servers. 

## Alexa
Alexa acts as a central element for user interaction by providing music or videos as a response to the NFC tag being scanned. Alexa is directly integrated into the home network through WiFi and can therefore access the Amazon Voice Service and Amazon web services in the cloud via the open API. Interfaces to other third party systems are established between Amazon webservices and the third party server instance via the provided REST service. 

![](https://devopedia.org/images/article/112/9172.1535733841.jpg)
[2] 

## Philips Hue
Philips Hue relies on a mesh ZigBee network to enable communication between the network participants as well as external parties. A ZigBee network consist of individual nodes, in this case light switches, lights, sensors and the central bridge, that transfer packages between each other to enable a low power consumption and latency. As the name suggests, the network is based on the standardized ZigBee 3.0 communication protocol and frequency [3][4]. 


A ZigBee network architecture typically consists of three distinct node types. Coordinators, End-devices and routers. The central bridge takes the role of a coordinator and is responsible for integrating new nodes (devices) into the ZigBee network. It is the central point of the network and is therefore also responsible for the network’s security. ZigBee routers on the other hand are responsible for building the mesh network and therefore also extending the range of the ZigBee network. Typically, the Hue light bulbs act as routers. Lastly, end-devices can also transmit packages but do not take care of extending the range of the network. This is a method to conserve power and is therefore typically used for battery operated devices such as light switches or motion sensors [5]. 


The possible network types are illustrated in the following figure:

![](https://gadget-freakz.com/wp-content/uploads/ZigBee-network-topologies.png)

[6] 


Due to the fact that the light bulbs are based to the most part on the standardized ZigBee 3.0 network and application standard as well as the IEEE 802.15.4 protocol, the central bridge does not necessarily need to be from Philips. Therefore, it is also possible to use 3rd party ZigBee devices such as Amazon Alexa in order to integrate the smart lights.  The ZigBee standardized architecture stack can be seen in the following figure. For all ZigBee compliant applications, only the actual commands that are sent to the nodes are left undefined [7].

 ![](https://www.researchgate.net/profile/Fredrick_Ishengoma/publication/259866126/figure/fig1/AS:670051824857094@1536764212340/IEEE-802154-ZigBee-Architecture.png)

[8]


## Kitchen Appliance
The kitchen appliance (e.g. Oven or Food Processor) has a direct connection to the home’s router via Wifi or Ethernet cable. This connection allows the machine to log into the Cloud-solution from the provider. In the following illustration the Bosch Home connect device architecture is illustrated. 

![](https://developer.home-connect.com/sites/default/files/maps/BSH_DeveloperPortal_Howitworks_Hotspot-2.jpg) 

[9]


Third party services or devices have the option to access an API on the server, which provides the necessary calls to control the kitchen appliance. 

## Foodle App / Server
There is no direct interaction between Foodle and the smarthome system. Foodle is responsible for the user interaction throughout the delivery process, up until the point where the user scans the NFC-Tag on the package. At this point a shortcut to IFTTT directly starts the triggers set within the automation platform. 

## Nuki Smartlock
The lock needs to provide access to smartphones directly via Bluetooth and indirectly via the cloud, in case the smartphone is not currently in proximity to the lock. For this reason and similar to Philips Hue, Nuki uses a two-tier architecture. The lock is placed on the door without any wiring. Close to the door, a bridge is placed into a power socket. This bridge connects to the lock via Bluetooth 5, a low-power point-to-point transmission technology. In order to connect the system to the internet, the Nuki bridge is equipped with a wireless transmitter that allows the lock to log in to the Nuki servers using the provided credentials. This system architecture reaps several benefits. 

* The lock can still be reached via Bluetooth, even if the wireless network is not available. 
* Bluetooth is a low-power technology when compared to WiFi. Therefore the smart lock can enjoy all the benefits of having access to the internet while providing a long battery life. 
* Using the cloud account as well as an API provided by the Nuki server, other services such as Foodle can access the features provided by the Nuki smart lock. 

[10]

### References

`[1] https://developer.bosch.com/web/xdk/http`

`[2] Jensen, Jenny. 2017. "Alexa App Development." KRM Associates, September 27. Accessed 2018-08-31.`

`[3] https://developers.meethue.com/zigbee-3-0-support-in-hue-ecosystem/`

`[4] https://statusq.org/archives/2018/01/09/8435/`

`[5] https://www.edn.com/zigbee-applications-part-4-zigbee-addressing/ `

`[6] https://gadget-freakz.com/how-to-improve-your-zigbee-network/`

`[7] https://www.researchgate.net/publication/267271323_Enhanced_AODV_protocol_for_ZigBee_Wireless_Sensor_Network`

`[8] A Novel Design of IEEE 802.15.4 and Solar Based Autonomous Water Quality Monitoring Prototype using ECHERP - Scientific Figure on ResearchGate. Available from: https://www.researchgate.net/figure/IEEE-802154-ZigBee-Architecture_fig1_259866126 [accessed 5 Jan, 2020] `

`[9] https://developer.home-connect.com/how_it_works`

`[10] https://nuki.io/wp-content/uploads/2016/04/datenblatt-smartlock-en.pdf`
