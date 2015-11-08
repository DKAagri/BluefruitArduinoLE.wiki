Lately as I develop and realize few IOT use-cases , I have concluded that BLE ( Bluetooth Low 
Energy) , also known as Bluetooth smart , is a very good choice as it runs for longer periods of time with smaller power sources. 

### What is BLE ?
This is the version 4.0+ of Bluetooth which is aimed as building the communication network for IOT ( Internet of things ) . Like classic Bluetooth it utilizes the 2.4 Ghz band and performs in dual-mode. Also both the models use Gaussian frequency shift modulation for data transmission. 

### How is BLE different from classic Bluetooth ?
Power and Life : BLE provided better bit rate with lesser power consumption( 0.01W to 0.1W) than classic bluetooth technology ( 1 W). 
Channel : While Classic Bluetooth uses 79 1-MHz channels , BLE has 40 2-MHz channels

### What does this repo contain ?
This repo contains some of the android application to connect-disconnect , scan , send - receive data from almost any BLE device.

### How can one use the material provided in this repo ?
If you have a usecase that needs implementation than high changes are it needs 3 basic components:
1. End devices such as machines , automated doors , surveillance systems , metering systems etc
This is where BLE can be used to transmit realtime data quickly to central controller 

2. Central control hub to control the end points and communicate to server 
This has to be a bridge between BLE devices and internet to put all the gathered information on the cloud for analysis and logic processing.

3. User provisioning  system or Graphical interface to who stats , status , control options etc . 
This is also a critical component as the user needs to have a way of controlling the operation without physically going to the machines . Although the system can very much work without given a pre-programmed operation .
  
**References **

you can learn more about bluetooth form these links 
* http://www.bluetooth.com/what-is-bluetooth-technology/bluetooth-technology-basics/low-energy
* https://en.wikipedia.org/wiki/Bluetooth_low_energy
