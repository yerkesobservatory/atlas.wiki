Each of the independent services that comprise the Stone Edge Observatory system communicate via the [MQTT](http://mqtt.org/) messaging protocol; MQTT is a broker-managed publish-subscribe protocol, for which we use the open-source implementation [mosquitto](https://mosquitto.org). Anyone can develop new software modules, in any language, as long as that language provides a MQTT client; for Stone Edge, we use and recommend the [paho](https://www.eclipse.org/paho/) client. Paho provides clients for many languages, all of which can be used to communicate to/from the various components of the Stone Edge Observatory system; other implementation exists and can be found [here](https://github.com/mqtt/mqtt.github.io/wiki/libraries). 

#### Topics 

MQTT is organized around topics; these are individual _message stream_ that allow components to publish and/or subscribe to information relevant to their operation, while ignoring those that are not useful. There are currently a number of _topics_ that can be subscribed to, each of which provides a distinct set of information. 

`/seo/status` - this topic is regularly published to by various components and provides information on the status of the telescope, system health, pipeline, etc.; this includes weather, telescope usage (who/how), sun/moon altitude, down for maintenance, and other relevant pieces of information. 

`/seo/telescope` - this topic provides *detailed* information about the current actions of the telescope; whenever the telescope begins any operation it publishes it to this topic. This includes tracking, taking images, changing filters, slewing etc. This can often be a lot of information so should only be subscribed to by components who need detailed information on telescope operation. 

`/seo/control` - this topic is used for direct control of the telescope. This topic is for official, authorized use only; the telescope server parses these messages and runs the appropriate commands on the telescope (and publishes their result on `/seo/telescope`)

`/seo/queue` - the queue server subscribes to this topic; messages sent to this channel can be used to add requests to the queue, add dates in the future for which the queue should be executed, query the current sessions in the queue, etc. 

`/seo/pipeline` - the pipeline component is listening on this topic. Specifically, it is looking for messages about what imaging sessions have been completed, and where they are located, so it can begin processing the images asynchronously. 

[TODO: detailed description of FSM for each of the components]