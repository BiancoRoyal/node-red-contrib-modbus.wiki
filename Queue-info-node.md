# Default configuration

The default configuration is to handle different states of the queue.
We have four states:
* Low low
* Low
* High
* High high

With the _"Error on high level"_ option, you'll get an error message, which you can catch with the Node-RED [error handling by a catch node](https://nodered.org/docs/creating-nodes/node-js).[see node information]

![queue info](https://github.com/biancode/node-red-contrib-modbus/blob/master/images/wiki/modbusQueueInfo.png)