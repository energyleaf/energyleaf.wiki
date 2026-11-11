<div align="center">
<strong>Energyleaf</strong>  
<br/>
<img src="https://github.com/energyleaf/energyleaf/blob/main/docs/images/logo.png" width="50"/>
</div>

Energyleaf is a research project of the [Karlsruhe Institute of Technology (KIT)](https://wi2.win.kit.edu/), WIN-WI 2 department for Environmental and Sustainable Information Systems. See [README.md](https://github.com/energyleaf/energyleaf/blob/main/README.md).

This wiki serves as an in-depth guide to deploying the complete stack yourself.

```mermaid 
flowchart LR

  S[Sensor<br/>ESP32-C6] -- Zigbee --> C[Coordinator<br/>RaspBee II]

  subgraph Pi[Raspberry Pi]

    C --> Z[Zigbee2mqtt]

    Z -->|"pub"| M[MQTT broker]

    M -->|"sub"| B[energyleaf-base-hc]

  end

  B
  
  E[(E-mail system)]


  D[(PostgreSQL)]
    
 
  
  D

    subgraph s1["Application Server"]

        X["Sidecar"]

        A["Web application"]

    end

    A

  
    A -->|"SMTP"| E

    A --> D
    
    a["fa:fa-user User"] --> A

    B -->|"POST /api/v2/energy"| A

    X -->|"GET/POST <br/> scheduled Actions"| A

    D -->|"read message queues"| X
```

The platform has three components:

- **Sensor**: sits on the electricity meter, reads the transmission from the electricity meter every 30 seconds, and transmits it to the base station.
- **Base station**: a Raspberry Pi that receives the sensor's messages over Zigbee and forwards them to the application via a REST API.
- **Web application**: stores the measurements, provides the user interface, and runs background actions like creating energy reports and calculating peaks in energy usage.


## Before you start 
- Works only with German digital meters (moderne Messeinrichtung) with the optical interface (IEC 62056-21). 
- Most meters need a PIN to send detailed data. Request it from your grid operator early. 
- The web application UI is German.

Read [Limitations](https://github.com/energyleaf/energyleaf/wiki/Limitations) before buying parts. 
## Where to go 
Start with the [Getting Started Guide](https://github.com/energyleaf/energyleaf/wiki/Getting_Started_Guide). It covers both, the ready-made Pi image for setups in single households and the manual setup guide for large-scale deployments.
