# Easy LoRa
This repository is to store the overview of Easy LoRa and relevant LoRa information
* This project is sponsored by http://iotthinks.com/.
* Facebook comunity in Vietnamese: https://www.facebook.com/groups/iotthinks/
* This is the main wiki https://github.com/IoTThinks/EasyLoRa/wiki

There are four main sub projects
* Easy LoRa Portal: https://github.com/IoTThinks/EasyLoRaPortal
* Easy LoRa Gateway: https://github.com/IoTThinks/EasyLoRaGateway_v2.1
* Easy LoRa Industrial Node: https://github.com/IoTThinks/EasyLoRaNode_Industrial
* Easy LoRa Low-Power Node: https://github.com/IoTThinks/EasyLoRaNode_LowPower
* Supported projects: https://github.com/IoTThinks/Misc

### 1. Goals
We would like to build a very SIMPLE and EASY LoRa infrastructure for small-scale testing and development. The project comprises of two main components only:
* Easy LoRa Gateway: A simple and single channel LoRa gateway using easy-to-find boards and modules. The gateway should be very easy to use, cheap and for small scale.
* Easy Lora Node: A simple and single channel LoRa node with easy-to-find boards. The node should be very easy to use, to try and to integrate with other sensor codes.

### 2. System architecture
We do not try to do something complicated or LoRaWAN. The architecture is bellow:
* The LoRa Node sends messages to LoRa gateway.
* The LoRa Gateway receives LoRa messages from LoRa nodes and forwards them to a public MQTT via TCP/IP.
* MQTT server acts as a centralized message storage for multiple systems to interact with each other.
![lora-architecture](https://user-images.githubusercontent.com/29994971/39509846-e379354c-4e11-11e8-8562-74e18c5b2291.jpg)