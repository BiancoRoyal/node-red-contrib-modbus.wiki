
# Example Flow

<img width="1057" alt="image" src="https://user-images.githubusercontent.com/4369867/153714535-25a2f6f4-df02-4490-9c67-0757da148f76.png">

# Connector

The Flex-Connector is a controller for the client and handles your msg requests.

<img width="822" alt="image" src="https://user-images.githubusercontent.com/4369867/153714562-dd654cf6-1d0a-44f6-87dc-5a4d23820777.png">

## Function node code examples for TCP

`msg.payload = { 'connectorType': 'TCP', 'tcpHost': '127.0.0.1', 'unitId': 2 } `
`return msg `

`msg.payload = { 'connectorType': 'TCP', 'tcpHost': '127.0.0.1', 'tcpPort': '10502', 'unitId': 2 } `
`return msg`

## Function node code example for SERIAL

`msg.payload = { 'connectorType': 'SERIAL', 'serialPort': '/dev/USB02', 'serialBaudrate': '9600' 'unitId': 2 } `
`return msg`
