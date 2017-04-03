
This document provides a high-level description of the system architecture for the Stone Edge Observatory (SEO) queue system; more detailed documentation can be found on the [messaging](https://github.com/yerkesobservatory/seo/wiki/Messaging-Interfaces) and [telescope](https://github.com/yerkesobservatory/seo/wiki/Telescope-Control) pages. 

The SEO queue infrastructure consists of a number of independent components or services that communicate using a publish-subscribe broker-managed communication protocol. Each _micro-service_ is responsible for a small set of very specific tasks related to a specific function; together, these individual services are able to behave as a complete image queuing system. This design provides both modularity and flexibility and allows for components to be independently restarted/upgraded/replaced without disrupting the rest of the system. These services attempt to echo the Unix philosophy of _"do one thing and do it well"_. 

### Standard Components
The standard components of the system are as follows:

* **Message Broker:** This is responsible for distributing messages between components; see the communication section below and the [messaging](https://github.com/yerkesobservatory/seo/wiki/Messaging-Interfaces) page for more information about the broker. The broker is exposed to the internet to allow for custom modules to connect the SEO infrastructure, but it requires a username/password and certificate in order to access remotely.     
* **Web App:** This is a Python-based web application that contains all browser-accessible functionality; this includes user login and registration, account management, admin interfaces, and queue submission.   
* **Telescope Server:** This 
* **Executor:** This is the module that actually _executes_ the queue; this module is always running, but by default it is in _standby_ mode. When it receives an appropriate `start` command, the executor loads a set of observations, connects to the telescope via SSH, and runs the appropriate commands to complete the necessary observations. 
* **Queue Server:** This is responsible for managing and organizing the queue and is the primary interface for adding, editing, or querying the queue via the broker. This also maintains a calendar of active queue dates, and is responsible for starting the executor at the correct time on dates when the queue is enabled. 

### Communication [1]