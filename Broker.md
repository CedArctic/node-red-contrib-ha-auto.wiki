# Broker Node

Use this node to represent a Broker in your HA-Auto setup.
After a small initial delay, to wait for the initialization of the rest of the nodes, the Broker node sends out
a message with the Broker properties in msg.brokers.<i>broker_name</i>.</p>

## Properties

- **Label:** The display label for the node in the Node-RED editor.</li>
- **Name:** The Broker name used internally by HA-Auto. Must start with letter and only contain letters, 
numbers and underscores.
- **Host:** The Broker IP address or domain.
- **Port:** The Host Port that the Broker is listening on. E.g: MQTT uses port 1883 by default.
- **Type:** The type of Broker. HA-Auto supports AMQP, MQTT and Redis Brokers.
- **Username:** Username for authentication when connecting to the Broker.
- **Password:** Password for authentication when connecting to the Broker.
- **Redis DB Number (Optional):** The Redis database number. Used only if you selected Redis as the Broker 
Type.
- **AMQP Exchange (Optional):** The AMQP Exchange String. Used only if you selected AMQP as the Broker 
Type.