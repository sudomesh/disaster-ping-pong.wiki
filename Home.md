# disaster-ping-pong(dpp) protocol
This is a reference for a meshing protocol being designed specifically for the ESP8266 in Lua on top of the NodeMCU firmware. Currently, we working on it in a state machine paradigm. The states can be generally referred to as follows:

1. Scanning - scan for any other ESP* ssids in range and connect or allow connection, which ever happens first (or add random wait to avoid race conditions)

if connecting to remote ESP, become a station (client):  

2. Transmit - transmit a hello UDP packet to access point with current routing table  
3. Receive Response - wait for response from access point  

if allowing connection from a remote ESP, become an access point (server):  

2. Receive Transmission - wait for hello packet from station  
3. Transmit Response - transmit a response packet to station to confirm reception of hello  

After this handshake has been completed once, the two ESPs should reverse roles for one another. Client becomes the server and the server becomes the client and steps 2-3 should be repeated.

