# Basics

Modbus IO works with CSV converts from Codesys CSV exports:<br>

By addressing the registers and using the names IO helps with large Modbus registers to check the register's place and name.<br>
Modebus-response-filter node:

<img width="503" alt="image" src="https://user-images.githubusercontent.com/4369867/153717181-c7524edd-cb5a-4628-a1ad-69ff882ba08b.png">

In our example here, variable "bOperationActive" is expected to be in register 37. If the register number of "bOperationActive" changes after a new convert of CSV your export to JSON, then it may not be in that register anymore. The node will fail and inform you about that mistake.

<img width="309" alt="image" src="https://user-images.githubusercontent.com/4369867/153717276-3b1c15f5-846b-4cc8-9de5-8b60dfd39e05.png">

# IO CSV convert to JSON

Before you can make use of this feature you need to create a JSON file from the CSV file you got from CODESYS:<br>

<img width="1216" alt="image" src="https://user-images.githubusercontent.com/4369867/153716168-aa4552e8-2c06-435c-825c-bd3ef4acd0cc.png">

You can find this flow in the Node-red flow examples. It takes an input CSV file and converts it to a JSON representation.<br>
I had to make a small change to the "Filter named Register" node to make it work:

```javascript
if(msg.payload.col4 !== undefined && msg.payload.col4.indexOf('//') === -1) {
    var varName = msg.payload.col2;
    var varAddress = msg.payload.col3;
    msg.payload = { 'name': varName, 'valueAddress': varAddress };
    return msg;
}
```
This basically converts this:<br>
~~~
Outputs;Modbus Input Registers;%QD30001;SDM 630 v2
Outputs[30001];fPhaseLine1NeutralVolts;%QD30001;SDM 630 v2
Outputs[30003];fPhaseLine2NeutralVolts;%QD30003;SDM 630 v2
Outputs[30005];fPhaseLine3NeutralVolts;%QD30005;SDM 630 v2
Outputs[30007];fPhase1Current;%QD30007;SDM 630 v2
Outputs[30009];fPhase2Current;%QD30009;SDM 630 v2
Outputs[30011];fPhase3Current;%QD30011;SDM 630 v2
~~~
to this:<br>
~~~JSON
{"name":"SDM 630 v2","valueAddress":"%QD30001"}
{"name":"SDM 630 v2","valueAddress":"%QD30003"}
{"name":"SDM 630 v2","valueAddress":"%QD30005"}
{"name":"SDM 630 v2","valueAddress":"%QD30007"}
{"name":"SDM 630 v2","valueAddress":"%QD30009"}
{"name":"SDM 630 v2","valueAddress":"%QD30011"}
{"name":"fPhaseLine1NeutralVolts","valueAddress":"%QD30001"}
{"name":"fPhaseLine2NeutralVolts","valueAddress":"%QD30003"}
{"name":"fPhaseLine3NeutralVolts","valueAddress":"%QD30005"}
{"name":"fPhase1Current","valueAddress":"%QD30007"}
{"name":"fPhase2Current","valueAddress":"%QD30009"}
{"name":"fPhase3Current","valueAddress":"%QD30011"}
~~~


# IO Registers from CSV/JSON

<img width="1037" alt="image" src="https://user-images.githubusercontent.com/4369867/153716123-f8d8da15-a55e-444d-bc4a-c31b8b55c284.png">

# IO Config

<img width="683" alt="image" src="https://user-images.githubusercontent.com/4369867/153716142-a6d0f465-8f81-452b-80c9-6240aa9c868e.png">

The file location is based on a Windows system. When running Node-red in a docker image you might want to put the sdm630.CSV and JSON files in a folder like /usr/src/node-red ore something.

# Flow example

<img width="1078" alt="image" src="https://user-images.githubusercontent.com/4369867/153717304-a9ae916b-7464-46a2-a15e-cf3ffb3578a7.png"><br>
You can find this flow in the Node-red flow examples, but I'm afraid it's not working anymore.
