# Extract from raw Modbus Buffer response

Use the second output _msg.payload.buffer_ object to convert the responding buffer.

![extract Buffer](https://github.com/biancode/node-red-contrib-modbus/blob/master/images/wiki/extractBuffer.png)

# Example flow

Tested with the JS Buffer to extract and swap the buffer as you need your data.

[{"id":"1bedf4b7.7fbc9b","type":"modbus-read","z":"849ecf81.3ac91","name":"Automatic Read FC3","showStatusActivities":false,"unitid":"","dataType":"HoldingRegister","adr":"200","quantity":"10","rate":"1","rateUnit":"s","server":"","x":190,"y":1680,"wires":[["5ba934bc.4d7aec"],["f0160b02.6d3878","34f2ef3a.17b59","e7d7b528.ca82e8","638203db.85006c"]]},{"id":"f0160b02.6d3878","type":"debug","z":"849ecf81.3ac91","name":"","active":false,"console":"false","complete":"true","x":390,"y":1720,"wires":[]},{"id":"34f2ef3a.17b59","type":"function","z":"849ecf81.3ac91","name":"extract buffer","func":"return [{ payload: msg.payload.buffer.readInt16LE(0,2)},\n{ payload: msg.payload.buffer.readInt16BE(0,2) }];","outputs":"2","noerr":0,"x":410,"y":1760,"wires":[["5cd727ab.845578"],["5cd727ab.845578"]]},{"id":"e7d7b528.ca82e8","type":"modbus-response","z":"849ecf81.3ac91","name":"","registerShowMax":20,"x":430,"y":1640,"wires":[]},{"id":"5ba934bc.4d7aec","type":"debug","z":"849ecf81.3ac91","name":"","active":false,"console":"false","complete":"false","x":410,"y":1600,"wires":[]},{"id":"5cd727ab.845578","type":"debug","z":"849ecf81.3ac91","name":"","active":false,"console":"false","complete":"false","x":590,"y":1760,"wires":[]},{"id":"638203db.85006c","type":"function","z":"849ecf81.3ac91","name":"swap buffer","func":"msg.payload.buffer.swap16()\nreturn { payload: msg.payload.buffer };","outputs":"1","noerr":0,"x":410,"y":1800,"wires":[["9ccefb76.6b2258"]]},{"id":"9ccefb76.6b2258","type":"debug","z":"849ecf81.3ac91","name":"","active":false,"console":"false","complete":"false","x":590,"y":1800,"wires":[]}]