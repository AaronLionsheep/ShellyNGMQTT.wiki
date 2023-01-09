
## Shelly to Plugin Communication
```mermaid
sequenceDiagram
    autonumber
    participant device as Shelly Device
    participant broker as MQTT Broker
    participant indigo as Indigo
    participant connector as MQTT Connector (Plugin)
    participant plugin as ShellyNGMQTT (Plugin)
    device->>broker: Turned on
    broker-->>connector: Message received
    connector->>indigo: Queue message
    loop Check message queue
        plugin-->>indigo: Process message
    end
```

1. The device is manually turned on (any device-originated change) and a message is sent to the MQTT Broker.
2. MQTTConnector receives this message through the properly configured topic subscription.
3. MQTTConnector queues the message for dispatch through Indigo's inter-plugin communication bus.
4. ShellyNGMQTT continually polls Indigo for queued messages and processes them.

## Plugin to Shelly Communication
```mermaid
sequenceDiagram
    autonumber
    participant device as Shelly Device
    participant broker as MQTT Broker
    participant indigo as Indigo
    participant connector as MQTT Connector (Plugin)
    participant plugin as ShellyNGMQTT (Plugin)
    indigo->>plugin: Turn on
    plugin->>connector: Publish message
    connector->>broker: Publish message
    broker-->>device: Message received
```