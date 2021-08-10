# HA-Auto Launch Node

This node accepts connections from Automation nodes and builds the final full HA-Auto configuration.
Each time a message is received, the node generates a configuration, adds it to msg.payload and sends the message.
The Launch node can directly connect to an MQTT broker to send the final configuration to the HA-Auto backend to
be run.


## Properties:

- **Label:** The display label for the node in the Node-RED editor.
- **Host:** The IP address or domain of the MQTT broker used to send the configuration to the HA-Auto backend.
- **Port:** The Host Port that the Broker is listening on. E.g: MQTT uses port 1883 by default.
- **Username:** Username for authentication when connecting to the Broker.
- **Password:** Password for authentication when connecting to the Broker.
- **Topic:** The Broker topic for on which to send the configuration.
