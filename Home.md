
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