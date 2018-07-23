Watch the [YouTube video for SDM630](https://www.youtube.com/watch?v=eXP0gxDYjck&index=1&t=5s&list=PLdcYFhtEB7okPHU1-NUYTeKFNbJOW_-gH) reading Modbus buffer in [Node-RED flow](https://flows.nodered.org/flow/eb051b360f09c315ac961f85b94a0c05).

The msg.payload.buffer is an 8Bit buffer, which you can [read](https://nodejs.org/api/buffer.html) as you need it.

first 8Bit: `msg.payload.buffer.read...(0,1)` 

first 16Bit: `msg.payload.buffer.read...(0,2)`

first 32Bit: `msg.payload.buffer.read...(0,4)`

first 64Bit: `msg.payload.buffer.read...(0,8)`

first 128Bit: `msg.payload.buffer.read...(0,16)`

and so on ...

Happy reading!

2018-07 update
--------------

Looks like the buffer library has changed to remove the `buffer` field.  Now it works like this (using an optional async function):

    let r = await client.readHoldingRegisters(3000, 4);
    let value1 = r.payload.readFloatBE(0);
    let value2 = r.payload.readFloatBE(2);
