## Architectural Overview

This document provides a high-level description of the system architecture of the Stone Edge Observatory; more detailed guides detail the exact API's and features supported by each of the individual components. 

The Stone Edge Observatory server infrastructure consists of a number of independent components who communicate using a distributed, broker-managed, communication protocol. This provides modular flexibility and allows for components to be added to the system at any time with little to no change in any other component of the system. However, to facilitate on-request updates, certain components may also expose a REST API that can be queried for information. 

### Communication
The entire Stone Edge system is orchestrated via the [MQTT](http://mqtt.org/) messaging protocol; MQTT is a broker oriented protocol, for which we use the open-source broker implementation [mosquitto](https://mosquitto.org). Anyone can develop new software modules, in any language, as long as that language provides a MQTT client; for Stone Edge, we use and recommend the [paho](https://www.eclipse.org/paho/) client. Paho provides clients for many languages, all of which can be used to communicate to/from the various components of the Stone Edge Observatory system. 

#### Topics 

MQTT is organized around topics; these are individual *message streams* that allow components to publish and/or subscribe to information relevant to their operation, while ignoring those that are not useful. There are currently a number of *topics* that can be subscribed to, each of which provides a distinct set of information. 

`/seo/status` - this topic is regularly published to by the telescope control server and provides information on the status of the telescope; this includes weather, telescope usage (who/how), sun/moon altitude, down for maintenance, and other relevant pieces of information. 

`/seo/telescope` - this topic provides *detailed* information about the current actions of the telescope; whenever the telescope begins any operation it publishes it to this topic. This includes tracking, taking images, changing filters, slewing etc. This can often be a lot of information so should only be subscribed to by components who need detailed information. 

`/seo/queue` - the queue server subscribes to this topic and any appropriately formatted messages it receives on this topic will be interpreted as requests to be added to the queue. 

`/seo/pipeline` - the image processing pipeline component is listening on this topic. Specifically, it is looking for messages about what imaging sessions have been completed, and where they are located, so it can begin processing the images asynchronously. 

`/seo/request` - the telescope control server is subscribed to this topic. Sending messages on this topic can trigger the telescope server to publish updated information on other topics (i.e. requesting the current contents of the queue to be published on `/seo/status`)

`/seo/control` - this topic is used for direct control of the telescope. This topic is for official, authorized use only; this provides full control over every function of the Stone Edge telescope. 